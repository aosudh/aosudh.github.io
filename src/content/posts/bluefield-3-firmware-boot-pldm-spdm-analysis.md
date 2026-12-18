---
title: "BlueField-3 固件通信、多域启动与管理固件更新深度调研：从 IPMB 跨代失联到 CEC 0x94 签名取证"
published: 2026-12-18
description: "基于 BlueField-3 B3220SH（900-9D3C6-00CV-DAA）实机协议抓包与固件拆解，系统梳理五域硬件拓扑、四条并行启动链、跨代 IPMB 通道迁移、PLDM Type 5 更新状态机、CEC1736 18ms 0x94 签名拒绝与 SPDM 0xFE 密钥位图取证，以及 CX 0x8e34 心跳停滞分析结论。"
image: "/assets/covers/bluefield-3-firmware-pldm-spdm.svg"
category: "网络 / 交换机"
tags: ["BlueField-3", "ConnectX", "PLDM", "SPDM", "BMC", "固件"]
pinned: false
draft: false
---

> [!NOTE]
> **实机调查基线**：NVIDIA BlueField-3 `B3220SH`（料号 `900-9D3C6-00CV-DAA`，现场编号卡 C，运行于 DPU 模式），宿主机为技嘉 `MZ33-CP1`（槽位 `PCIE_4`）。记录截至 2026 年 12 月 18 日；除明确标注的内核或芯片单调时钟相对计时外，文中现场时间均为北京时间（UTC+8），已隐去板卡序列号、内网地址及账户凭据。关于该卡前期恢复 PCIe Endpoint 枚举与主板侧带接管 RShim 的实操过程，可对照前篇记录：[NVIDIA BlueField-3 全流程救砖实战](/posts/bluefield-3-dpu-rshim-nvdata-recovery/)。

在这张 `BlueField-3 B3220SH` 完成系统重装后，现场同时观测到四组现象：

1. **计算与网络通路正常运行**：Arm 侧 Ubuntu 24.04.5 已从板载 NVMe 引导，两个 200GbE 物理口正常起链并卸载 OVS 硬件流表；
2. **板载 BMC 处于 `degraded` 且缺少 DPU 状态**：板载 OpenBMC 的 SSH 与 Redfish 均可正常登录，但无法读取 Arm 软件版本与网口属性，相关后台服务异常退出，温度传感器读数为空；
3. **带外升级板载 BMC 固件被硬件信任根拦截**：通过 Redfish 单独提交随 `DOCA 3.6.1` 发布的 BMC 固件包（`26.10-12`）时，请求已送达外部硬件信任根 `CEC1736`，在验签环节返回 `0x94`（`AuthSigningKeyRevoked`）并超时退回空闲；
4. **网卡子系统存在早期健康告警**：宿主机与 Arm 侧共 4 个 PCIe 物理功能（PF）均在启动早期记录 `ext_synd 0x8e34`，健康心跳寄存器停留在固定值，`fw_fatal` 保持正常。

BlueField-3 板卡内部包含多套独立的控制器、闪存分区与硬件信任域。**引导 Arm 操作系统、控制网卡硬件交换、运行板载带外管理以及核验管理固件签名，分别由不同芯片在各自总线上完成**，拥有独立的状态机与失败条件。

结合实机留存的日志、协议报文与离线固件拆解，可以将四组现象对应的底层机制逐一定位：

- **板载 BMC 停留在旧版 `BF-23.04-4` 源于前后两次独立事件**：第一次经 RShim 刷入 `DOCA 3.6.1` BFB 时，Arm 安装器按显式配置及缺省凭据规则跳过了管理固件组件，未向 `CEC1736` 发起更新会话；第二次在维护窗口经 Redfish 单独提交 `26.10-12` 时，流程进入 PLDM 传输，在 `CEC1736` 的 AP 签名授权检查处因 `0x94` 终止。
- **板载 BMC 读不到 Arm 版本与温度源于跨代 IPMB 通道迁移**：新装的 `DOCA 3.6.1`（Arm 侧）与旧版 `BF-23.04-4`（BMC 侧）在“BMC 反向查询 Arm”方向上使用了不同的 I²C/IPMB 控制器通道；“Arm 主动查询 BMC”仍维持原通道，因此正向可通、反向无应答。
- **`ext_synd 0x8e34` 来自 ConnectX 网络固件自身的早期状态**：该告警在 Arm 启动后第 `8.5` 秒（物理口起链前、单独提交 BMC 固件数小时前）即已触发，独立于板载管理域。
- **当前各固件域处于稳态**：正式更新会话已按超时机制自动退回 `IDLE`，`CEC1736` 与板载 BMC 的待激活（Pending）槽位均为空，全卡继续运行原有可引导的固件组合。

### 报告章节导览

