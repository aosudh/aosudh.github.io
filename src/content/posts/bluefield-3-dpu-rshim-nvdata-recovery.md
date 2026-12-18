---
title: "NVIDIA BlueField-3 全流程救砖实战：FNP 恢复、NV_DATA 修复、SMBus 侧带夺取 RShim 与 DOCA 3.6.1 重装"
published: 2026-12-18
description: "两类看似“刷错变砖”的 BlueField-3 DPU 完整救活实录：从卡 A 工程样片 PSC 合成无损跳升 DOCA 3.6.1，到卡 C（B3220SH）经 FNP 恢复 MTCF NV_DATA Endpoint、跨主板 BMC SMBus 联合复位夺回 RShim 控制权，最终恢复满速 PCIe Gen5 x16 与 272.6 Gb/s RoCEv2。"
image: "/assets/covers/bluefield-3-recovery.svg"
category: "网络 / 交换机"
tags: ["BlueField-3", "ConnectX", "PCIe", "RShim", "固件", "刷机"]
pinned: false
draft: false
---

在卡 C（`BlueField-3 B3220SH`）最终夺回宿主机 RShim 控制权的时刻，系统日志只打印了两行极易被误读的记录：

```text
rshim0 attached
rshim0 skipping Force command (already attached)
```

在此之前，宿主机明明已经枚举出管理设备 `/dev/rshim0`（`pcie-0000:81:00.2`），开启了 `FORCE_MODE 1` 并反复下发 `FORCE_CMD 1`，却始终卡在 `DROP_MODE 1` 与 `failed to receive ownership transfer ack`。而真正成功接管的那一次，驱动反而打印了 **“跳过强制让权命令（因为已经挂载）”**。

这两行日志点破了整场救砖战役的核心方法论：**不要把一张 BlueField-3 DPU 当作单一固件驱动的普通网卡，它是由 5 个独立执行与信任域、2 条竞争性 RShim 通道以及多条板级侧带总线共同组成的异构计算机。** 只有先厘清“谁在控制什么、谁先拿到了共享资源、哪一层校验在拒绝镜像”，才能在不破坏硬件信任链、不触发不可逆变砖的前提下精准破局。

> [!NOTE]
> **实机平台**：Giga Computing `MZ33-CP1-000`（BIOS `R19_F13`、主板 BMC `13.06.17`、AMD EPYC 9V84 Genoa、Ubuntu `26.04.1`）。本文已隐去全部登录凭据与内网管理地址。关于 ConnectX 系列 `NV_DATA` 分区结构与固件明文 PSID 逆向方法，可对照站内前两篇记录：[ConnectX-8 PCIe 配置改崩后的完整恢复](/posts/connectx8-pcie-nvdata-recovery/) 与 [从固件二进制里挖出 NVIDIA 的“未公开网卡”](/posts/connectx-firmware-reverse-analysis/)。

---

## 一、故障全景与多域硬件架构拆解

### 1.1 三张故障卡的初始表象与最终确诊根因对照

| 卡编号 | 实物料号 (OPN) 与配置 | 初始故障现象 | 最终确诊根因 | 恢复结果 |
| --- | --- | --- | --- | --- |
| **卡 A** | `900-9D3B6-00CV-AAB` (`Rev A7`)<br>双口 200GbE / 32GB DDR5 / NVMe | 宿主机可识别 `15b3:a2dc`，但刷入任何官方正式版或公开 `devsigned` BFB 均在 BL1 阶段报错 `PSC error -60` 停机；NIC 固件 `32.39.3530`（`MT_0000000998`）无法刷入零售版 `0884` 固件 | 1. 芯片未烧录 ConnectX-7 OTP 对称解密密钥 `MEK`（`rom_gcm_en=0`），无法解密零售版 `encrypted_fw=2` 固件；<br>2. `mmcblk0boot0` 内 `PSC_BL/FW` 采用早期工程样片密钥派生格式，但 Arm 侧 4 个 ROTPK 槽均为 `Free`（`SB Disabled`） | 提取 245 KB 原生黄金 PSC 合成 `4.13.0` 无 Capsule 底座，**`boot0/1` 零字节改动逐级跳升至 `DOCA 3.6.1`**，4 个 RDMA 口与 `DOCA-CT` 全功能正常 |
| **卡 C** | `900-9D3C6-00CV-DAA` (`B3220SH`)<br>双口 200GbE / **48GB DDR5** / 128GB NVMe + eMMC | 曾被认为“刷错固件”：宿主机 `lspci` **完全无 `15b3` 设备**、无 `/dev/rshim*`；仅卡载 BMC 带外口在线，无任何 BMC 或 Arm 登录凭据；恢复 PCIe 后 RShim 仍被卡载 BMC 抢占（`DROP_MODE 1`） | 1. **并非刷错固件**：双槽均为原装匹配的 `DK` 签名固件（`32.46.1006` / `MT_0000001078`）；<br>2. `B3220SH` 自托管存储卡在 `NV_DATA` 为空时默认将金手指 `PCI_BUS00` 设为 `Root Port`，与主板插槽形成 `Root Port <-> Root Port` 死锁；<br>3. 卡载旧版 BMC（`BF-23.04-4`）上电抢占内部 USB RShim 且不支持 `MAGIC_OSP_REQ` 让权协议；<br>4. Arm 为 `lifecycle Secured (development)`，拒收生产签名启动流 | 1. `FNP` Livefish 完整备份 32MB SPI Flash；<br>2. 构造 `MTCF` CRC16 `NV_DATA` 恢复 `PCIe Gen5 x16` Endpoint；<br>3. 经技嘉主板 BMC SMBus 跨 `PCA9545` 联合复位 `CEC+BMC` 夺回宿主机 RShim；<br>4. 合成 `devsigned 4.9.0` + 非压缩内核刷入 **`DOCA 3.6.1`**，经 IPMB 恢复 BMC 权限并 `mask` 防抢占，RoCEv2 双向实测 **272.62 Gb/s** |
| **卡 B** | 同批次 `900-9D3C6-00CV-DAA` 候选<br>（MAC 仅与卡 C 相差 28 个地址） | 宿主机 `lspci` 完全不可见、无 `/dev/rshim*`，卡载 BMC 与旧 Arm Ubuntu 带外在线但无凭据 | 与卡 C 同属 `B3220SH` `NV_DATA` 缺失导致金手指处于 `SEPARATED_HOST / Root Port` 模式 | 已沉淀完整可复用镜像、配置与 6 步标准 SOP（见第七章） |

### 1.2 一张 BlueField-3 上的五个独立组件域与两条平台控制面

在动手刷写前，必须把宿主机主板与 DPU 板卡上的所有控制器及通信路径彻底分清：

```mermaid
flowchart TB
    H["宿主机 Linux (Ubuntu 26.04.1)"] -->|"本地 KCS / IPMI"| G["技嘉主板 BMC (13.06.17)"]
    G -->|"PCIe 金手指 SMBus -> I2C 控制器 1 -> PCA9545 (0x73) 分支 3"| S["卡 C 侧带管理域 (FRU 0x50 与联合复位寄存器)"]
    S -.->|"硬件级联合复位"| B["卡载 BMC (AST2600 Moonraker)"]
    S -.->|"硬件级联合复位"| C["外部硬件信任根 (CEC1736 Glacier eRoT)"]
    O["运维管理网 (1GbE OOB)"] -->|"HTTPS Redfish / SSH"| B
    O -->|"带外 SSH"| A["DPU Arm 主处理器 (16 核 A78 + NVMe/eMMC)"]
    B <-->|"spi0.2: MCTP over SPI (PLDM / SPDM)"| C
    C -.->|"AP 固件验签授权"| B
    B <-->|"板内 I2C: IPMB"| A
    B -->|"板内 USB 后端"| R{"共享 RShim 仲裁器"}
    H -->|"PCIe 81:00.2 后端"| R
    R -->|"boot 引导流 / console 串口 / tmfifo_net0"| A
    A <-->|"ECPF / mlx5"| X["ConnectX-7 网络域 (32MB SPI NOR: 固件 + NV_DATA)"]
    H <-->|"PCIe Gen5 x16 (81:00.0 / 81:00.1)"| X
    X <-->|"2x 200GbE / NDR200"| P["QSFP112 物理网口 p0 / p1"]
```

> [!IMPORTANT] 切勿混淆“两个 BMC”与“三条更新路径”
>
> 1. **技嘉主板 BMC** 管理服务器插槽与金手指 SMBus 侧带信号，而 **卡载 AST2600 BMC** 是运行在 DPU 卡上的独立 OpenBMC 系统，二者账号、网络与复位范围完全独立。
> 2. **向 Arm 推送 `.bfb`** 走的是 RShim 引导通道（受 PSC 与 Arm ROTPK 熔丝校验）；**刷写网卡固件与 `NV_DATA`** 走的是 ConnectX-7 SPI Flash（受 CX7 RSA-4096 签名与 OTP `MEK` 校验）；**升级卡载 BMC/CEC `.fwpkg`** 则由卡载 BMC 转发至 `CEC1736 eRoT` 经 SPI/PLDM 验签。三者互不替代。

---

## 二、实例一：卡 A（`900-9D3B6-00CV-AAB`）工程样片密码学边界核查与无损跳升

### 2.1 为什么卡 A 绝对不能强改零售版 PSID `MT_0000000884`

最初排障时最常见的诱惑是：“卡 A 料号 `900-9D3B6-00CV-AAB` 与量产零售卡 `900-9D3B6-00CV-AA0`（`PSID: MT_0000000884`）硬件高度相似，能否用 `mstflint -ocr` 强刷 `0884` 固件将其转正？”

通过对卡 A 完整备份的 32 MiB SPI Flash（`full-flash.bin`）与全网 19 份官方 `0884` 镜像（涵盖 `32.37.1300` 至 `32.47.1026`）进行二进制与密码学深度比对，证实了一条硬性物理红线：

| 对比维度 | 卡 A 实机镜像 (`MT_0000000998`) | 零售量产镜像 (`MT_0000000884`) | 强刷后果 |
| --- | --- | --- | --- |
| PCI ID / Subsystem ID | `15b3:a2dc` / `15b3:2009` | `15b3:a2dc` / `15b3:0009` | 子系统 ID 不同 |
| `secure_fw` / `signed_fw` | `0` / `0`（未开启） | `1` / `1`（硬件验签开启） | 验签策略冲突 |
| `encrypted_fw` 标志 | **`0`（明文微码，ITOC 可直接解析）** | **`2`（先 RSA-4096 签名，再 AES-GCM 加密）** | 零售版 `BOOT2`、`ITOC` 及全部微码段熵值高达 `7.9993/8.0` |
| 芯片 OTP 对称密钥 `MEK` | **未烧录（`rom_gcm_en=0`）** | 出厂熔丝内置 `MEK` | **无 `MEK` 芯片无法解密 `encrypted_fw=2`，强刷 `-ocr` 必致 CX7 变砖** |

提取卡 A 当前 `32.39.3530` 内嵌的 `DBG_FW_INI` 证实，该固件已内置旗舰级 `Bluefield-3_9D3B6_P-Series_2p_VPI_NDR200_200GbE.prs` 配置且 `CRYPTO_POLICY = UNRESTRICTED(1)`。因此，**100% 保留 `32.39.3530`（`MT_0000000998`）不动、仅升级 Arm 侧 DOCA 软件栈**，是卡 A 最安全且满性能的方案。

### 2.2 破解 `PSC error -60`：245 KB 原生黄金 PSC + `4.13.0` 通用无 Capsule 底座

为什么向卡 A 推送任何官方正式版 BFB 甚至公开仓库遗留的 `mlxbf-bootimages-devsigned`（`4.0.3` / `4.7.0` / `4.9.0`）都会在传输约 `114,208` 字节处停机并报 `ERR[BL1]: PSC error -60`？