| 调研核心问题 | 对应章节 |
| --- | --- |
| 板上有哪几个独立运行域？一条管理请求在板内经过哪些总线与协议封装？ | [一、多域硬件架构与板内通信拓扑](#arch) |
| 从服务器上电到网卡可转发数据，四条启动链如何并行推进、时钟如何对齐？ | [二、从上电到数据转发：四条并行启动链与时序对齐](#boot) |
| 板载 BMC 能正常登录，为何状态显示 `degraded` 且读不到 Arm 版本与温度？ | [三、板载 BMC 反向 IPMB 失联与四项失败服务定位](#ipmb) |
| BFB 重装改动了哪些组件？管理固件包如何经 PLDM 抵达 CEC 并在 18 ms 内返回 `0x94`？ | [四、软件交付边界、PLDM 更新状态机与 `0x94` 拒绝还原](#pldm) |
| SPDM 测量反映了怎样的密钥槽位策略？公开过渡包、开发包或断电重启能否改变结果？ | [五、信任根 SPDM 取证、36 份公开镜像普查与复位边界](#trust) |
| `0x8e34` 心跳停滞背后是什么机制？全卡各固件域最终如何定性与维护？ | [六、固件分析结论](#results) · [附录](#evidence) |

---

<a id="arch"></a>

## 一、多域硬件架构与板内通信拓扑

### 1.1 五个独立运行域与实机版本基线

一张带板载 BMC 的 BlueField-3 DPU 内部设有多处独立存储与运行环境，宿主机主板上的服务器 BMC 则位于板卡外部，承担服务器平台级管理。下表列出卡 C 当前的实机运行版本，并在右列对照 `DOCA 3.6.1` 随包版本与各域职责：

| 运行域 / 组件 | 卡 C 实机运行状态 | 职责范围与随包对照基线 |
| --- | --- | --- |
| **外部硬件信任根（eRoT）**<br>`CEC1736`（代号 Glacier） | `00.02.0127.0000_n02` | 板卡管理面的硬件信任根，负责在启动时核验板载 BMC 镜像，并统一处理自身与板载 BMC 的固件更新验签。`DOCA 3.6.1` 随包版本为 `0208` |
| **板载带外管理控制器**<br>`AST2600`（代号 Moonraker） | `BF-23.04-4`<br>构建号 `20230621102110` | 独立运行 OpenBMC Linux，对外提供 1GbE 管理网 SSH、HTTPS Redfish 及传感器监控服务。`DOCA 3.6.1` 随包版本为 `26.10-12` |
| **DPU Arm 早期引导固件**<br>ATF 与 UEFI | ATF `4.12.0-27`<br>UEFI `4.12.0-19` | 存放在 eMMC 硬件启动分区，负责 Arm 核早期初始化、EL3 运行时服务与操作系统引导选择。`bfvcheck` 建议配对 `4.17.1` 系列 |
| **DPU Arm 操作系统与软件栈** | Ubuntu `24.04.5`（内核 `6.8.0-1037-bluefield`）<br>`DOCA 3.6.1` / `BSP 4.17.1` | 安装在板载 NVMe SSD 上，运行 `mlx5` 驱动、OVS 流表卸载控制及上层应用。升级该层仅更新磁盘系统，其余芯片固件保持各自原有版本 |
| **ConnectX 网络子系统（CX）** | `32.46.1006`<br>PSID `MT_0000001078` | 承担 200GbE 以太网、RDMA 与硬件 eSwitch 转发。随包固件匹配工具对该内部 PSID 显示 `N/A`，需严格按专属 PSID 匹配镜像 |
| **宿主机与服务器主板** | 技嘉 `MZ33-CP1`，BIOS `R19_F13`<br>主板 BMC `13.06.17` | 负责整机供电、PCIe 枚举与插槽 SMBus 侧带访问。主板 BMC 与 DPU 板载 BMC 的系统、账号及复位范围彼此独立 |

核对底层日志与官方组件表时，需要先明确四处硬件标识与术语约定：

- **板卡完整料号与专属 PSID**：卡 C 完整料号为 `900-9D3C6-00CV-DAA`（48 GB 板载内存，插在 `PCIE_4` 槽），宿主机经 PCIe 读取的 VPD 与主板 BMC 经侧带 SMBus 读取的 FRU 在料号及序列号上逐字节一致；诊断记录中的 `APSKU` 为 `00000018`、`ECSKU` 为 `4b353681`。同属 `B3220SH` 系列的[官方兼容产品表][sku]中，相近料号 `00CV-DA0` 和 `00CV-GA0` 分别对应 `MT_0000001075` 和 `MT_0000001083`（NVIDIA 全系网卡 PSID 编号规则可参考站内 [ConnectX 固件逆向分析](/posts/connectx-firmware-reverse-analysis/)）。固件适配需精确核对到尾缀 `DAA` 与 `MT_0000001078`（同一发行版捆绑的镜像分类详见 [DOCA 3.6.1 组件表][doca]）。
- **CEC 语境下 `AP` 的指代对象**：在 `CEC1736`（eRoT）的架构定义与事件日志中，`AP`（Application Processor）专指受其保护的**板载 BMC（`AST2600`）**。为区分卡上两颗处理器，下文以 **Arm** 指代运行 Ubuntu 的 16 核 DPU 主处理器，仅在涉及 CEC 固件包头与验签记录时保留 `AP` 指代板载 BMC 镜像。
- **PLDM 八位版本编码**：`pldmd` 日志中的 `00230404` 与 `00261012` 分别对应板载 BMC 版本 `23.04-4` 与 `26.10-12` 的零填充数值格式。
- **Redfish 资源模型版本**：`/redfish/v1` 返回的 `ServiceRoot.v1_13_0` 描述接口遵循的 Redfish Schema 版本，板载系统实际固件版本记录在 `FirmwareInventory` 中。

### 1.2 板级通信拓扑与通道隔离边界

图 1 按逻辑请求流向展示宿主机、主板 BMC 与卡 C 内部各器件之间的通信通路。实线单向箭头表示主要发起方向，双向箭头表示两端均有主动交互，虚线表示复位控制或启动验签依赖（其中 FRU 读取与管理域联合复位共用插槽 SMBus 侧带入口，在卡内分别寻址各自的从设备）：

```mermaid
flowchart TB
    H["x86 宿主机"] -->|"本地 KCS / IPMI"| G["技嘉主板 BMC"]
    G -->|"槽位 SMBus / I²C 复用器"| S["板卡 FRU 与联合复位"]
    S -.-> B
    S -.-> C["CEC1736 eRoT"]
    O["运维端"] -->|"Redfish / SSH"| B["板载 BMC AST2600"]
    O -->|"带外 SSH"| A["DPU Arm Ubuntu"]
    B <-->|"MCTP over SPI"| C
    C -.->|"AP 认证"| B
    B <-->|"IPMB"| A
    B -->|"内部 USB"| R["共享 RShim"]
    H -->|"PCIe 81:00.2"| R
    R -->|"启动流、控制台、TMFIFO"| A
    A <-->|"mlx5 / ECPF 管理"| X["CX 固件与 eSwitch"]
    H <-->|"PCIe 81:00.0 / .1"| X
    X <-->|"数据收发"| P["p0 与 p1"]
    classDef external fill:#F0F3F7,stroke:#74869A,color:#213A51
    class O,H,G external
    classDef management fill:#E4F2FA,stroke:#347490,color:#12354D
    class S,B,C management
    classDef shared fill:#FFF2D2,stroke:#B77C17,color:#5F4104
    class R shared
    classDef plane fill:#E0F5EC,stroke:#328568,color:#174D3C
    class A,X,P plane
```

板卡涉及三条各司其职的管理与更新通路：**向 Arm 推送 `.bfb` 系统流**走 RShim 引导通道；**提交板载 BMC 或 CEC 的 `.fwpkg`** 由板载 BMC 接收后再经片间 SPI 交由 `CEC1736` 核验；**硬件复位板载管理子系统**则可经由服务器主板 BMC 的金手指 SMBus 侧带通路触发。下表梳理了七组通信路径的观测范围与隔离边界：

| 通信端点 | 物理接口与承载协议 | 现场可观测结果 | 独立于该通道的待核查项 |
| --- | --- | --- | --- |
| 运维端 → 板载 BMC | 1GbE 带外管理口，HTTPS / SSH | Redfish 资源树、升级任务状态、OpenBMC 日志 | DPU Arm 引导状态与 CX 网络固件健康度需另行检查 |
| 运维端 → DPU Arm | 同一 1GbE 带外物理口，Arm `oob_net0` | Arm Ubuntu SSH 会话、网络栈与应用服务 | 板载 BMC 服务状态与反向 IPMB 连通性需另行检查 |
| 主板 BMC → 板卡侧带 | PCIe 金手指 SMBus，经主板 I²C 复用器 | 实机完整读出 160 字节 FRU，并验证 `CEC+BMC` 联合复位 | 经主板 SMBus 下发 `.fwpkg` 的升级链路未在本平台启用 |
| 宿主机 → CX 网络域 | 标准 PCIe PF `81:00.0`、`81:00.1` | `mlx5` 驱动、RDMA、`devlink` 状态与 NIC 固件清单 | `81:00.2` RShim 归属权与 CX 健康心跳需另行检查 |
| 宿主机 / 板载 BMC → SoC | PCIe `81:00.2` 或板内 USB（争用同一 RShim） | BFB 引导流灌入、串口控制台、`misc` 状态与 `tmfifo_net0` | `DROP_MODE 0` 确认赢得接口归属；`tmfifo_net0` 地址需单独配置 |
| DPU Arm ↔ 板载 BMC | 板内 I²C 总线上的 IPMB（承载 IPMI 消息） | 传感器读数、SEL 事件、设备信息与软件版本查询 | 正向与反向查询使用不同总线配置，需双向分别验证 |
| 板载 BMC ↔ `CEC1736` | 板载 Linux `spi0.2`，MCTP over SPI（`EID 0`） | PLDM 固件更新、SPDM 硬件测量与厂商状态查询 | SPI 收发正常仅说明链路连通，镜像能否写入取决于 CEC 验签结果 |

围绕上述链路，现场同步核实了三项关联机制：

1. **主板侧带 MCTP 与串口重定向**：[NVIDIA 管理架构文档][manage]还描述了主板 BMC 经 SMBus 运行 MCTP（承载 PLDM 或 NC-SI）的能力；卡 C 现场仅使用侧带 FRU 读取与联合复位。板载 BMC 另支持[串口重定向模式][serial]转接 Arm UART，该入口与 RShim `console` 及带外 SSH 各自独立。
2. **1GbE 带外网口复用与内部 `VLAN 4040`**：板卡尾部 1GbE RJ45 口经内部交换同时服务板载 BMC（`eth0`）与 Arm（`oob_net0`）。[官方带外接口文档][vlan]另定义了内部私有 `VLAN 4040`，供 BlueField UEFI 或 BFB 安装环境与板载 BMC 进行板内 Redfish 通信；进入常规 Linux 后该 VLAN 未必保留。卡 C 的旧版 BMC 网卡快照仅列出 `lo` 与 `eth0`，而安装日志已确认当次跳过 BMC 更新由安装配置决定（见[第四章 4.1 节](#pldm)）。
3. **共享 RShim 仲裁与控制器局部总线号**：[RShim 接口][rshim]通过 `boot`、`console`、`misc` 与 `tmfifo_net0` 暴露 SoC 管理能力，同一时刻仅允许**宿主机 PCIe 后端**与[**板载 BMC 内部 USB 后端**][usb]之一持有访问权。此外，板载 BMC 日志中的 `busId=0` 对应 AST2600 片内第 0 号 I²C 控制器，与技嘉主板 BMC `ipmitool` 侧带命令使用的主板侧 `BUS-ID` 各自独立编号。

### 1.3 管理固件协议栈：从 Redfish 请求到 `CEC1736` 片间响应

板载 BMC 在管理固件更新流程中兼具双重角色：在管理网一侧，它是接收 HTTPS 请求的 Web 服务器；在面向 `CEC1736` 的片间链路上，它充当 PLDM 协议的**更新代理（Update Agent，UA）**，`CEC1736` 则作为**固件设备（Firmware Device，FD）**。**更新板载 BMC 自身固件时，同样由板载 BMC 将镜像经 SPI 递交给 `CEC1736` 完成验签与写入裁决。**

```mermaid
sequenceDiagram
    participant U as 运维端
    participant W as 板载 BMC 的 bmcweb
    participant D as BMC 内部服务与 pldmd
    participant M as MCTP 的 SPI 通道
    participant E as CEC 端点 EID 0
    U->>W: 经 HTTPS 提交管理请求
    W->>D: 交给相应的后台服务
    W-->>U: 更新请求可先返回任务编号
    D->>M: PLDM 帧和目标端点
    M->>E: 在 SPI 链路上传递
    E-->>M: 响应或设备主动请求
    M-->>D: 分发给对应协议处理程序
    D-->>W: 进度、完成状态或故障原因
    U->>W: 读取任务和固件清单
    W-->>U: 任务结果与运行版本
```

综合卡 C 的 Redfish 任务记录、`pldmd` 日志、SPI 转发服务记录与 CEC 事件日志，整条通信栈自上而下分为五层：

| 协议 / 软件层 | 卡 C 实机组件与设备节点 | 该层承担的职责 |
| --- | --- | --- |
| **Redfish / HTTPS** | `UpdateService`、异步 `Task` 资源、`FirmwareInventory` | 接收 `.fwpkg` 文件，创建异步任务编号，对外展示任务状态与固件清单 |
| **BMC 用户态调度** | `bmcweb`、OpenBMC D-Bus 对象、`pldmd` | 将上传任务转交后台守护进程，解析 PLDM 包头并推进组件级更新状态机 |
| **MCTP 传输层** | `mctp-spi-ctrl`、`mctp-spi-demux`（诊断工具经 `mctp-spi-mux` 发往 `EID 0`） | 负责端点寻址（`EID`）、分片重组与消息类型分发；`EID 0` 为该 SPI 链路的本地路由号，独立于 I²C 地址与密钥槽位 |
| **SPI 物理承载层** | Linux 设备 `spi0.2`（设备树兼容标识 `hgx,glacier`） | 板载 AST2600 与 `CEC1736` 之间的片间物理通道，可正常透传上层返回的验签拒绝消息 |
| **上层应用协议** | PLDM、SPDM、IANA 厂商自定义消息（VDM） | 复用同一条 `MCTP over SPI` 通道，分别承载固件更新、硬件测量证明与专用状态查询 |

探测 `EID 0` 支持的上层协议时，旧版 BMC 的 D-Bus 摘要属性仅列出 `01 7F`；直接向 `CEC1736` 发送 MCTP `Get Message Type Support` 查询后返回 **`01 05 7F`**，证实硬件原生支持 SPDM（随后也在实机上完成了 SPDM 1.1 签名测量）：

| MCTP Message Type | 承载协议 | 在本次调查中的实测用途 |
| --- | --- | --- |
| `0x01` | **PLDM**（平台级数据模型） | 协议能力发现、设备标识符查询、固件参数获取、固件传输状态机与取消控制 |
| `0x05` | **SPDM**（安全协议与数据模型） | 协商 SPDM 1.1、获取设备证书链及带随机数的 52 项实时签名测量值 |
| `0x7F` | **IANA 厂商定义消息（VDM）** | 读取 `CEC1736` 启动状态寄存器与导出 357 KB 内部事件日志 |
| `0x7E` | **PCI 厂商定义消息（PCI VDM）** | 本卡 `EID 0` 未宣告该类型，故未通过新版 NSM 通道调用 `QueryCodeAuthKeyPerm` |

> [!TIP] 协议解码要点：区分两个不同层次的 `0x05`
> 在 **MCTP 消息类型字段**中，`0x05` 表示 **SPDM**；在一条 MCTP 类型为 `0x01`（PLDM）的消息内部，**PLDM Type `5`（`0x05`）** 则表示 **PLDM for Firmware Update**。
>
> 以卡 C 两次 `UpdateComponent` 预检留下的 12 字节响应为例，剥离本地转发头后的前 6 字节 PLDM 报文为 **`03 05 14 00 00 00`**：`03` 为实例号，`05` 为 PLDM Type 5，`14` 为 `UpdateComponent` 命令码，随后三个 `00` 依次为**完成码**、**组件兼容性响应**和**兼容性原因码**。第 6 字节即为排查“组件集合是否完整（原因码 `0x08`）”的目标字段。

与之相比，板载 BMC 查询 Arm 软件版本与网口属性走的是板内短路径：BMC 本地查询服务直接发出 IPMI 请求，经 **IPMB（I²C）** 网桥送往 Arm 侧应答进程，全程绕开 `spi0.2` 与 `CEC1736`。一旦应答端未就绪或通道编号失配，请求会在 I²C 侧直接超时失败。

---

<a id="boot"></a>

## 二、从上电到数据转发：四条并行启动链与时序对齐

服务器上电后，板载管理域、Arm 计算域、ConnectX 网络域与宿主机各自按内部固件推进初始化。图 3 标示了四个启动域的职责依赖关系（宿主机 BIOS 也可按平台策略等待 DPU 初始化完成，参见[NVIDIA 启动协调说明][coord]）：

```mermaid
flowchart TB
    P["供电与各自复位条件满足"]
    P --> M1["CEC 建立自身运行环境"]
    P --> A1["BlueField SoC 早期引导"]
    P --> N1["CX 固件与网络硬件初始化"]
    P --> H1["宿主机 BIOS 与 PCIe 枚举"]
    M1 --> M2["认证 BMC 启动镜像"]
    M2 --> M3["AST2600 引导 OpenBMC"]
    M3 --> M4["管理网络与板载服务"]
    A1 --> A2["ATF 与 UEFI"]
    A2 --> A3["Linux、mlx5 与 IPMI 服务"]
    N1 --> N2["驱动与资源配置"]
    A3 --> N2
    H1 --> H2["宿主驱动与 PCIe RShim"]
    M4 -.->|"查询依赖应答端"| A3
    H2 -.->|"等待设备就绪"| N2
    classDef external fill:#F0F3F7,stroke:#74869A,color:#213A51
    class P,H1,H2 external
    classDef management fill:#E4F2FA,stroke:#347490,color:#12354D
    class M1,M2,M3,M4 management
    classDef plane fill:#E0F5EC,stroke:#328568,color:#174D3C
    class A1,A2,A3,N1,N2 plane
```

### 2.1 管理域启动：`CEC1736` 验签放行与 `AST2600` 进入用户态

板载 BMC 的启动镜像存放在受 `CEC1736` 保护的 SPI Flash 中，上电后须先经 `CEC1736` 核验放行。分析该阶段日志需区分 **`CEC1736` 自身双槽镜像**、**受保护的 AP（板载 BMC）双槽镜像** 以及 **BMC 启动完成通知**。卡 C 末次上电的 CEC 事件记录如下：

| CEC 启动日志关键节点 | 实机记录与诊断含义 |
| --- | --- |
| **双槽初检** | CEC 自身主备两槽一致；AP 备用槽（Slot 1）被标记为需恢复并跳过当次验签，由活动槽（Slot 0）承担引导 |
| **段内 `+11.889 s`** | **AP Slot 0 验签通过**，证实卡上在用的 `BF-23.04-4` 镜像具备受当前芯片认可的有效签名 |
| **段内 `+52.422 s`** | 收到 BMC 发回的启动完成通知（距验签放行间隔 `40.533 s`） |
| **后台同步** | 随后出现 AP 备用槽后台同步处理；事后回读主备两份 AP 槽的版本与摘要完全一致 |

通过 `0x7F` 厂商命令读取 CEC 启动状态，同样返回“主镜像认证成功、启动完成标志已置位、当前活动槽位为 `0`”。此处需区分三套各自独立的编号：**AP 镜像闪存槽 `0`**、**SPDM 设备证书槽 `0`** 与**固件签名公钥索引 `0`** 分别对应闪存分区、设备身份证书与固件更新授权。

`CEC1736` 放行后，`AST2600` 依次经 `U-Boot`、FIT 内核与只读 SquashFS 根文件系统（挂载于 `/run/image-rofs`）拉起 OpenBMC `systemd`。按 BMC Linux 自身单调时钟记录，SPI 转发服务在 `17.664 s` 启动、`22.775 s` 进入活动态，网络服务在 `22.973 s` 活动，串口登录在 `26.558 s` 活动（该时钟以 BMC 内核启动为零点，与 CEC 内部计时器各自独立计时）。由于 `systemd` 在个别非核心单元失败时仅将系统整体标为 `degraded` 并继续运行其余服务，SSH 与 `bmcweb` Redfish 得以正常提供管理访问。

### 2.2 计算域启动：Arm 的两次路径选择与介质分工

DPU Arm SoC 的启动包含两次路径选择：**第一步确定早期引导流来源（eMMC 硬件启动区或外部 RShim 传入的 BFB 流），第二步由 UEFI 选择目标操作系统环境（本地磁盘系统、PXE/HTTP 网络启动或 BFB 内置的内存安装器）**。

```mermaid
flowchart TD
    S["SoC 早期启动"] --> Q{"此次启动流从哪里来"}
    Q -->|"日常启动"| E["eMMC 选中的硬件启动区"]
    Q -->|"安装或恢复"| R["RShim 提供的 BFB 启动流"]
    E --> F["早期初始化并装入 UEFI"]
    R --> F
    F --> U["UEFI 枚举并选择启动项"]
    U -->|"从本地系统引导"| L["EFI 引导程序与内核"]
    U -->|"选择网络引导"| P["PXE 或 HTTP 启动环境"]
    U -->|"BFB 内核与 initramfs"| I["临时安装系统"]
    L --> V["卡 C 的 NVMe 根分区"]
    I -->|"按安装配置部署"| D["系统与选定的固件组件"]
    classDef external fill:#F0F3F7,stroke:#74869A,color:#213A51
    class S,F,U,P external
    classDef management fill:#E4F2FA,stroke:#347490,color:#12354D
    class R,I,D management
    classDef shared fill:#FFF2D2,stroke:#B77C17,color:#5F4104
    class Q shared
    classDef plane fill:#E0F5EC,stroke:#328568,color:#174D3C
    class E,L,V plane
```

对照[NVIDIA BlueField 启动流与 BFB 格式规范][boot]及[宿主机部署日志说明][hostdeploy]，BlueField-3 Arm 侧依次经过六个启动检查点：

| 启动阶段 | 核心动作与标志 | 该阶段常见的阻塞原因 |
| --- | --- | --- |
| **1. PSC 与 BL1** | 平台安全控制器（PSC）启动早期引导（官方串口样例可见 `PSC BL1 START`），核验引导头 | BFB 流头部截断，或固件签名分支（生产签名 / 开发签名）与芯片安全生命周期不匹配 |
| **2. ATF BL2** | 识别启动介质、完成 DDR5 内存自检（POST），装入后续固件与 UEFI | 内存训练异常或载荷校验失败 |
| **3. ATF BL31** | 建立 Arm EL3 运行时环境 | 运行时固件交接异常 |
| **4. UEFI（BL33）** | 枚举 eMMC、NVMe、PCIe 与网络设备，按引导顺序执行启动项及 [UEFI Secure Boot][uefi] 策略 | 缺少有效 EFI 引导项、网络引导未命中，或内核压缩格式超出旧版 UEFI 解压范围 |
| **5. Linux 内核与 initramfs** | 加载存储与总线驱动，解析并挂载根文件系统 | 根分区标识失配、文件系统损坏或安装脚本中断 |
| **6. systemd 与 DOCA 服务** | 启动 `mlx5`、OVS 虚拟交换、IPMB 应答服务（`mlx_ipmid`）及管理网配置 | 后台服务配置失配、NIC 固件健康告警或硬件流表未就绪 |

结合卡 C 的实测读数，可以厘清三项介质与安全机制分工：
- **eMMC 硬件启动区与 NVMe 根分区的分工**：宿主机 RShim 读到 `BOOT_MODE 1 (emmc)`，同时 Arm 挂载表显示 `/dev/nvme0n1p2` 为 `ext4` 根分区。前者反映 SoC 上电时从 **eMMC 硬件启动分区**（`mmcblk0boot0/1`，独立于 eMMC 用户区与 BMC 闪存）读取 ATF 和 UEFI；后者反映 UEFI 引导内核后从板载 **NVMe SSD** 挂载操作系统根目录。
- **带外网口 DHCP 厂商类别标识**：早期启动抓包中仅捕获到 `NVIDIA/BF/OOB`，未出现 `NVIDIA/BF/PXE`，对应卡内本地启动项有效、Linux 启动后在带外管理口发起常规 DHCP 请求的情形。
- **计算域与管理域验签链各自独立**：Arm 侧的 PSC / UEFI 安全启动链与管理域 `CEC1736` 的 AP 镜像验签链分别使用独立的硬件熔丝与公钥集合，两套信任链互不交叉。

### 2.3 网络域启动：DPU 模式下的 ECPF 与硬件交换路径

卡 C 运行于[嵌入式 DPU 模式（ECPF）][ecpf]：ConnectX 网络子系统加载 `32.46.1006` 固件后，由 Arm 侧嵌入式控制平面（ECPF）管理 NIC 资源与内嵌交换机（eSwitch）。宿主机 BIOS 可先行枚举出 PCIe 功能，面向宿主机的业务流量则需待 Arm 侧虚拟交换配置就绪后导通；流表规则卸载到硬件 eSwitch 后，匹配的业务报文直接在芯片硬件层完成线速转发。

| 观测位置 | 卡 C 实机证据 | 证实的工作层次 |
| --- | --- | --- |
| **宿主机 PCIe 总线** | 枚举出网络 PF `81:00.0`、`81:00.1` 及管理功能 `81:00.2` | 外部 PCIe 链路训练与 Endpoint 功能枚举正常 |
| **DPU Arm 内部 PCIe** | 枚举出 `03:00.0` 与 `03:00.1` 两个 PF | Arm 与宿主机分别通过各自 PCI 地址空间访问同一网络子系统 |
| **物理口与硬件交换** | `p0`、`p1` 双口 `Link up`，两座 OVS 网桥的硬件卸载计数随流量递增 | 物理收发链路与 eSwitch 硬件卸载规则均正常生效 |
| **RDMA 子功能（SF）** | 两个 SF 接口绑定 `mlx5_2`、`mlx5_3` 建立队列并完成收发 | RDMA 通路独立工作，与 `81:00.2` RShim 归属状态互不干扰 |
| **`mlx5` 健康监控** | `devlink health` 中 `fw` 报告器记录告警，`fw_fatal` 保持正常 | 常规健康告警与致命错误分属两个报告器，需配合心跳寄存器进一步定位 |

### 2.4 实机多域启动时序对齐：将三套时钟投射到同一时间轴

选取 2026 年 12 月 17 日 `23:26:47` 前后启动的 Arm Linux 实例，令 **Arm 内核启动起点为 `T = 0`**，根据同步采集的运行时间将板载 BMC、DPU Arm 与宿主机 Linux 三套单调时钟对齐到同一时间轴（表内时间对应内核日志首次打印该事件的时刻）：

| 相对 `T` 的时刻 | 发生域与实机事件 | 对时序与因果判断的约束 |
| ---: | --- | --- |
| **`-38.42 s`** | 板载 BMC OpenBMC 内核率先启动 | 此时 Arm 侧尚未进入 Linux 内核阶段 |
| **`-10.55 s` ~ `-7.60 s`** | BMC 启动 IPMB 网桥，`dpu_eth` 与 `DPU.Version` 发起查询失败并崩溃 | 请求发出时 Arm 侧 Linux 尚未启动，总线上无应答进程 |
| `+6.432 s` / `+7.141 s` | Arm 内核 `mlx5` 驱动初始化两个 PF 并读出 CX 版本 `32.46.1006` | 片内 PCIe 枚举与固件基础信息读取正常 |
| `+6.974 s` / `+7.686 s` | 两个网口识别到外部线缆在位 | 反映驱动首次识别时刻（线缆在上电前已接入） |
| **`+8.501 s` / `+9.205 s`** | **Arm 两个 PF 首次报告固件内部错误，打印 `ext_synd 0x8e34`** | **早于物理口起链、早于 eSwitch 卸载，也早于次日凌晨的 BMC 更新请求** |
| `+10.671 s` / `+10.728 s` | 物理口 `p0`、`p1` 相继报告 `Link up` | 已触发 `0x8e34` 的 CX 固件仍完成了 200GbE 物理起链 |
| `+13.248 s` ~ `+16.821 s` | eSwitch 进入 `offloads` 模式；随后两个 PF 达到健康心跳漏计阈值 | 硬件交换就绪与健康心跳停滞同时并存 |
| **`+21.752 s` / `+21.827 s`** | **Arm 注册 IPMB 从设备并发现板载 BMC** | 距早先 BMC 两项查询服务崩溃相隔约 **30 秒** |
| `+26.165 s` / `+26.420 s` | 两个 SF 设备同样报告健康心跳漏计 | 同一芯片上的多个功能观察到同一底层心跳异常 |
| **`+209.9 s` / `+220.4 s`** | 宿主机 Linux 完成启动，宿主 PF 随即报告同一 `0x8e34` | 宿主机晚启动 3 分半钟，排除了宿主机侧操作诱发本轮首次告警的可能 |

将此次冷启动（`23:26` 实例）与当天下午 BFB 重装后的热引导（`18:20` 实例）对照：`18:20` 实例当时处于 `PCIe Gen1 x16`、数小时后才接入回环铜缆，留存日志未见 `0x8e34`（宿主双 PF 健康错误计数为 `0`），同时已存在相同的四项 BMC 服务失败；`23:26` 实例前经历了主板 SEL 记录的约 9 秒断电区间（NVMe 上电计数 `+1`），宿主机恢复为 `PCIe Gen5 x16` 且带线缆开机，而更早的一份 `Gen1` 历史日志中也曾记录过 `0x8e34`。由于两次启动间有多项条件同时变化，且 `18:20` 实例缺少同口径的底层心跳寄存器采样，现有证据足以确认 **`0x8e34` 独立于 BMC 服务异常与后续固件更新操作**，尚不足以将冷启动、线缆、PCIe 速率或 ATF 版本中的单一因素定为 `0x8e34` 的唯一诱因。

---

<a id="ipmb"></a>

## 三、板载 BMC 反向 IPMB 失联与四项失败服务定位

### 3.1 双向 IPMB 的通道拆分与新旧设备树对照

[NVIDIA BlueField IPMI 说明][ipmi]将板内 IPMB 交互拆分为 **Arm 向 BMC 请求数据** 与 **BMC 向 Arm 请求数据** 两个方向。请求方向反转时，两端调用的 I²C 控制器、设备节点及守护进程均随之改变。

```mermaid
sequenceDiagram
    participant A as Arm 查询端
    participant B as 板载 BMC
    participant G as BMC 的 IPMB 网桥
    participant R as Arm 的 IPMI 应答端
    A->>B: 查询设备信息与 SEL 时间
    B-->>A: 返回 23.04，时间持续递增
    B->>G: 请求 DPU 网口与软件版本
    G--xR: 所选路径未收到有效应答
    G-->>B: busId=0，地址不可达
    Note over B,G: 两个查询服务在请求失败后崩溃
```

在卡 C 实机上执行正向查询（Arm → BMC），`ipmitool mc info` 与 `sel time get` 正常返回 `23.04` 且时间持续递增，证实正向 I²C 物理通路工作正常；反过来由 BMC 查询 Arm 时，`ipmbbridged` 连续报告 `busId=0`、`No such device or address`。比对实机运行状态与新版 BMC 离线镜像的设备树（Device Tree）配置，差异直接浮现：

| 核查对象 | 实机运行配置或离线镜像拆解结果 | 通道对应关系 |
| --- | --- | --- |
| **Arm 实机**<br>（`DOCA 3.6.1`） | `mlx_ipmid` 与 `set_emu_param` 正在运行；Moonraker 配置主控总线 `1`、应答总线 `5`，内核注册 `1-1011` 与 `5-1030`，`ipmi_sim` 打开 `/dev/ipmb-5` | 新版 Arm OS 的应答进程正常运行，监听在专用反向通道（SoC 侧 I²C 5） |
| **板载 BMC 实机**<br>（旧版 `BF-23.04-4`） | 设备树将 `ipmb-0@10` 与 `ipmb-0@20` 均挂在控制器 `0` 下，I²C 9 处于 `disabled`；进程打开 `/dev/ipmb-0-10` 与 `/dev/ipmb-0-20` | 旧版 BMC 仍从控制器 `0` 发起反向查询，与日志 `busId=0` 无应答一致 |
| **新版 BMC 离线镜像**<br>（`BF-26.10-12` 拆包） | 默认 Moonraker 设备树保留 `ipmb-0@10`，同时**启用 I²C 9 并将反向通道迁至 `ipmb-9@20`** | 新版固件已将反向查询迁往独立 I²C 控制器（两端芯片各自编号，Arm 侧 `5` 对应 BMC 侧 `9`） |

两段机制共同决定了现场表现：上电早期（`-10.55 s`），BMC 早于 Arm 应答端注册约 30 秒发起请求，导致首轮超时；待 Arm 稳定运行后，BMC 反向查询依然连续失败，则源于 **[BlueField BMC 24.10-LTSU1 引入的专用 IPMB I²C 接口迁移][ipmbmove]**——卡上 `DOCA 3.6.1` Arm 系统已切换至新通道 `/dev/ipmb-5`，旧版 `BF-23.04-4` BMC 仍向原控制器 `0` 发送请求。

### 3.2 四个失败 `systemd` 单元的分类定位与传感器盲区

板载 BMC 中 `systemctl --failed` 列出的 4 个失败单元分属三类独立原因：

| BMC 失败服务单元 | 日志报错与直接原因 | 现场影响范围 |
| --- | --- | --- |
| `xyz.openbmc_project.Settings.dpu_eth` | `sendRequest to ipmbRequestData` 失败后触发 `SIGSEGV` 段错误退出 | BMC Redfish/D-Bus 缺少 DPU 网口属性；Arm 侧真实网口照常收发 |
| `xyz.openbmc_project.Software.DPU.Version` | 同类反向 IPMB 请求失败后触发 `SIGSEGV` 段错误退出 | BMC 固件清单缺少 Arm OS 版本项；Arm 系统状态需从带外 SSH 或 RShim 查看 |
| `obmc-mellanox-mac-syncd` | 从主 U-Boot 环境读取 `ethaddr` 失败，进程以状态码 `1` 退出 | BMC `eth0` 仍从芯片获得可用 MAC 并正常联网，主备环境同步未完成 |
| `rngd` | AST2600 设备树中硬件真随机数（TRNG）节点处于 `disabled`，缺少 `/dev/hwrng`，服务文件残留未展开变量 | BMC 硬件熵收集未启用（`26.10-12` 离线设备树中 TRNG 同样保持 `disabled`）；Arm 随机源独立可读 |

反向 IPMB 通道失配也直接造成了带外传感器读数空缺：[NVIDIA BMC 传感器清单][sensor]将 `bluefield_temp`、`p0_temp`、`p1_temp` 及网口链路信息列为经 IPMB 轮询获取。在卡 C 上，BMC 侧前后两次读取三路温度均显示无读数，两个链路传感器仅返回 `0x00`；同时 Arm 本地读取 `mlx5` 温度稳定在 `59–64 °C` 且双口 `200GbE` 已起链（测试所用的无源 DAC 铜缆本身亦无光模块温感）。因此**日常运维需直接从 Arm 侧或宿主机 `mlx5` 接口采集温度与链路指标**。

---

<a id="pldm"></a>

## 四、软件交付边界、PLDM 更新状态机与 `0x94` 拒绝还原

### 4.1 六类交付载体与卡 C 重装时的组件跳过记录

依据[NVIDIA 官方镜像类型与更新方式说明][methods]，不同形态的软件包由各自的执行环境解析并写往不同存储介质：

| 交付载体 / 入口 | 实际解析与执行主体 | 覆盖的目标组件 | 验收核对重点 |
| --- | --- | --- | --- |
| **完整 `BF-Bundle`（`.bfb`）** | 经 RShim 送入启动流，由内存中运行的 Arm 临时安装环境执行 | Arm OS、DOCA 软件栈，以及**按 `bf.cfg` 策略选定**的 ATF/UEFI、NIC、BMC、CEC 固件 | `/root/Ubuntu.installation.log` 及各组件的独立运行版本 |
| **纯固件包 `BF-FW-Bundle`（`.bfb`）** | 专用固件部署环境（常用于在保留现有 Arm OS 时批量更新固件） | 包内所含的 ATF/UEFI、NIC、BMC、CEC 等多项组件 | 各子组件升级任务结果与对应的复位激活条件 |
| **PXE / HTTP / ISO 网络安装** | Arm UEFI 网络协议栈与远程安装环境 | 取决于所选载荷与安装应答配置 | 先确认 UEFI 实际进入网络引导，再核查安装日志 |
| **Arm 系统包（`.deb` / `.rpm`）** | Arm Ubuntu 包管理器及包内脚本 | 用户态软件、驱动库，或将待刷写的镜像文件释放到磁盘目录 | 区分“镜像文件已释放到磁盘”与“已实际刷入硬件芯片” |
| **单组件管理包（`.fwpkg`）** | 板载 BMC 更新代理（`bmcweb` + `pldmd`）与 `CEC1736` | 包头描述符指定的受保护组件（板载 BMC AP 或 CEC 自身） | Redfish `Task` 状态、PLDM 阶段码、CEC 日志及待激活槽位 |
| **ConnectX 网卡固件包** | `mstflint` / `mlxfwmanager` 与 CX 芯片自身 | 与板卡 `PSID` 匹配的 ConnectX 网络固件（[MFT 安全固件机制][mft]在启用前核验签名） | NIC 存储版本、运行版本、[`devlink fw_activate`][fwact] 或复位范围 |

复盘卡 C 在 2026 年 12 月 17 日的 Arm 重装记录，各阶段动作边界清晰：

1. **送入引导流（`18:13:52`）**：宿主机取得 PCIe RShim 控制权（`DROP_MODE 0`）后，于 `18:13:52` 触发 RShim 软件复位并装入 `DOCA 3.6.1` BFB 启动流。
2. **安装器按配置跳过底层固件**：BFB 在内存中拉起临时安装环境（此次用于启动安装器的内存早期固件独立于 eMMC 持久启动区）。新系统留存的 `/root/Ubuntu.installation.log` 记录了 `WITH_NIC_FW_UPDATE="no"`、`WITH_BMC_FW_UPDATE="no"` 与 `UPDATE_ATF_UEFI="no"`；第 `1992–1993` 行同时记录因 BMC 升级凭据变量未定义，安装器直接跳过 BMC 组件。因此在 12 月 17 日重装期间，安装环境未向 `CEC1736` 发起过 `26.10-12` 更新请求。
3. **新系统引导与版本对照（`18:19:11` ~ `18:20`）**：安装完成后 Arm 从 NVMe 进入 Ubuntu 24.04.5 与 `DOCA 3.6.1`，eMMC 启动区的 ATF/UEFI（`4.12.0`）、CX 固件（`32.46.1006`）以及管理域的 BMC/CEC（`23.04-4` / `0127_n02`）均维持原状，`bfvcheck.service` 报告的正是这组存量版本与 `DOCA 3.6.1` 推荐表的差异。

此外，[部分 BSP 升级文档][bfbmin]提及的“`23.07` 最低 BMC 版本要求”主要约束**从 BFB 脚本自动升级 BMC** 的入口；次日凌晨在 `23.04-4` 上直接通过带外 Redfish 提交 `.fwpkg` 时，`bmcweb` 与 `pldmd` 均正常完成了包解析与组件转发，实际拦截发生在后续 `CEC1736` 硬件签名核验阶段。

### 4.2 管理固件包（`.fwpkg`）多层结构与离线校验

同一份管理固件 `.fwpkg` 既可封装在 Arm 仓库的 `.deb` 包内，也可直接置于完整 `.bfb` 的 `initramfs` 中。板载 BMC 的 `pldmd` 接收文件后，先解析外层 **PLDM 包头**以匹配设备描述符并读取组件偏移；自该偏移往后，依次为**组件签名头**与**受摘要保护的载荷正文**：

```text
发行载体     DEB / RPM 软件包，或嵌套在 BFB initramfs 中的文件
└─ FWPKG     PLDM 包头、适用设备记录（UUID / IANA / 字符串描述符）、组件表、包头 CRC32
   └─ 组件镜像（自组件表指定的字节偏移起算）
      ├─ 组件签名头   头部版本、候选密钥索引、权限位图/策略字段、P-384 公钥、正文 SHA-384 摘要、ECDSA 签名
      └─ 封装载荷正文 由签名头摘要严格绑定（含尾部填充或元数据块，边界依具体头格式定义）
```

拆解原厂 `DOCA 3.6.1` 中的板载 BMC 升级包（`26.10-12`）与 CEC 升级包（`0208`），两者的字节级结构参数如下（表内组件头偏移均**从各自组件签名头起点归零起算**）：

| 拆包结构参数 | 板载 BMC 包（`26.10-12`） | `CEC1736` 包（`0208`） |
| --- | --- | --- |
| **内部组件标识** | `cec1736ApFw-00261012` | `cec1736Ecfw-00.02.0208.0000` |
| **PLDM 组件分类 / 组件 ID** | `0x000A` / `0x0018`（十进制 `24`） | `0x000A` / `0xFF00` |
| **`.fwpkg` 文件总长度** | `67,105,977` 字节 | `198,461` 字节 |
| **外层 PLDM 包头长度** | `185` 字节（含 IANA、UUID 及 `GLACIERDSD` 描述符） | `189` 字节（含 IANA 与 UUID 描述符） |
| **内层组件签名头格式与长度** | AP 专用签名头，`1,024` 字节 | PHCM v5 签名头，`896` 字节 |
| **受 SHA-384 摘要保护的载荷长度** | `67,104,768` 字节 | `197,376` 字节（含末尾 128 字节尾块） |
| **组件头内的候选签名密钥索引** | 组件头 `+0x0C` 处 = **`0x01`** | 组件头 `+0x18` 处 = **`0x01`** |
| **实机正式更新窗口提交情况** | **仅正式提交过 1 次** | 未在正式更新中提交正文（仅做过早期阶段预检） |

针对这两份文件及卡 C 现役环境，四层离线检查分别确认了以下事实与剩余待测项：

| 校验层级 | 离线核验结论 | 仍需目标芯片实机裁决的事项 |
| --- | --- | --- |
| **1. 原厂发布清单一致性** | 本地文件与 NVIDIA 官方发布清单逐字节吻合，文件完整无损 | 该通用发布件与 `00CV-DAA`（`DK`）板型的授权匹配关系 |
| **2. PLDM 包头 CRC32 与 `libpldm` 解码** | 提取卡 C `/run/image-rofs` 中现役 `23.04-4` 的 `pldmd` 与 `libpldm` 离线验证，两份单组件包均正常解析，旧代理支持以 `TransferFlag = 0x05`（`StartAndEnd`）发送单条组件表 | 包头携带的签名公钥在卡 C 芯片内的信任状态 |
| **3. ECDSA P-384 签名与载荷 SHA-384** | 签名头自带公钥可验过头部签名，载荷正文摘要与头部记录完全一致 | `CEC1736` 片内 OTP 熔丝、密钥权限位图与防回滚策略的放行结果 |
| **4. 公开 `0127_n02` 镜像结构检视** | 可定位 PHCM 头与封装载荷边界（内部可执行代码未公开明文） | 需以实机 PLDM 会话响应与 CEC 事件日志为准 |

### 4.3 PLDM Type 5 更新状态机与单组件预检实测

正式提交前，先通过发现命令确认了卡 C 上 `CEC1736` 的 PLDM 协议能力（对照 [DMTF PLDM Base DSP0240][base] 与 [PLDM Firmware Update 1.0 DSP0267][pldm]）：
- `GetPLDMTypes` 返回首字节 `0x21`，声明支持 **Type 0（Base）** 与 **Type 5（Firmware Update）**，`GetPLDMVersion` 均报告 `1.0.0`（早期命令行工具菜单漏列了 Type 5，底层原始发现响应证实完整支持）。
- Type 5 的 `GetPLDMCommands` 位图前四字节为 `06 00 FF 3F`（其余为零），声明支持发现命令 `0x01`、`0x02` 以及更新控制命令 `0x10`–`0x1D`。

标准 PLDM 固件更新流程如图 6 所示。其中最核心的交互特征出现在 `UpdateComponent` 之后：**上层由管理员向 BMC 提交完整文件，进入 `DOWNLOAD` 状态后，下层转为 `CEC1736`（FD）主动按偏移和长度向 BMC `pldmd`（UA）发送 `RequestFirmwareData` 拉取数据块**。由于 `CEC1736` 会率先拉取组件开头的签名头并在片内校验，一旦检出密钥未获授权，即可在拉取首部阶段提前中止并进入验证失败流程，无需传完 67 MB 整包。

```mermaid
sequenceDiagram
    participant U as BMC 更新代理 UA
    participant F as CEC 固件设备 FD
    U->>F: QueryDeviceIdentifiers / GetFirmwareParameters
    F-->>U: 设备描述符、能力、活动与待激活版本
    U->>F: RequestUpdate，申报适用组件数量
    F-->>U: 能否进入更新模式及可选数据需求
    U->>F: PassComponentTable，逐条提交组件信息
    F-->>U: 组件响应与原因码
    Note over U,F: 表完成后进入 READY XFER
    U->>F: UpdateComponent，提供本组件版本和长度
    F-->>U: 兼容性判断，接受后进入 DOWNLOAD
    loop 传输一个组件的所需数据
        F->>U: RequestFirmwareData，指定偏移和长度
        U-->>F: 返回对应的组件数据
    end
    F->>U: TransferComplete，报告传输结果
    U-->>F: 确认
    F->>U: VerifyComplete，报告验证结果
    U-->>F: 确认
    alt 验证成功且应用完成
        F->>U: ApplyComplete，报告应用结果
        U-->>F: 确认并判断还有无下一组件
        U->>F: 满足条件后发起激活或安排后续复位
    else 验证失败
        Note over U,F: 记录首个具体错误，查明如何退回空闲
    end
```

各协议阶段与卡 C 状态机的对应关系如下：

| PLDM FD 状态 | 核心协议命令交接点 | `CEC1736` 在该阶段的处理逻辑 |
| --- | --- | --- |
| `IDLE` | `0x01` / `0x02` / `0x1B GetStatus` | 无进行中的更新会话；可查询当前活动版本与待激活（Pending）版本 |
| `LEARN COMPONENTS` | `0x10 RequestUpdate` → `0x13 PassComponentTable` | 接收本次会话申报的组件列表（单条表使用 `StartAndEnd = 0x05`），核对组件标识与版本 |
| `READY XFER` | 组件表接收完毕，等待 `0x14 UpdateComponent` | 对具体待传组件执行二次兼容性检查 |
| `DOWNLOAD` | `0x15 RequestFirmwareData` → `0x16 TransferComplete` | **FD 主动按偏移拉取数据**；读取首部签名头发现授权冲突时可立即触发拒绝 |
| `VERIFY` | `0x17 VerifyComplete` | 向 UA 报告镜像验证结果码（如通过或 `0x94` 等错误码） |
| `APPLY` | `0x18 ApplyComplete` | 验证通过后将镜像迁移至目标非易失存储区（卡 C 正式任务止步于 `VERIFY`，未进入 `APPLY`） |
| 激活 / 取消控制 | `0x1A ActivateFirmware`；取消用 `0x1C` / `0x1D` | `0x1C` 取消当前组件，`0x1D CancelUpdate` 终止整个会话并退回 `IDLE` |

在能力检查中，卡 C `GetFirmwareParameters` 枚举出 BMC 与 CEC 两个组件，且固件设备能力字第 3 位为 `0`（按 [DSP0267 能力定义][partial]表示要求完整组件集，禁用 Partial Updates），同时两份原厂管理包又各自仅含单个适用组件（`NumberOfComponents = 1`）。为验证单组件包在入口阶段的兼容性，12 月 17 日晚间在卡 C 上执行了四次毫秒级预检并立即下发取消（表内耗时取自板载 BMC 单调时钟，统计收到阶段应答至发出取消的间隔）：

| 预检时刻（12 月 17 日） | 测试目标包与推进到的最后阶段 | 关键应答码 | 停留至取消耗时 | 取消后回读状态 |
| --- | --- | --- | ---: | --- |
| `20:12` 左右 | BMC `26.10-12` → `PassComponentTable` | 接受单条组件记录 | `45.563 ms` | `READY XFER → IDLE` |
| `20:18` 左右 | CEC `0208` → `PassComponentTable` | 接受单条组件记录 | `49.054 ms` | `READY XFER → IDLE` |
| `20:56:24` | BMC `26.10-12` → `UpdateComponent` | **`00 00 00`** | `53.557 ms` | `DOWNLOAD → IDLE` |
| `20:57:11` | CEC `0208` → `UpdateComponent` | **`00 00 00`** | `49.764 ms` | `DOWNLOAD → IDLE` |

对照 [DSP0267 组件响应码表][compcode]，若设备在 `UpdateComponent` 阶段因“镜像集合不完整”拒收，将返回 `00 01 08`；实机对两份单组件包均返回 **`00 00 00`** 并顺利进入 `DOWNLOAD` 发出 `RequestFirmwareData`（后两次各记录 94 个本地转发事件，因未供给镜像正文且随即取消，出站消息仅含完成码字节；这也说明此类预检已进入更新状态机，操作后须核实退回 `IDLE`）。实测证实 **`CEC1736` 在组件表与 `UpdateComponent` 入口阶段完全接受 `NumberOfComponents = 1` 的原厂单包请求**。

### 4.4 正式提交还原：从 Redfish 任务报错到 CEC 日志中的 `18 ms` 拒绝

12 月 18 日凌晨维护窗口内，经板载 BMC 的 HTTPS Redfish `UpdateService/update` 接口（应用时机 `OnReset`）正式提交了 **BMC `26.10-12`** 原厂包（仅提交此一次，未提交 `CEC 0208` 正文，事后亦未执行断电重启）。从 Web 接口到底层芯片日志，各层观测记录一致指向 AP 签名密钥授权拒绝：

| 观测层 | 实机捕获记录 | 技术判读 |
| --- | --- | --- |
| **1. Redfish 初次应答** | HTTP `202 Accepted`，创建 `Task 0`，初态 `Running / OK` | `bmcweb` 已接收文件并交由后台服务发起更新 |
| **2. Redfish 最终任务** | 进度 `100%`，终态 `Exception / Critical`；组件 `24` 报 `VerificationFailed`，提示**安全密钥已吊销** | 任务已执行完毕并终止于失败状态（`100%` 表示任务流程结束，成败由 `TaskState` 与错误消息决定） |
| **3. 板载 BMC `pldmd`** | `00:30:27`，目标 `EID=0`，组件 `cec1736ApFw-00261012`，记录 `VERIFY_RESULT=148` | 十进制 `148` 对应十六进制 **`0x94`**，直接关联该份 AP（BMC）升级包 |
| **4. `CEC1736` 内部事件** | 事件码 `FFF20415`，子状态 `05`（`AuthSigningKeyRevoked`） | 硬件信任根将该镜像归入“签名密钥未获授权 / 已吊销”类别 |
| **5. 会话超时收尾核查** | 短暂处于 `VERIFY` 后，于 `00:33:27`、`00:33:43` 查询 `GetStatus` 已回到 `IDLE`（前态 `VERIFY`，退出原因为超时），**BMC 与 CEC 待激活版本均为空** | `CEC1736` 等待 120 秒超时后自动清理会话退回 `IDLE`，无待激活镜像残留 |

*(注：同一 Redfish 任务消息中还附带一条与 `0.0` 相关的调试令牌服务查询提示，该条属于通用附加状态回显，组件 `24` 的具体失败结论由 `VerificationFailed` 与 CEC 专属事件码决定。)*

导出 `CEC1736` 的 357,072 字节原始二进制事件日志后，以进入 `DOWNLOAD` 阶段的芯片内部计时 `3,886,919 ms` 为零点（`0 ms`），可以还原芯片在 **18 毫秒**内给出拒绝结论的全过程：

| 相对 `DOWNLOAD` 时间 | 日志文件偏移 | 原始事件码 / 关键字段 | 对照 `erot_decoder.py` 还原的动作 |
| ---: | --- | --- | --- |
| `-2 ms` | `0x571F0` | `FFF2040A` | 标记本次更新目标为 AP（板载 BMC） |
| `0 ms` | `0x57200` | `FFF20401` | 进入 `DOWNLOAD` 阶段，开始拉取头部数据 |
| **`+18 ms`** | `0x57210` | **`FFF20415` / 状态 `05`** | **触发底层密码学拒绝：`AuthSigningKeyRevoked`（对应 PLDM 验证结果 `0x94`）** |
| `+22 ms` | `0x57240` | `FFF40403` / `38 03 15` | 上报外层通用检查失败（`0x38`），处于阶段 `03`（`DOWNLOAD`），关联 `0x15`（`RequestFirmwareData`） |
| `+128 ms` | `0x57250` | `FFF40403` / `38 04 17` | 同一失败状态流转至阶段 `04`（`VERIFY`），关联 `0x17`（`VerifyComplete`） |
| `+120,128 ms` | `0x57260` | `FFF4040C` | 在 `VERIFY` 态等待满 120 秒超时 |
| `+120,137 ms` | `0x572C0` | `FFF20419` | 因验证超时退出，恢复至 `IDLE` 空闲态 |

参照 [NVIDIA `nvdebug 1.8.0` 分发包][nvdebug]内 `erot_decoder.py` 的定义：`0x38` 为外层通用检查失败大类，且两条记录中的 SPI 返回码均为成功，证实片间 SPI 通信稳定可靠；具体细分原因由 `+18 ms` 记录的密码学状态 **`05`（对应 `0x94`，签名密钥吊销/未授权）** 给出，防回滚拒绝则另有独立状态码 `06`（对应 `0x93`）。由此可见，`38 03 15` 与 `38 04 17` 属于 `+18 ms` 密钥授权拒绝在 `DOWNLOAD` 与 `VERIFY` 两个阶段的外层状态汇总。

此外，在证据边界上需区分**芯片返回的拒绝类别**与**熔丝形成历史**：`AuthSigningKeyRevoked` 说明待刷镜像使用的密钥槽位在当前芯片权限位图中处于禁用状态；单凭该返回码尚不足以区分“出厂即禁用该槽位”与“后期曾执行过熔丝吊销”（日志中早先出现过的 `KEY_REVOKE` 状态名位于此次提交前 `55 分 39 秒`，早于本次操作）。

---

<a id="trust"></a>

## 五、信任根 SPDM 取证、36 份公开镜像普查与复位边界

### 5.1 SPDM 1.1 签名测量与 `0xFE` 密钥权限位图推演

通过 `CEC1736` 支持的 **MCTP Type `0x05`（[DMTF SPDM 1.1 测量协议 DSP0274][spdm]）**，可以直接提取由芯片硬件私钥签名的内部配置测量摘要。

卡 C 的 `CEC1736` 报告 SPDM 1.1 能力值 `0x32`（支持证书链读取与带签名测量，未单独声明 `CHALLENGE`，密码套件使用 `SHA-384` + `ECDSA P-384`）：
1. 无签名与带签名的两次全量读取均包含 **52 项测量记录**，记录区 `1,789` 字节逐字节一致；
2. 约 39 分钟后，对 18 个重点测量索引分别附带随机数（Nonce）读取单项签名，18 次结果与全量记录完全相符；连同全量签名在内共 **19 份测量签名及设备证书链均通过离线核验**，确认测量数据出自卡 C 当前 `CEC1736` 硬件。

卡 C 运行的 `0127_n02` 采用早期 **52 项测量布局**（[NVIDIA 现行公开 eRoT 测量表][erot]对应较新的 64 项布局，早期字段偏移可结合 [Cumulus Linux SPDM 1.1 示例][cumulus]辅助核对）。对关键测量项按还原后的原始字节（Raw Bytes）计算 SHA-384 比对，直接匹配出第 14–17 项的原始字节值：

| SPDM 测量索引 | 实机读数或 SHA-384 完整匹配的原始字节 | 对应含义与解释范围 |
| --- | --- | --- |
| **第 2、4 项** | 标识受保护组件为 BMC，第 4 项与设备证书扩展一致 | 确认被保护目标身份；记录中未直接列出 AP 验签公钥明文 |
| **第 13 项** | 48 字节 SHA-384 摘要 | 位置对应芯片 OTP 配置摘要（单向散列无法反推原始熔丝位） |
| **第 14、16 项** | **匹配 `16` 个全零字节（`00` × 16）的 SHA-384** | 对应防回滚相关计数测量（当前计数位全为 `0`） |
| **第 15 项** | **匹配单字节 `0xFE` 的 SHA-384** | **候选 CEC 固件密钥权限位图（Key Permission Bitmap）** |
| **第 17 项** | **匹配 8 字节 `FE FF FF FF FF FF FF FF` 的 SHA-384** | **候选 AP（板载 BMC）固件密钥权限位图** |
| **第 35–42、45 项** | 启动实例、当前运行版本、构建号与板级信息 | 与实机清单逐项吻合（记录活动启动实例与软件版本） |
| **第 46–49 项** | 两组密钥数据块（主备副本摘要两两一致） | 芯片内部封装的密钥数据块摘要 |
| **第 50–52 项** | 早期固定结构、令牌状态与设备标识 | 显示当前无激活调试令牌 |

参照 NVIDIA 开源仓库 `nsmd` 中的[位图低位优先编号代码][bits]与[密钥权限解析工具][perm]，权限掩码从首字节最低位（`bit 0`）起算，**比特值为 `0` 表示允许（Permitted），比特值为 `1` 表示禁止/已吊销（Revoked）**。`0xFE` 展开为二进制 **`1111_1110b`**：`bit 0 = 0`（允许索引 `0`），`bit 1 = 1`（禁止索引 `1`），其余高位同样置 `1`。将该位图与公开固件包头放在一起对照：

| 对照对象 | 首字节数值 | 对密钥索引 `0`（`bit 0`）的判定 | 对密钥索引 `1`（`bit 1`）的判定 |
| --- | --- | --- | --- |
| **由卡 C 第 15、17 项反推的硬件候选位图** | **`0xFE` (`11111110b`)** | **`bit 0 = 0` → 允许** | **`bit 1 = 1` → 拒绝（返回 `0x94`）** |
| **公开 BMC / CEC 升级包头内的策略首字节** | **`0x01` (`00000001b`)** | 包头未选用索引 `0` | **包头签名选用候选索引 `1`** |

这一对照直接解释了公开 `26.10-12` 升级包离线验签全部通过、上卡却在 18 毫秒内收到 `0x94` 的原因：公开量产管理包统一使用索引 `1` 签发，而卡 C（`900-9D3C6-00CV-DAA` 开发签名 `DK` 板型）的候选权限位图仅开放索引 `0`。该推演依赖“旧版 `0127_n02` 的第 15/17 项定义、比特位序及零位受信语义与新版 `nsmd` 一致”三项前提；同时现场非侵入式取证也明确了现有可见数据的上限：
- **运行态只读分区不含签名头**：从 BMC 导出的 `/run/image-rofs`（对齐长度 `38,797,312` 字节，SquashFS 有效区 `26,391,564` 字节）仅包含挂载的根文件系统，缺少位于闪存前端的 `1,024` 字节 AP 签名头，无法从中直接读取现役 `23.04-4` 的签名密钥索引，也无法充当整片 BMC Flash 的恢复镜像。
- **旧版固件缺少吊销查询命令**：新版工具中的 `query_revoke_ap_otp_status` 等扩展查询在 `0127_n02` 上无可用入口；在确认现役 `23.04-4` 的签名公钥前，同样使用索引 `1` 的公开 `CEC 0208` 也必须避免上卡刷写，以免破坏现有 `0127_n02 + 23.04-4` 的正常启动组合。

### 5.2 36 份公开镜像公钥普查与 DOCA 2.7 开发分支核查

为验证公开历史版本或早期 `devsigned` 归档中是否包含采用索引 `0` 签名的过渡固件，我们对收集到的全部公开管理固件包按内层 `.fwpkg` 去重，共完成 **36 份样本（31 份 BMC + 5 份 CEC）** 的包头与公钥核查：

| 普查样本类别 | 已核对版本范围与样本数 | 候选密钥索引 | 包头策略字段 | 公钥核对结果 |
| --- | --- | --- | --- | --- |
| **板载 BMC（AP）公开包** | **31 份**，覆盖 `23.04-3` 至 `26.10-12`（公开渠道未提供本机 `23.04-4` 独立包） | **全部为 `1`** | `01 FF FF FF FF FF FF FF` | **31 份共用同一把 P-384 公钥** |
| **`CEC1736`（`n02`）公开包** | **5 份**：`0127`、`0152`、`0182`、`0195`、`0208` | **全部为 `1`** | `01` | **5 份共用另一把 P-384 公钥** |

*(注：31 份公开 AP 头在 `0x20–0x3F` 区间存在两种形态——9 份全为 `0xFF`，22 份采用同一较窄掩码；参照[NVIDIA OpenSMA 公开 AP 头定义][apheader]，该段对应 SPI 指令白名单配置，两组样本的公钥与候选索引完全一致。)*

普查结果表明：**从 `23.04-3` 到 `26.10-12` 的所有公开管理包均由同一把索引 `1` 的公钥签发**，更换其他公开旧版本无法解除密钥槽位冲突。

围绕开源文档中出现过的内部/开发管理包线索，我们进一步核查了构建脚本与历史归档：
- [Mellanox `dpu-update` 示例][examples]中曾列出 `bf3-bmc-24.04-5_ipn.fwpkg` 与 `cec1736-ecfw-00.02.0182.0000-n02-rel-debug.fwpkg` 两个文件名。
- 官方 [`bfb-build` 脚本][builder]在构建目录中同时创建 `BF3BMC/pk`、`dk`、`qp` 三个子目录，[`create_bfb` 脚本][create]再按所选分支将其拷入成品 `BF3BMC/` 目录，而公开下载步骤仅拉取填充 `pk`（生产密钥）目录。

对 [DOCA 2.7 官方归档][archive27]及软件源目录索引的拆包核实结果如下：

| 核查对象 | 实测拆包与检索结果 |
| --- | --- |
| **DOCA 2.7 官方完整 BFB 与纯固件 BFB** | 两份整包与发布清单一致；包内各有 18 个 `BF3BMC` 条目，拆出核对**全部为量产版 `24.04-5_opn` 与 `0182-rel-prod`** |
| **`mlxbf-bootimages` 生产与 `devsigned` 启动 DEB** | 两套包内的 `default.bfb` 与 `console.bfb` 分别携带生产签名与开发签名的 **Arm 早期引导文件**，均未携带 BMC/CEC `.fwpkg` |
| **10 份嵌套恢复镜像（Golden Images）** | 近似板型仅包含 `00CV-DA0 / MT_0000001075` 与 `00CV-GA0 / MT_0000001083`，未见 `00CV-DAA / MT_0000001078` |
| **公开仓库索引与派生链接检查** | 检索 225 份目录索引（`9,967` 条链接），并对 28 个 DOCA 2.7 派生候选地址发起核对，其中 8 个 `Dev` 与 8 个 `QP` 地址均返回 HTTP `404` |

由此确认：公开仓库中的 `devsigned` 启动包仅服务于 Arm SoC 引导链；匹配 `00CV-DAA` 管理域授权的 `_ipn` / `rel-debug` 管理固件包未在公开渠道发布，需凭板卡身份联系原厂获取。

### 5.3 复位、激活与备份恢复的操作边界

图 7 对照了标准双包更新的完整激活路径（参考 [NVIDIA DPU 模式双包安装流程][dual]：依次更新 BMC 与 eRoT 后对服务器执行整机断电冷启）与卡 C 本次会话的实际终止位置：

```mermaid
flowchart TD
    A["文件提交，任务已创建"] --> B["代理选中目标组件"]
    B --> C["设备接收元数据并请求数据"]
    C --> D{"镜像验证结果"}
    D -->|"卡 C 的 AP 被拒绝"| X["0x94，超时回到 IDLE"]
    X --> Y["旧版运行，无待激活项"]
    D -->|"通过"| E["应用并检查组件结果"]
    E --> F["按平台流程处理其余组件"]
    F --> G["满足激活条件后启动"]
    G --> H["复核清单、槽位与服务"]
    classDef management fill:#E4F2FA,stroke:#347490,color:#12354D
    class A,B,C management
    classDef shared fill:#FFF2D2,stroke:#B77C17,color:#5F4104
    class D shared
    classDef rejected fill:#FFEAE5,stroke:#B85C4A,color:#732D20
    class X,Y rejected
    classDef plane fill:#E0F5EC,stroke:#328568,color:#174D3C
    class E,F,G,H plane
```

卡 C 在 `VERIFY` 阶段即因 `0x94` 中止并退回 `IDLE`，未经过 `APPLY` 写入，两个组件的待激活版本均为空，因此后续执行任何重启或断电均保持原有固件版本运行。不同层级的复位操作在板卡上各有明确的作用范围（平台级复位的完整前置条件另见 [BlueField 复位规程文档][bfreset]）：

| 复位 / 重启动作 | 直接作用对象 | 卡 C 现场实测边界 |
| --- | --- | --- |
| **1. 重启宿主机 `rshim.service`** | 宿主机用户态 RShim 后端重新探测 | 在板载 USB 后端暂离或屏蔽后可接管 `pcie-0000:81:00.2`，未改动任何板卡固件 |
| **2. Arm 软件复位（`SW_RESET`）或重装 BFB** | DPU Arm 计算域引导上下文与所选安装目标 | 独立供电的板载 BMC 与 `CEC1736` 保持持续运行 |
| **3. NIC 固件激活（`devlink fw_activate`）** | 目标 ConnectX 设备及其协同复位功能 | 作用于网络子系统控制链，与 `CEC1736` 管理固件会话相互独立 |
| **4. 仅重启板载 BMC（`mc reset cold`）** | `AST2600` 上的 OpenBMC 软件环境 | 仅重启 BMC Linux，未触发 `CEC1736` 换槽加载 |
| **5. 主板 SMBus 侧带联合复位** | 板卡上的 `CEC1736` 与 `AST2600` 管理子系统 | 无待激活固件时实测成功重启管理域，宿主机与 Arm 业务保持在线 |
| **6. 服务器整机断电冷启（Power Cycle）** | 服务器平台及板卡全部可断电电源域 | 原厂双包更新要求的最终激活条件；对已在 `VERIFY` 阶段被拒的任务无改变作用 |

对照 [CEC 与 BMC 固件操作说明][cecops]及 [26.10-LTSU1 已知问题][issue]，还需明确两项版本与平台约束：
1. **CEC 自复位命令取决于芯片当前运行版本**：文档注明 `CEC1736` 自复位功能要求**当前在运行版本 ≥ `0180`**，卡 C 现役版本为 `0127`，尚未满足该命令的版本门槛。
2. **已知问题 `4336172` 的适用范围**：该条目描述未重启宿主机直接推送 BMC/CEC PLDM 更新可能失败，且[同版支持平台表][npu]未列入 `00CV-DAA` 料号；本次实机失败由芯片内部明确记录为 `+18 ms` 的 AP 密钥授权拒绝（`0x94`）。

在备份与恢复能力方面，卡上四类介质各司其职：**管理域 SPI Flash 的 A/B 副本**保障受保护固件的启动容错；**eMMC 的 `boot0/boot1` 硬件启动区**承载 Arm 早期引导固件；**BFB 内置恢复镜像**面向已收录的公开型号；**`/run/image-rofs`** 仅保留 BMC 运行态只读根文件系统。卡 C 目前尚无带原厂签名头、可完整恢复原始 `DAA` 管理域的离线 `.fwpkg` 备份，维持现役管理固件不动是最稳妥的工程选择。

---

<a id="results"></a>

## 六、固件分析结论

### 6.1 ConnectX 网络固件 `0x8e34` 告警与健康心跳停滞机制

在当前固件基线下，卡 C 的 Arm 计算环境（Ubuntu 24.04.5 + `DOCA 3.6.1`）、两座 OVS 网桥的 eSwitch 硬件卸载以及外接 200G DAC 物理回环下的双口 200GbE RoCEv2 数据收发均正常运转。与此同时，宿主机与 Arm 侧的全部 **4 个 PF** 均在启动早期记录了 ConnectX 固件健康告警 `synd 0x1`、`ext_synd 0x8e34`。

为确认该告警对应的底层硬件状态，12 月 18 日 `00:17:26` 至 `00:21:44` 期间分三个时间窗口对 4 个 PF 的健康缓冲区进行了连续采样（每个 PF 读取 116 次，共 **464 次读取**）：
- 同一寄存器观察页内的**芯片独立硬件计时器随每次采样持续递增**，证实 PCIe 寄存器读取链路实时有效；
- **464 次读取到的固件健康心跳值（Health Counter）全程固定在 `0x01000139`**。

对照 [Linux 内核 `mlx5/core/health.c` 健康轮询源码][health]可以解释“心跳停滞而错误计数停止增长、转发依然可用”的现象：**驱动在检测到健康心跳连续漏计达到阈值时触发一次错误上报；若此后心跳持续停留在同一数值，驱动不会在后续轮询中重复累加同一错误计数**（因此 `devlink health` 中 `fw` 报告器维持 `error 2 / recover 0`），且在 `fw_fatal` 未置位致命标志的前提下，硬件收发队列继续工作。由于缺少 `MT_0000001078`（`32.46.1006`）原厂私有固件符号表，`0x8e34` 在微码内部对应的具体模块需交由原厂诊断，实机采样已明确该卡 CX 固件的健康心跳线程在启动约 `+8.5 s` 后处于停滞状态。

### 6.2 全卡各固件域状态定性与处置边界汇总

综合跨总线通信跟踪、多域启动对齐、PLDM/SPDM 协议取证与镜像普查，卡 C 各固件域的故障定性与维护边界归纳如下：

| 现场观测现象 | 证据链锁定的固件 / 协议环节 | 核实后的维护边界 |
| --- | --- | --- |
| 早期宿主机存在 `/dev/rshim0` 但处于 `DROP_MODE 1` | 旧版板载 BMC 抢先挂载内部 USB RShim 且无让权应答；经主板 SMBus 联合复位接管并 `mask` 板载服务后解决 | RShim 硬件完好，现已稳定由宿主机 `pcie-0000:81:00.2` 持有 |
| 重装 `DOCA 3.6.1` 后 Arm 已更新，BMC 仍为 `23.04-4` | Arm 安装日志（`Ubuntu.installation.log`）按配置与缺省凭据规则跳过了管理固件更新 | 重装阶段未发起过管理固件刷写请求 |
| 板载 BMC 显示 `degraded`、两项 DPU 服务崩溃、温度读数为空 | `DOCA 3.6.1` Arm 反向 IPMB 监听新通道 `/dev/ipmb-5`，`23.04-4` BMC 仍轮询旧控制器 `ipmb-0`，查询失败后服务触发 `SIGSEGV` | Arm 正向访问 BMC 正常；芯片温度（`59–64 °C`）与链路状态改由 Arm 侧或宿主机 `mlx5` 采集 |
| Redfish 单独提交 BMC `26.10-12` 失败并返回 `0x94` | `CEC1736` 进入 `DOWNLOAD` 后 `+18 ms` 记录 `FFF20415 / 05`（`AuthSigningKeyRevoked`）；SPDM 测量反推候选密钥权限位图首字节为 `0xFE`（开放索引 `0`、禁用公开量产包使用的索引 `1`） | 全网 36 份公开管理包均使用索引 `1` 公钥；更换公开旧版或断电冷启均无法绕过，须向原厂获取匹配 `00CV-DAA` 授权的管理固件 |
| 4 个 PF 启动早期报 `ext_synd 0x8e34`，心跳停在 `0x01000139` | ConnectX 固件在 Arm 启动 `+8.5 s`（起链前、BMC 提交前）发生健康心跳停滞，驱动达阈值上报一次后维持计数不变 | 属于 ConnectX `32.46.1006` 独立异常，与管理域 `0x94` 无因果关联；长期带载需持续监控并向供应商核对诊断码 |

**最终固件基线定格**：卡 C 的 Arm 计算与双口 200GbE 硬件卸载通路正常可用；板载管理固件维持当前经过启动验签的 **`BF-23.04-4 + 00.02.0127.0000_n02`**，Arm 引导链维持 **`ATF 4.12.0-27 / UEFI 4.12.0-19`**，ConnectX 固件维持 **`32.46.1006`（`MT_0000001078`）**。正式 PLDM 更新会话已干净退回 `IDLE` 且待激活版本为空，在取得原厂针对 `900-9D3C6-00CV-DAA` 签发的匹配固件包前，保持现役固件基线稳定运行。

---

<a id="evidence"></a>

## 附录：离线取证记录索引

正文已列出支撑各项判断的实测读数与协议字节；如需在离线调查归档包中查阅原始转储记录，可按以下索引定位：

| 待复核模块 | 离线调查记录文件与位置 |
| --- | --- |
| 运行版本清单、BFB 安装跳过记录、新旧设备树比对 | `Card-C-BMC-IPMB-CX-diagnosis.md` 第 1–3 节；Arm `/root/Ubuntu.installation.log` 第 1992–1993 行 |
| BMC 只读根文件系统回读与 CEC 启动状态 / 槽位记录 | `Card-C-BF-23.04-4-readback.json`（`running_image`）；`Card-C-0127_n02-boot-and-flash.json`（`boot_status`、`startup`） |
| 单组件表与 `UpdateComponent` 四次毫秒级预检跟踪 | `Card-C-0127-live-precheck.json`、`Card-C-0208-live-precheck.json`、`Card-C-0127-UpdateComponent-live.json` |
| Redfish 正式提交、`0x94` 返回码与 CEC `18 ms` 拒绝日志 | `Card-C-BMC-0x94-evidence.json`（`redfish_task`、`pldmd`、`device_observations`）；`Card-C-Glacier-PLDM.csv` 偏移 `0x571F0–0x572C0` |
| SPDM 52 项签名测量、原像匹配与 31 份 AP 公钥普查 | `Card-C-SPDM-52.csv` 第 13–17 项；`Card-C-AP-signers-31.csv`；`Card-C-0x94-investigation.md` 第 2–4 节 |
| DOCA 2.7 历史 BFB 拆包与软件源链接穷举审计 | `Card-C-DOCA27-BFB-audit.md` 及归档包内 `BF3BMC_common.csv`、`full_inspect.json`、`firmware_inspect.json` |
| 三时钟启动对齐、功能核验与 464 次健康心跳采样 | `Card-C-8e34-boot-comparison.md` 第 1–3 节；`Card-C-8e34-heartbeat.csv`；`Card-C-functional-evidence.json` |

[doca]: https://networking-docs.nvidia.com/doca/archive/3-6-1/general-support
[sku]: https://networking-docs.nvidia.com/bluefield3fwrn/32411000/firmware-compatible-products
[manage]: https://networking-docs.nvidia.com/bluefieldbmc/26.10/bluefield-management
[serial]: https://networking-docs.nvidia.com/bluefieldbmc/25.10-ltsu3/serial-redirect-mode
[vlan]: https://networking-docs.nvidia.com/bsp/4.17.1/bluefield-oob-ethernet-interface
[rshim]: https://networking-docs.nvidia.com/bsp/4.17.1/soc-management-interface-rshim
[usb]: https://networking-docs.nvidia.com/bluefieldbmc/25.10-ltsu3/rshim-over-usb
[coord]: https://networking-docs.nvidia.com/bsp/4.17.1/bluefield-boot-flow-configuration
[boot]: https://networking-docs.nvidia.com/bsp/4.17.1/appendix-bluefield-boot-flow-and-bfb-format
[hostdeploy]: https://networking-docs.nvidia.com/bsp/4.17.1/deploying-bluefield-software-from-host
[uefi]: https://networking-docs.nvidia.com/bsp/470/uefi-secure-boot
[ecpf]: https://networking-docs.nvidia.com/bsp/480/modes-of-operation
[ipmi]: https://networking-docs.nvidia.com/bsp/4.17.1/intelligent-platform-management-interface
[ipmbmove]: https://networking-docs.nvidia.com/bluefieldbmc/2410ltsu1/changes-and-new-features
[sensor]: https://networking-docs.nvidia.com/bluefieldbmc/2504/bmc-sensor-data
[methods]: https://networking-docs.nvidia.com/bsp/4.17.1/types-and-methods-of-updating-bluefield-software-image
[mft]: https://docs.nvidia.com/networking/display/nvidia-firmware-tools-mft-documentation-v4-34-1-18-lts-2025-lts-u2.pdf#page=180
[fwact]: https://docs.kernel.org/networking/devlink/devlink-reload.html
[bfbmin]: https://networking-docs.nvidia.com/bsp/4130/software-installation-and-upgrade
[base]: https://www.dmtf.org/sites/default/files/standards/documents/DSP0240_1.0.0.pdf#page=26
[pldm]: https://www.dmtf.org/sites/default/files/standards/documents/DSP0267_1.0.0.pdf#page=16
[partial]: https://www.dmtf.org/sites/default/files/standards/documents/DSP0267_1.0.0.pdf#page=39
[compcode]: https://www.dmtf.org/sites/default/files/standards/documents/DSP0267_1.0.0.pdf#page=49
[nvdebug]: https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/nvdebug_1.8.0-1_amd64.deb
[spdm]: https://www.dmtf.org/sites/default/files/standards/documents/DSP0274_1.1.4.pdf#page=87
[erot]: https://networking-docs.nvidia.com/dpunicattestation/erot-measurements
[cumulus]: https://docs.nvidia.com/networking-ethernet-software/cumulus-linux-519/System-Configuration/Security-Configuration-Visibility/
[bits]: https://github.com/NVIDIA/nsmd/blob/5e54998f5c72af6c64e37da5cd9a329ce8b74a53/common/utils.cpp#L594-L616
[perm]: https://github.com/NVIDIA/nsmd/blob/5e54998f5c72af6c64e37da5cd9a329ce8b74a53/nsmtool/nsm_firmware_cmd.cpp#L388-L409
[apheader]: https://github.com/NVIDIA/OpenSMA/blob/vr_sma/src/nv/fw_parser/fw_parser_ap.h#L86-L116
[examples]: https://github.com/Mellanox/dpu-update/blob/54b26b73845b8c3931a3fcbe92bfd18f49c9b47f/README.md#L34-L56
[builder]: https://github.com/Mellanox/bfb-build/blob/585156df4935fe9c8b54af55986126ca57f76fb9/ubuntu/22.04/bfb-build#L98-L104
[create]: https://github.com/Mellanox/bfb-build/blob/585156df4935fe9c8b54af55986126ca57f76fb9/ubuntu/22.04/create_bfb#L324-L335
[archive27]: https://developer.nvidia.com/doca-2-7-0-download-archive
[dual]: https://networking-docs.nvidia.com/bluefieldbmc/25.10-ltsu3/installation-for-dpu-mode
[cecops]: https://networking-docs.nvidia.com/bluefieldbmc/26.10/cec-and-bmc-firmware-operations
[issue]: https://networking-docs.nvidia.com/bluefieldbmc/26.10-ltsu1/known-issues
[npu]: https://networking-docs.nvidia.com/bluefieldbmc/26.10-ltsu1/supported-platforms-and-interoperability
[bfreset]: https://networking-docs.nvidia.com/bsp/4.17.1/appendix-nvidia-bluefield-reset-and-reboot-procedures
[health]: https://github.com/torvalds/linux/blob/v7.0/drivers/net/ethernet/mellanox/mlx5/core/health.c#L758-L780