1. **PSC 阶段（拦截点）**：从卡 A 原系统 `mmcblk0boot0` 拆解出 `PSC_BL (id=36, 109,440 B)` 与 `PSC_FW (id=37, 136,192 B)` 后发现，其 `"NVDA"` Manifest 头部含有早期工程样片专用的测试密钥派生特征（`0x00112233 / 0xaaaaaaaa / 0xbbbbbbbb` 及全零 IV），与后续公开包均不兼容。
2. **Arm BL2/BL31/UEFI 阶段（豁免点）**：读取卡 A 的 Arm 安全状态发现，其 4 个 Arm ROTPK 熔丝槽全部为 `3:Free 2:Free 1:Free 0:Free`（`SB Disabled`）！这意味着**只要前两段 `PSC_BL + PSC_FW` 使用卡 A 自己的原生黄金组件通过了 PSC 校验，后面的 `BL2R → BL2 → DDR → BL31 → UEFI` 可以直接运行最新正式版 `mlxbf-bootimages-signed_4.13.0-13799`**（原生支持 `DOCA 3.x` 的 LZMA 内核解压）！

据此构建了卡 A 专用补丁工具链（`patch-doca-bfb-for-cardA.sh` 与 `cardA-safe-bf.cfg`）：
- 使用官方 `mlx-mkbfb` 将卡 A 原生 `PSC_BL + PSC_FW` 注入 `4.13.0-13799` 底座（剔除所有 UEFI Capsule `.cap`），生成 `7.1 MB` 通用引导底座 `cardA-base-4.13.0.bfb`；
- 在 `bf.cfg` 的顶层、`bfb_pre_install()` 与 `bfb_modify_os()` 三处同时置空 `bfrec`、锁定 `UPDATE_NIC_FW="no"`，并在新系统中通过 APT `Pin-Priority: -1` 永久禁止 `mlxbf-bootimages-signed` 自动覆盖 `mmcblk0boot0/1`。

### 2.3 四档逐级跳升与无损回滚实测

在卡 A 板载 `119.2 GB` NVMe SSD 上完成了从 `DOCA 2.5.6` 到最新 `DOCA 3.6.1` 的四档连续实机刷写：

| 升级档位 | 官方版本 | Arm OS 与内核 | `mmcblk0boot0/1` 校验 (`344a4ff9...b0751`) | NIC 固件 (`32.39.3530`) | 核心业务加速验证 |
| --- | --- | --- | --- | --- | --- |
| 第一档 | `DOCA 2.5.6 LTS` | Ubuntu 22.04.5 / `5.15.0-1092-bluefield` | **0 字节改动** | 原样保留 | 4 HCA + E-Switch `OFFLOADS` + OVS 2.17.8 正常 |
| 第二档 | `DOCA 2.9.5 LTS` | Ubuntu 22.04.5 / `5.15.0-1093-bluefield` | **0 字节改动** | 原样保留 | 4 HCA + E-Switch `OFFLOADS` + OVS 3.3.3 正常 |
| 第三档 | `DOCA 3.2.3 LTS` | Ubuntu 24.04.4 / `6.8.0-1026-bluefield` | **0 字节改动** | 原样保留 | 4 HCA + `ovs_doca 3.2.3005` + `DOCA-CT` 初始化成功 |
| **第四档** | **`DOCA 3.6.1`** | **Ubuntu 24.04.5 / `6.8.0-1037-bluefield`** | **0 字节改动** | 原样保留 | **4 HCA `ACTIVE` + `ovs_doca 3.6.1000` + `DOCA-CT` 正常** |

---

## 三、实例二（上）：卡 C（`900-9D3C6-00CV-DAA`）从“PCIe 彻底消失”到恢复双口 200GbE

相比卡 A，卡 C 与卡 B 的初始处境严峻得多：**宿主机 `lspci` 找不到任何 `15b3` 设备，没有 `/dev/rshim*`，即使进入主板 BIOS 将槽位强制降速至 `PCIe Gen1 (2.5 GT/s)` 并开启 `Non-PCIe Compliant Support`，插槽 Root Port 依然没有任何物理层 `RxDetect` 握手；带外虽能 ping 通卡载 BMC，但没有任何已知管理员密码。**

### 3.1 第一步：短接 `FNP` 进入 Livefish 恢复模式并完整备份 32 MiB SPI Flash

当 ConnectX-7 固件配置导致外部 PCIe 端口未启动时，板卡 PCB 上的 **`FNP`（Flash Not Present）** 硬件跳线是唯一免凭据的物理突破口：
1. 将服务器完全断电，短接卡 C 上的 `FNP` 跳线帽后重新上电；
2. ConnectX-7 BootROM 因检测到 `FNP` 有效而跳过 SPI Flash 固件引导，直接以硬件救援身份枚举在宿主机总线上：
   ```text
   81:00.0 Network controller [0280]: Mellanox Technologies MT43244 [BlueField-3 SoC Flash Recovery] [15b3:021c]
   ```
3. **铁律：未做全量校验备份前绝不写入任何一字节**。通过 `mstflint -d 81:00.0 -ocr` 完整导出整片 32 MiB SPI NOR Flash 为 `cardC-full-32m-raw.bin`（SHA-256：`8fe4476226dc6d5bdf0e7c15c7884743da4eab2f305f3f5058e8657cb4a4e328`）。

### 3.2 第二步：解析 32 MiB 闪存揭开真相——“根本不是刷错固件！”

离线解析 `cardC-full-32m-raw.bin` 顶部的硬件写保护区（`Top,1-Sectors`：`0x1ff8000` `MFG_INFO` 与 `0x1ff8140` `VPD_R0`）以及主备两个 16 MiB 固件槽后，推翻了“曾被刷错固件”的传言：

- **出厂真实身份**：`900-9D3C6-00CV-DAA`（**NVIDIA BlueField-3 B3220SH E-Series FHHL 48GB 自托管存储控制器**，`GA SECURED`，`DK IPN`）。
- **主备固件槽 100% 原装匹配**：
  - `Slot 0`（活动槽）：`32.46.1006`（`2025-07-31`），`PSID: MT_0000001078`，`Security Attributes: secure-fw, dev`；
  - `Slot 1`（备份槽）：`32.44.1036`（`2025-02-07`），同样为 `900-9D3C6-00CV-DAA_DK_Ax`（`PSID: MT_0000001078`），签名密钥 UUID 均为 `60cbbea0-01d4-11ed-910f-000000000000`。
- **PCIe 彻底消失的真正元凶**：
  查阅官方 `BF3220SH`（`900-9D3C6`）硬件手册第 5.12 节并核对闪存 `0x1f20000`（`NV_DATA` 配置分区）发现：**与标准 DPU（`B3220`）不同，`B3220SH`（Self-Hosted 自托管型号）面向无主机 CPU 的 JBOF 纯 NVMe 存储机箱设计，其固件出厂默认值为 `INTERNAL_CPU_MODEL = SEPARATED_HOST(0)`，并将金手指 `PCI_BUS00` 默认设为由卡上 Arm 驱动的下游 `Root Port` / `PCI_INACTIVE(0)`！**
  当 `0x1f20000` 处的 `NV_DATA` 分区被清空后，把一张默认处于 `Root Port` 模式的 `B3220SH` 插进 x86/EPYC 服务器主板插槽，两端都是 `Root Port`，物理层自然不会发生任何链路训练！

> [!CAUTION]
> **切勿对 `900-9D3C6-00CV-DAA` 强刷零售版 `00CV-DA0`（`MT_0000001075`）固件**：该卡芯片熔丝信任的是 `DK` 签名链（`UUID 60cbbea0-...`），强刷零售密钥（`UUID 539153a2-...`）会导致硬件验签拒绝。

### 3.3 第三步：构造 `MTCF` `NV_DATA` PCIe Endpoint 配置块并恢复宿主机枚举

反汇编明文 `IRON_PREP_CODE` 确认 ConnectX-7 早期启动代码会从 `MTCF` Sub-region 0（闪存偏移 `0x1f20400`）读取两条核心 TLV：
1. **`nv_global_pci_conf_4` (`TLV ID = 0x0097`)**：显式置位 `PCI_BUS00_ENABLE = 1`、`PCI_BUS00_HIERARCHY_TYPE = PCIE_ENDPOINT(0)`、`PCI_BUS00_WIDTH = PCI_X16(5)`、`PCI_BUS00_SPEED = PCI_GEN_5(4)`；
2. **`nv_internal_cpu_conf` (`TLV ID = 0x000c`)**：置位 `INTERNAL_CPU_MODEL = EMBEDDED_CPU(1)`、`INTERNAL_CPU_OFFLOAD_ENGINE = ENABLED(0)`（标准嵌入式 DPU 模式）。

每条第五代 `NV_DATA` 记录采用 12 字节 `tools_open_nv_hdr_fifth_gen` 头部，头部 `w2` 校验字采用 Mellanox 硬件 `CRC16`（多项式 `0x100b`，对大端打包的 `(w0 | 0xc0000000, w1)` 8 字节流附加 16 个零比特冲刷后异或 `0xffff`），数据区采用软件 `CRC16`。生成 64 KiB 扇区镜像 `cardC-nvdata-ep-64k.bin`（SHA-256：`b9db2b9183e6519676eedead77ddd94da7c28a5edec95f6777de772bd921d6b6`）并通过官方 `mstconfig -a raw2xml` 往返解析零误差核验后，仅向 `0x1f20000` 写入该 64 KiB 配置区（双固件槽 0 字节改动）：

```bash
sudo mstflint -d 81:00.0 -ocr wb /var/tmp/fnp-card-rescue/cardC-nvdata-ep-64k.bin 0x1f20000
```

断电拔除 `FNP` 跳线后重新开机，**宿主机 `lspci` 一次性完整枚举出卡 C 的全部 3 个 PCIe 功能（`81:00.0`、`81:00.1`、`81:00.2`），两个 200GbE RDMA 口立即 `ACTIVE / LINK_UP`，且卡内原本沉睡的旧 Arm Ubuntu 也首次在管理网上线！**

---

## 四、实例二（中）：谁先拿到 RShim？板载 BMC 占用排查与主板侧带联合复位接管

PCIe 枚举恢复后，宿主机生成了 `/dev/rshim0`（`DEV_NAME pcie-0000:81:00.2`），但重装 BFB 立即撞上了第二道高墙：**`/dev/rshim0/misc` 始终处于 `DROP_MODE 1`，驱动日志提示 `another backend already attached`，而卡 C 的板载 BMC 和旧 Arm 系统均无可用登录凭据。**

### 4.1 判读现场信号与排除无效路径

在 `DROP_MODE 1` 下，宿主机 `rshim` 驱动会主动忽略写入并对部分读取返回 `0`（例如此时读到的 `UP_TIME 0(s)` 并不代表 Arm 刚重启）。当时逐一验证并排除了四条常规路径：

| 尝试方向 | 实测现象与证据 | 未能解决归属问题的原因 |
| --- | --- | --- |
| **1. 宿主开启 `FORCE_MODE 1` 发送 `FORCE_CMD 1`** | 宿主 `rshim 2.5.7` 连续发送 10 次 `MAGIC_OSP_REQ (0x4f53505f524551)`，最终报错 `rshim0 failed to receive ownership transfer ack` | 让权协议需当前持有者配合应答 `MAGIC_OSP_ACK`。比对官方 BMC 固件样本：`24.01-5`（`rshim 2.0.18`）与 `24.04-6`（`rshim 2.0.27`）均无该处理线索，`24.07-14`（`rshim 2.0.41`）才可见；卡 C 后经确认运行更早的 **`BF-23.04-4`**，对端根本不会应答让权请求 |
| **2. 触发 SoC / NIC 复位 (`devlink fw_activate`)** | `MGIR.uptime` 归零，Arm 重启，但宿主机仍落入 `DROP_MODE 1` | SoC 复位不会重启独立供电的板载 AST2600 BMC，其内部 USB `rshim` 服务仍在持续刷新 `RSHIM_KEEPALIVE_MAGIC_NUM` |
| **3. 短接 `FNP` 走 `pcie-lf` 后端** | 退出 `DROP_MODE` 时同样检出 `another backend already attached` | 即便在 Livefish 模式下，BootROM 依然使能内部 USB RShim，板载 BMC 照样抢先挂载 |
| **4. 等待 UEFI 自动发起 `NVIDIA/BF/PXE`** | 在管理网口全程抓包，仅捕获到 Linux 启动后的 `Vendor-Class: "NVIDIA/BF/OOB"` | 卡内首启动项 `Boot0001* ubuntu` 完好有效，UEFI 直接引导本地系统，不会回退网络启动 |

### 4.2 破局思路：改变开始竞争的时间窗口

既然整机冷启动时，板载 AST2600 OpenBMC 总比经历漫长 DDR5 内存自检的 EPYC 服务器更早完成启动并占住内部 USB RShim，那么反过来思考：
**如果让宿主机 Linux 保持在线运行，仅通过技嘉主板 BMC 的 PCIe 金手指 SMBus 侧带通路，对卡 C 的“CEC + 板载 BMC 管理子系统”发起一次硬件级联合复位，趁板载 BMC 离线重启的窗口期让宿主机 `rshim.service` 主动重新探测 PCIe 后端，谁会先拿到 RShim？**

### 4.3 动手复位前的铁律：跨总线寻址与双重身份逐字节核验

PCI 地址 `0000:81:00.2` 是主机 CPU 的数据总线视角，而 IPMI `BUS-ID` 与 I²C 复用器通道是技嘉主板 BMC 的侧带视角，**绝不能靠槽位号盲猜总线并发出写指令**。

1. **分层甄别 IPMI I²C 读取返回码**：
   - 返回完成码 `0xCC`（公共通道 8）：主板 BMC 固件 `libipmimsghndlr` 先检查通道是否为已启用的 IPMB，未匹配即在发起 I²C 事务前拒绝；
   - 返回完成码 `0xFF` 且无数据：通用底层错误（分支未选通或从地址无应答），绝不等于“EEPROM 内容全为 `0xFF`”；
   - 命令成功且返回数据字节 `0xFF`：真实的寄存器读回值（如后续联合复位控制寄存器空闲态）。
2. **定位 `PCA9545` 复用器分支并严格恢复原态**：
   在主板 BMC 的私有适配器 1（IPMI `BUS-ID 0x03`）上探测到 `PCA9545` 复用器（7 位地址 `0x73`），初始状态连续 10 次读回 `0x02`（仅接通分支 1）；另一颗关联主板监控的 `0x71` 复用器读回 `0x00`（全程不动它）。按“记录原值 → 临时选通单分支 → 读取 `0x50`（请求字节 `0xA0`）FRU → 立即恢复 `0x02` 并回读确认”的规程逐一排查：

   | `BUS-ID 0x03` 下 `0x73` 分支 | 临时选通值 | FRU (`0x50`) 读取结果 | 管理器件应答 | 检查后恢复读回 |
   | ---: | --- | --- | --- | --- |
   | 分支 0 | `0x01` | 完成码 `0xFF`，无数据 | 完成码 `0xFF` | `0x02` |
   | 分支 1 | `0x02` | 完成码 `0xFF`，无数据 | 完成码 `0xFF` | `0x02` |
   | 分支 2 | `0x04` | 完成码 `0xFF`，无数据 | 完成码 `0xFF` | `0x02` |
   | **分支 3** | **`0x08`** | **完整读出 160 字节 FRU 头与板卡信息** | **成功应答** | **`0x02`** |

3. **两条独立物理路径的身份交叉确认**：
   将宿主机经 PCIe 读取的 VPD 只读记录，与主板 BMC 经 `BUS-ID 0x03 → 0x73 分支 3 (0x08)` 读回的 160 字节 FRU 从起始偏移逐字节比对——厂商标识、完整料号 `900-9D3C6-00CV-DAA` 与完整序列号（尾号 `Z0AZ5`）**100% 吻合**，彻底锁定操作目标就是当前插槽上的卡 C。

### 4.4 两次联合复位对照实验：精确夺回宿主机 RShim 归属

依据 NVIDIA 官方主板 SMBus 联合复位机制（作用范围为卡载 `CEC1736 + AST2600 BMC`，不影响宿主机与正在运行的 DPU Arm），先后进行了两次对照实验：

- **第一次实验（`17:39:46` — 单变量验证复位有效性）**：下发联合复位并在 1 秒内释放复位、将 `0x73` 恢复为 `0x02`。卡 C 板载 BMC 立即停止网络应答，约 54 秒后（`17:40:40`）恢复上线；期间 Arm 带外口连续 20 次 ICMP 探测全部在线，宿主机未重启。因本次**未在离线窗口内重启宿主机 `rshim.service`**，宿主机保持 `DROP_MODE 1` 不变——证明了“侧带复位生效”且对 Arm 无损，但宿主机在 `DROP_MODE 1` 下不会自动重新抢锁。
- **第二次实验（`17:46:57` — 窗口期主动重探测一举夺权）**：

```mermaid
sequenceDiagram
    participant G as "技嘉主板 BMC"
    participant B as "卡 C 板载 CEC 与 BMC"
    participant H as "宿主机 rshim.service"
    participant R as "卡 C RShim 硬件 (81:00.2)"
    G->>B: 17:46:57 经 0x73 分支 3 (0x08) 触发联合复位并释放 (寄存器恢复 0xFF)
    Note over G,B: 17:46:58 复用器 0x73 恢复原值 0x02 (0x71 保持 0x00)
    Note over B,H: 17:47:00 板载 BMC 离线无应答，Arm 持续在线，重启宿主机 rshim.service
    H->>R: rshim_access_check() 探测 scratchpad1 (此时无 USB 心跳竞争)
    R-->>H: 17:47:02 rshim0 attached
    Note over H,R: rshim0 skipping Force command (already attached)
    H->>R: 17:47:04 读取 /dev/rshim0/misc
    R-->>H: DROP_MODE 0, BF_MODE DPU mode, BOOT_MODE 1, UP_TIME 6874(s)
    Note over B,R: 17:47:49 板载 BMC 恢复应答，检测到宿主机保活心跳后自动退居让位
    H->>R: 17:49:01 持续复查 (墙钟推进 117s)
    R-->>H: DROP_MODE 0 稳固保持，UP_TIME 6991(s) (同步递增 117s，Arm 未重启)
```

这正是开篇那两行日志的来历：**因为板载 BMC 的 USB 后端在联合复位期间暂时退出，宿主机 `rshim.service` 在 `17:47:02` 探测时发现接口空闲，直接通过 `rshim_access_check()` 完成首次挂载（`rshim0 attached`）并开始每 `300ms` 写入宿主机保活魔数；随后走到 `FORCE_MODE` 分支时，因自身已是持有者，自然打印 `skipping Force command (already attached)`；等到 47 秒后板载 BMC 重启完毕再来探测时，攻守易形，板载 BMC 看到宿主机心跳后主动放弃抢占！**

---

## 五、实例二（下）：卡 C 安全刷入 `DOCA 3.6.1`、两处实战暗坑排雷与 BMC 权限恢复

拿到宝贵的 `DROP_MODE 0` 后，距离完美重装系统还有三道必须严密跨越的技术关卡：**第一，绝不能因重启宿主机 `rshim.service` 而丢掉当前会话；第二，卡 C 是 `DK` 安全卡，绝不能盲刷不匹配的引导链写坏 `mmcblk0boot0`；第三，刷完后必须恢复板载 BMC 管理权限并解决下次冷开机的 RShim 归属。**

### 5.1 第一关：纯内存模式（`BOOT_MODE 0`）零写入验签，精准命中 `devsigned` 启动链

利用 RShim 的 `BOOT_MODE 0`（仅从 `/dev/rshim0/boot` 向片内 SRAM/DRAM 推送 `7 MB` 纯引导链 `default.bfb`，不含安装器，对 `mmcblk0boot0` 与 SPI Flash **零字节写入**），先后实测了两套官方签名分支：

1. **推送官方生产签名 `mlxbf-bootimages-signed_4.13.0-13799`**：
   - 结果：**失败**，`/dev/rshim0/misc` 报告 `ERR[BL1]: PSC error -60`，串口输出 `PSC VERIFY_BCT timeout`。若此前盲目用完整生产包强刷并触发 `bfrec`，极易污染启动区！
2. **推送全量扫描归档的官方开发签名 `mlxbf-bootimages-devsigned_4.9.0-13378`**：
   - 结果：**一次通过（`PUSH_RC=0`）**！串口清晰打印出卡 C 的真实安全生命周期与板型识别：
     ```text
     NOTICE:  Running as 9009D3C600CVDAA system
     NOTICE:  BL2: v2.2(release):4.9.0-25-g0ce57e322
     NOTICE:  DDR POST passed.
     NOTICE:  BL31 built for hw (ver 2), lifecycle Secured (development)
     UEFI firmware (version BlueField:4.9.0-46-g7e3911bd4d-BId13378)
     Current Secure Boot State: disabled
     ```

### 5.2 第二关：接连排雷两处刷机实战暗坑

在合成 `DOCA 3.6.1` 安装镜像并调用 `bfb-install` 的过程中，现场先后排除了两个极具代表性的底层问题：

#### 暗坑一：`PCIE_RESET_DELAY 0` 导致 `ERROR: BlueField boot: bad magic number 0x5b1331ed`
- **成因**：前期调试遗留在 `/etc/rshim.conf` 中的 `PCIE_RESET_DELAY 0` 使 `rshim` 守护进程内部 `bd->reset_delay = 0`。当 `bfb-install` 从运行态 Linux 打开 `/dev/rshim0/boot` 时，`rshim_boot_open()` 触发 `SW_RESET` 后仅休眠 `500ms` 便灌入 BFB 数据流；此时 BlueField-3 BL1 尚未完成复位初始化，导致 BFB 头部的 `0x13026642` 魔数被截断丢弃。
- **不重启 `rshim.service` 的在线解法**：此时绝不能直接重启 `rshim.service` 去重读配置文件（在关闭板载 BMC RShim 前重启宿主服务可能惊动归属）。直接利用驱动原生支持的 `BOOT_RESET_SKIP` 接口，先手动完成复位并留足 4 秒稳定窗口：
  ```bash
  echo "BOOT_MODE 0" > /dev/rshim0/misc
  echo "SW_RESET 1" > /dev/rshim0/misc
  sleep 4
  echo "BOOT_RESET_SKIP 1" > /dev/rshim0/misc
  # 随后立即执行 bfb-install，完成后将 BOOT_RESET_SKIP 复位为 0
  ```

#### 暗坑二：`UEFI 4.9.0` 无法直接引导 `DOCA 3.6.1` 的 LZMA 压缩内核（`Failed to boot 'Linux from rshim'`）
- **成因**：`DOCA 3.6.1` 官方 BFB 内的 `dump-image-v0`（`13 MB`）采用了 `UEFI 4.12+` 才支持的非流式 LZMA 压缩格式；当使用 `4.9.0-13378` 开发签名 UEFI 作为内存引导底座时，UEFI 因无法识别 LZMA 头而报 `Failed to boot 'Linux from rshim'` 并回退引导旧系统。
- **无损转换解法**：将 `dump-image-v0` 通过 `lzma -dc` 解压还原为 `57 MB` 的标准 `Linux kernel ARM64 boot executable Image`（原生 `PE32+ EFI stub`），再用官方 `mlx-mkbfb` 与 `4.9.0-13378` 开发签名底座及 `DOCA 3.6.1` `initramfs` 重新封装校验。

### 5.3 第三关：三重写保护安全刷入 `DOCA 3.6.1` 并归档原厂 `4.12.0 DK` 启动分区

考虑到卡 C 原本 `mmcblk0boot0/1` 中存有比公开 `4.9.0` 更新的原厂 `BF3_ATF 4.12.0-27 / UEFI 4.12.0-19` `DK` 启动链，而 SPI Flash 中存有唯一的 `MT_0000001078`（`32.46.1006`）固件与刚修复的 `NV_DATA`，定制了安全安装策略 `cardC-safe-bf.cfg`：
- 显式声明 `UPDATE_NIC_FW="no"`、`WITH_NIC_FW_UPDATE="no"`、`WITH_BMC_FW_UPDATE="no"`、`UPDATE_ATF_UEFI="no"`、`UPDATE_BOOT=0`；
- 在 `bfb_pre_install()` 中向 `/sys/block/mmcblk0boot0/force_ro` 与 `mmcblk0boot1/force_ro` 写入 `1` 开启内核级块设备只读保护，同时清空 `.cap` 并替换 `bfrec` 为安全空操作脚本；
- 在 `bfb_modify_os()` 中通过 APT Pinning 封锁生产签名 `mlxbf-bootimages-signed` 包，防止日后 `apt upgrade` 误覆盖开发签名启动区。

执行 `bfb-install --bfb cardC-3.6.1.bfb --config cardC-safe-bf.cfg --rshim rshim0` 后：
- **一次刷写成功（`BFB_INSTALL_EXIT=0`）**：安装器自动清理旧 eMMC 与板载 NVMe，将 **`DOCA 3.6.1`（`bf-bundle-3.6.1-20_26.11_ubuntu-24.04_prod`，内核 `6.8.0-1037-bluefield`）** 安装至板载 **119.2 GB NVMe SSD（`/dev/nvme0n1`）**，并完成 Swissbit eMMC 固件在线升级；
- **原厂 `4.12.0 DK` 启动链 0 字节改动**：重启进入新系统后核验 `/dev/mmcblk0boot0` 与 `mmcblk0boot1`，SHA-256 均为 `cdf4fd4ea344d173a9adcd52660d99b0959471fb21461106c5db6eed3793420b`（与刷机前完全一致），第一时间导出归档至 `cardC-mmcblk0boot0-4.12.0-dk.bin`。

### 5.4 第四关：经 IPMB 恢复板载 BMC 权限、阻断冷启动 RShim 抢占与还原满速 `PCIe Gen5`

“一次侧带接管解决当下归属，关闭板载自启动解决下次开机谁先来。”新 Arm 系统就绪后，按三步完成最终收尾：

1. **经内部 IPMB 恢复板载 BMC (`BF-23.04-4`) 管理员会话**：
   - 注意 BlueField-3 板载 BMC 为 OpenBMC（非 BF2 时代的 AMI BMC，`ipmitool raw 0x32 0x66` 不会重置其密码），且其 PAM 策略要求 13–20 位含大小写/数字/特殊字符、**最多不超过 4 对连续字符（`|hex(c1)-hex(c2)|=1`，如 `123456` 会被拒）**，连续 4 次认证失败即触发 `pam_faillock` 锁定 `root` 账户 10 分钟。
   - 在卡 C Arm 系统内通过本地 IPMB 执行标准 IPMI 改密并冷复位 BMC（顺带清空 `/run/faillock` 内存计数），待公开端点 `/redfish/v1` 返回 `200` 后一次认证成功：
     ```bash
     # 在卡 C Arm Ubuntu 内执行
     sudo ipmitool user set password 1 '<符合复杂度策略的新密码>'
     sudo ipmitool user enable 1
     sudo ipmitool mc reset cold
     ```
2. **在板载 BMC 上停用并屏蔽内部 USB RShim 服务**：
   - 登录卡 C 板载 BMC SSH，执行 `systemctl disable --now rshim.service` 并进一步执行 `systemctl mask rshim.service && sync`（持久化创建 `/etc/systemd/system/rshim.service -> /dev/null`）。
   - **冷启动时序实机模拟验证**：完整重启板载 BMC，确认重启后 `rshim.service` 处于 `Loaded: masked / Active: inactive (dead)`；在板载 BMC 已完全在线的前提下再重启宿主机 `rshim.service`，宿主机秒级直连 `pcie-0000:81:00.2`、`DROP_MODE 0`。
   - *工程取舍说明*：此操作仅停用板载 BMC 争用内部 USB RShim 的守护进程，不影响 BMC 基础管理与 Arm 正常运行；但意味着后续不再通过板载 BMC Redfish/SCP 推送 BFB（若日后将该卡迁入无 CPU 机箱，只需登录板载 BMC 执行 `systemctl unmask rshim.service && systemctl enable --now rshim.service` 即可恢复）。
3. **全量还原主板 BIOS 与宿主机环境**：
   - 宿主机 `/etc/rshim.conf` 还原至与软件包 `dpkg -V rshim mstflint` 100% 一致的原始状态，清理全部临时排障脚本；
   - 清空技嘉主板 BMC Redfish `/Bios/SD` 与 `BootSourceOverride`，进入 UEFI BIOS 将 `PCIE_2 Link Speed`、`PCIE_4 Link Speed`、`Early Link Speed`、`Non-PCIe Compliant Support` 全部恢复为出厂 **`Auto`**。

---

## 六、救活后全维度压力验收与客观遗留边界

### 6.1 `PCIe Gen5 x16`、DOCA 硬件加速与 200GbE RoCEv2 实测指标

整机重启后，在未做内核调优的默认状态下完成全链路实测：

| 验收维度 | 实测数据与状态 |
| --- | --- |
| **宿主机 PCIe 链路** | 上游 Root Port `80:01.1` 与卡 C `81:00.0 / .1 / .2` 全部握手 **`Speed 32GT/s, Width x16`（PCIe Gen5 x16 满速，内核可用带宽 `504.112 Gb/s`，无任何降速）**，宿主与 Arm 可读设备 AER 错误总计为 `0` |
| **宿主机与 Arm RShim** | 默认原版 `/etc/rshim.conf` 下冷启直连 `pcie-0000:81:00.2`、**`DROP_MODE 0`**、`BF_MODE: DPU mode`、`BOOT_MODE: 1 (emmc)`；板载 BMC `rshim.service` 保持 `masked / inactive` |
| **Arm 计算、内存与存储** | 16 核 Cortex-A78 逐核绑定 SHA-256 计算一致；识别 **`47,533 MiB`（48 GB）DDR5**，`EDAC` 可纠正/不可纠正错误均为 `0`；系统运行于 `119.2 GiB` NVMe（SMART 0 错误，已用寿命 2%） |
| **DOCA 3.6.1 硬件卸载** | `ovs_doca 3.6.1000` 两座网桥硬件流表卸载正常；**DOCA DMA**（双 PF 各 32 项）、**AES-GCM** 加解密、**DEFLATE** 硬件解压、**4+2 纠删码（Erasure Coding）** 断块恢复逐字节比对全部通过 |
| **200GbE RoCEv2 吞吐与时延**<br>*(外接 200G DAC 双口回环，4 QP × 4×128KiB)* | - 单向持续有效载荷速率：WRITE **`182.017 Gb/s`**，READ **`182.030 Gb/s`**<br>- 双向并发有效载荷合计：WRITE **`272.620 Gb/s`**（短测峰值 `275.057 Gb/s`），READ **`221.464 Gb/s`**（短测峰值 `263.834 Gb/s`）<br>- 8 字节单笔时延：WRITE `P50 = 2.70 μs`、READ `P50 = 2.76 μs`，`P99 = 5.85–5.96 μs`<br>- 累计传输有效载荷 **`2.602 TB`**，CRC / 链路掉线 / 物理丢弃 / FEC 不可纠正块计数均为 **`0`** |

### 6.2 严谨区分三项独立遗留边界（不混同、不盲刷）

深度复核同时明确了卡 C 当前三项互不隶属的技术边界，供后续运维严格遵循：

1. **新 Arm (`DOCA 3.6.1`) 与旧板载 BMC (`BF-23.04-4`) 的反向 IPMB 通道跨代差异**：
   - Arm 查询 BMC（`ipmitool mc info / sdr / sel`、16 路电压）完全正常；但 BMC 反向查询 Arm 无响应（导致 BMC 侧 `dpu_eth`、`DPU.Version` 服务退出及 BMC 侧温度读数为空）。这是 NVIDIA 在 `DOCA 2.9.1 / BMC 24.10-LTSU1` 引入的不向后兼容 IPMB 通道调整所致（新 Arm 监听 `/dev/ipmb-5` vs 旧 BMC 轮询 `/dev/ipmb-0-10/20`）。日常温度监控应直接从 Arm 侧读取（实测满载 `mlx5` `59–64 °C`、NVMe `44–47 °C`）。
2. **`CEC1736 (0127_n02)` 对公开生产签名 BMC 包 (`26.10-12`) 的签名密钥授权拒绝 (`0x94`)**：
   - 经 Redfish 向 BMC 提交公开 `26.10-12` 升级包时，CEC 在验证阶段返回 `VERIFY_RESULT=148 (0x94)` / `FFF20415: AuthSigningKeyRevoked` 并安全超时退回 `IDLE`（待激活版本为空）。结合 SPDM 1.1 带签名测量（第 15、17 项候选密钥权限位图首字节为 `0xFE`，即 `bit 0 = 0` 允许、`bit 1 = 1` 禁止，而公开量产包均使用索引 `1`），表明该 `00CV-DAA`（`DK`）板卡的管理固件受特定授权公钥保护。**在未从原厂获取匹配 `DAA` 授权的 `_ipn` / `debug` 管理固件包前，保持现有稳定运行的 `BF-23.04-4 + 0127_n02` 组合，切勿反复尝试公开量产 `.fwpkg` 或强行断电试错。**
3. **CX 固件启动期 `ext_synd 0x8e34` 健康告警记录**：
   - 启动期记录早于管理固件测试且压测期间错误计数未递增（`fw_fatal` 为 `healthy`），与 BMC 版本及 RShim 无因果关系。建议保留日志向供应商核对 `MT_0000001078` 诊断码，且在计划断电前养成 **“先优雅关闭 Arm OS → 再关闭宿主机与切断电源”** 的规范流程以保护板载 NVMe。

---

## 七、同批次故障卡（卡 B）六步标准救砖 SOP 与核对速查

同属一批次的 `900-9D3C6-00CV-DAA` 故障卡可直接复用这套现成镜像与配置，按 6 步闭环救活：

1. **短接 `FNP` 上电并全量备份**：断电插上板卡并短接 `FNP` 跳线 → 开机确认 `lspci` 出现 `15b3:021c` → 执行 `mstflint -d <BDF> -ocr` 完整导出 32 MiB SPI Flash 并校验 `VPD_R0` 料号与 `PSID`（确认同为 `900-9D3C6-00CV-DAA` / `MT_0000001078`）。
2. **写入 `NV_DATA` 恢复 PCIe Endpoint**：执行 `sudo mstflint -d <BDF> -ocr wb cardC-nvdata-ep-64k.bin 0x1f20000` 并回读比对 SHA-256。
3. **拔除 `FNP` 冷启动验证枚举**：完全断电拔除 `FNP` → 开机确认 `lspci` 枚举出 `.0 / .1 (15b3:a2dc)` 与 `.2 (15b3:c2d5)`。
4. **夺取宿主机 RShim (`DROP_MODE 0`)**：检查 `/dev/rshim0/misc`；若为 `DROP_MODE 1`，先核对 PCI VPD 与对应槽位 SMBus 分支的 160 字节 FRU 完全一致，再经主板 BMC 执行 `CEC+BMC` 联合复位（立即恢复复用器原值），趁卡载 BMC 离线窗口执行 `sudo systemctl restart rshim`，确认日志出现 `rshim0 attached` 且 `DROP_MODE 0`。
5. **安全刷入 `DOCA 3.6.1` 并备份 `boot0`**：依次向 `/dev/rshim0/misc` 写入 `BOOT_MODE 0` → `SW_RESET 1` → `sleep 4` → `BOOT_RESET_SKIP 1`，执行：
   ```bash
   sudo bfb-install \
     --bfb /var/tmp/cardC-install/cardC-3.6.1.bfb \
     --config /var/tmp/cardC-install/cardC-safe-bf.cfg \
     --rshim rshim0
   echo "BOOT_RESET_SKIP 0" | sudo tee /dev/rshim0/misc
   ```
   待新系统上线后备份 `/dev/mmcblk0boot0`。
6. **恢复卡载 BMC 权限并屏蔽 USB RShim 自启**：登录新 Arm 系统，通过 `ipmitool user set password 1` + `ipmitool mc reset cold` 恢复板载 BMC 访问，登录板载 BMC 执行 `systemctl disable --now rshim.service && systemctl mask rshim.service && sync`。

### 附：日常只读状态核对命令清单（零副作用）

```bash
# 1. 宿主机侧核验 PCIe Gen5 x16 速率、RShim 归属与 NIC/BFB 版本清单
sudo lspci -vv -s 81:00.0 | grep -E "LnkCap:|LnkSta:"
systemctl is-active rshim.service
systemctl show rshim.service -p MainPID -p NRestarts
sudo grep -E "DEV_NAME|DROP_MODE|BF_MODE|BOOT_MODE" /dev/rshim0/misc
sudo mstflint -d 81:00.0 q
sudo mstflint -d 81:00.0 qbfb

# 2. 板载 BMC 侧核验 USB RShim 服务是否已停用屏蔽（需已有 BMC 登录权限）
systemctl is-enabled rshim.service
systemctl is-active rshim.service
```
