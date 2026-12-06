<p align="center">
  <img src="assets/icon.png" width="108" alt="MT MemoryToolkit Icon" />
</p>

<h1 align="center">MT MemoryToolkit · MT 内存工具</h1>

<p align="center">
  <strong>iOS ARM64 动态内存分析、硬件断点调试与自动化工作台</strong>
</p>

<p align="center">
  从内存搜索、稳定定位、硬件断点与 ARM64 现场分析，<br>
  到补丁验证、独立插件固化，以及 AI / MCP / Cheat Engine / H5 扩展协作——<br>
  把一次性的分析过程沉淀为可重复执行的完整工程工作流。
</p>

<p align="center">
  <a href="https://github.com/susu123oss/MemoryToolkit-Release/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/susu123oss/MemoryToolkit-Release?style=flat-square&label=Latest%20Release&color=0A84FF"></a>
  <img alt="iOS 14+" src="https://img.shields.io/badge/iOS-14.0%2B-111827?style=flat-square&logo=apple">
  <img alt="Architecture" src="https://img.shields.io/badge/Arch-arm64%20%7C%20arm64e-5E5CE6?style=flat-square">
  <img alt="Environment" src="https://img.shields.io/badge/Install-TrollStore%20%7C%20Rootless%20%7C%20RootHide%20%7C%20Rootful-2563EB?style=flat-square">
  <img alt="UI Language" src="https://img.shields.io/badge/UI-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-34C759?style=flat-square">
  <img alt="与 Google Gemini 联合开发" src="https://img.shields.io/badge/Co--Built%20with-Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white">
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#下载与安装">下载安装</a> ·
  <a href="#memorytoolkit-是什么">产品定位</a> ·
  <a href="#核心能力详解">核心能力</a> ·
  <a href="#典型分析工作流">典型工作流</a> ·
  <a href="#ai--mcp--cheat-engine--h5">扩展协作</a> ·
  <a href="#手机端系统级悬浮交互">手机端交互</a> ·
  <a href="#兼容性与运行边界">兼容性</a> ·
  <a href="#循序渐进使用建议">使用建议</a> ·
  <a href="#mt-家族工具生态">家族生态</a>
</p>

<p align="center">
  <img src="assets/demo-zh.gif" width="864" alt="MT MemoryToolkit 10 秒全链路演示动图" />
</p>

> [!NOTE]
> **MT MemoryToolkit** 是通用技术调试与动态分析工具，仅用于安全研究、逆向工程学习与已获授权的技术测试，不针对任何特定应用。

---

## 下载与安装

请从本仓库 [**GitHub Releases**](https://github.com/susu123oss/MemoryToolkit-Release/releases) 下载与你当前设备环境匹配的安装包（往期版本归档与详细更新日志亦在 Releases 页面查看）：

<p align="center">
  <a href="https://github.com/susu123oss/MemoryToolkit-Release/releases/latest"><strong>⬇ 前往下载最新版本</strong></a>
</p>

| 环境类型 | 对应安装包 / 环境标识 | 支持系统范围 | 代表工具（按真实生态归类） | 环境特点与选包说明 |
| :--- | :--- | :--- | :--- | :--- |
| **巨魔免越狱**<br>（TrollStore） | `MT-MemoryToolkit-*.tipa`<br>`arm64` 独立应用 | `iOS 14.0 – 16.6.1`<br>`16.7 RC` / `17.0` | • **TrollStore** / **TrollStore 2**<br>• *含仅装 **Bootstrap / Serotonin / NathanLR** 半越狱的设备* | 利用 CoreTrust 永久签名直装，无需完整越狱；未越狱或使用各类半越狱工具的设备均优先推荐安装此包。 |
| **无根越狱**<br>（Rootless） | `MT-MemoryToolkit-*-rootless.deb`<br>`iphoneos-arm64`（`/var/jb`） | `iOS 15.0` 及以上 | • **Dopamine**（原版无根）<br>• **palera1n（Rootless）** / **meowbrek2**<br>• **XinaA15 v2** / **Fugu15 Max** | iOS 15+ 主流标准越狱；不改动系统密封根分区（SSV），越狱文件独立存放在 `/var/jb` 下，兼顾完整权限与系统稳定。 |
| **隐根越狱**<br>（RootHide） | `MT-MemoryToolkit-*-roothide.deb`<br>`iphoneos-arm64e`（`.jbroot`） | `iOS 15.0` 及以上<br>（`arm64e` 设备） | • **Dopamine (RootHide)**<br>• **Relaxin** / **Relaxin Lite** | 基于随机化 `.jbroot` 路径隔离越狱文件，原生隐藏越狱环境以规避应用检测，需安装 `iphoneos-arm64e` 专用包。 |
| **有根越狱**<br>（Rootful） | `MT-MemoryToolkit-*-rootful.deb`<br>传统有根路径（`/Applications`） | `iOS 14.0 – 14.8.1` 为主<br>（含 `palera1n` FakeFS 模式） | • **Taurine** / **unc0ver**<br>• **checkra1n** / **Odysseyra1n**<br>• **palera1n（Rootful / FakeFS）** | 传统有根越狱（经典包标识常为 `iphoneos-arm`），直接读写根目录或挂载 FakeFS，通过 Sileo / Cydia / Zebra 安装。 |

> [!IMPORTANT]
> - **快速选包对照**：没越狱装了巨魔（或使用 `Bootstrap` / `Serotonin` / `NathanLR` 半越狱）选 **`.tipa`**；原版无根 `Dopamine` / `palera1n` / `XinaA15 v2` 选 **`-rootless.deb`**；隐根越狱 `Dopamine (RootHide)` / `Relaxin`（包管理器显示 `iphoneos-arm64e`）选 **`-roothide.deb`**；`iOS 14` 有根越狱 `Taurine` / `unc0ver` / `checkra1n` 选 **`-rootful.deb`**。请勿跨环境混装。
> - **关于架构（系统环境）标识**：包管理器中的 `iphoneos-arm`（传统有根）、`iphoneos-arm64`（标准无根）、`iphoneos-arm64e`（隐根 RootHide）代表**越狱环境的打包规范**，用于防止不同越狱体系混装，并不代表手机物理 CPU 芯片本身的差异。

---

## MemoryToolkit 是什么

很多内存工具的主要流程停留在「搜索数值 → 修改数值」。**MemoryToolkit** 更关注完整的动态分析闭环：

| 阶段 | 核心目标 | MT 提供的技术手段 |
| :--- | :--- | :--- |
| **1. 发现数据** | 定位候选地址 | 精确、改善、范围、模糊、差值模糊、联合、临近、多编码字符串与 XOR 搜索 |
| **2. 稳定定位与符号映射** | 抵抗地址漂移并还原结构 | `PointerMap`、多级指针链、自动特征码、规则锚点、六引擎通用符号树、`Il2Cpp` 解析器与 `Unreal` 自动 SDK |
| **3. 解释变化** | 查清谁在读写与原因 | `DBGWVR` 数据硬件断点、`DBGBVR` 代码断点、寄存器现场、调用栈与 ARM64 反汇编 |
| **4. 修改验证** | 安全验证分析假设 | 数值写入、高频冻结、实时改寄存器、`NOP` 与 ARM64 Patch（保留原字节一键还原） |
| **5. 固化成果** | 沉淀为可复用方案 | 将指针、特征码、规则锚点、补丁与 `Flow` 流程脚本直接合成为可测试、可恢复的独立插件 |
| **6. 扩展协作** | 接入多元分析入口 | 通过内置 AI Agent、MCP Server、Cheat Engine Server 与 H5 Bridge 共享底层实时能力 |

如果只看单个功能，MT 像一款内存工具；如果看完整链路，它更接近一套运行在 iPhone 上的 **ARM64 动态内存分析与自动化工作台**。

<p align="center">
  <img src="assets/screenshots/zh-01-home.png" width="255" alt="MT 首页服务看板与环境画像" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/zh-02-search.png" width="255" alt="跨进程内存搜索与结果列表" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/zh-06-disasm.png" width="255" alt="硬件断点与 ARM64 反汇编视图" />
</p>
<p align="center">
  <sub><strong>左：</strong>主界面服务看板与环境识别 &nbsp;·&nbsp; <strong>中：</strong>实时内存搜索列表 &nbsp;·&nbsp; <strong>右：</strong>硬件断点命中与 ARM64 反汇编</sub>
</p>

---

## 核心能力详解

### 1. 内存搜索与结果管理

| 维度 | 支持范围 |
| :--- | :--- |
| **数据类型** | `I8 / I16 / I32 / I64` · `U8 / U16 / U32 / U64` · `F32 / F64` · `UTF-8 / UTF-16LE / UTF-16BE` 字符串 · `Hex` 原始字节 |
| **搜索方式** | 精确搜索 · 改善搜索 · 范围搜索 · 模糊搜索（变大、变小、变化、未变化、等于）· Delta 差值模糊 · 同组与混合类型联合搜索 · 临近搜索 · 字符串搜索 · XOR 搜索 · 多步搜索撤销 |
| **结果操作** | 批量修改 · 递增写入 · 冻结 / 解冻 · 地址偏移计算 · 收藏 · 按类型过滤 · 批量删除 |
| **海量结果处理** | 千万级大结果集与模糊搜索逐地址基准自动转存磁盘 `mmap` 映射，显著降低高负载筛选内存峰值 |

### 2. 内存查看器与字符串编辑器

围绕目标地址继续确认上下文结构，打通数据与代码视图：

- **灵活跳转**：支持绝对地址跳转与 `模块 + 偏移` 跳转，完整记录指针跳转历史并支持一键回退。
- **多维浏览**：支持数值 / Hex 对照查看、原地刷新，以及 `Str` 字符串流式翻页浏览。
- **独立字符串编辑器**：支持 `UTF-8 / UTF-16LE / UTF-16BE` 多编码上下文识别、分段浏览与安全回写。
- **跨视图联动**：支持从内存查看器、指针链、断点命中或调用栈帧直接跳入 ARM64 反汇编视图。

<p align="center">
  <img src="assets/screenshots/zh-03-viewer.png" width="260" alt="内存查看器上下文步进浏览" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/screenshots/zh-04-ime.png" width="260" alt="独立字符串编辑器与内置输入法" />
</p>
<p align="center">
  <sub><strong>左：</strong>内存查看器上下文步进与锚点高亮 &nbsp;·&nbsp; <strong>右：</strong>多编码字符串编辑器与内置调试键盘</sub>
</p>

### 3. PointerMap 与多级指针

把每次重启都会变化的动态堆地址转换为稳定的静态模块多级引用链：

- **双路径扫描**：同时提供高速流式 **PointerMap** 快照反向搜索与经典 Legacy 指针搜索。
- **ARM64 深度适配**：支持多级指针链、正负偏移、循环检测、地址有效性校验、PAC 指针剥离与分桶磁盘大结果集存储。
- **跨重启验证与自愈**：支持指针文件保存、批量验证、多文件交叉验证与一键导出插件。原指针链发生轻微偏移时，MT 还支持尝试附近纠偏、块扫描与搜索引擎救援，避免有效链路被直接丢弃。

<p align="center">
  <img src="assets/screenshots/zh-05-pointer.png" width="265" alt="PointerMap 多级指针链实时解析" />
</p>
<p align="center">
  <sub>基于模块基址偏移的多级指针链实时解算（<code>UnityFramework</code> / <code>GameAssembly.dylib</code>）</sub>
</p>

### 4. 自动特征码与规则锚点

除多级指针外，MT 还提供两种面向内存特征的稳定定位方案：

| 方案 | 核心能力与适用场景 |
| :--- | :--- |
| **自动特征码（Signature）** | 向上 / 向下 / 双向字节采样 · 两次地址快照比较 · 无损位宽原始字节特征提取 · 特征质量评分 · 快照持久化 · 实时测试匹配 · 导出插件 |
| **规则锚点（Rule Anchor）** | 指定锚点搜索值与数据类型 · 限定最小 / 最大地址范围 · 组合多个相对偏移校验条件 · 命中后对多个相对偏移执行写入 |

### 5. 数据硬件断点（`DBGWVR`）

已经明确「哪个数据在变化」后，可进一步追踪「哪条指令在读写它」：

- **监控模式与位宽**：支持 `Read`、`Write`、`Read / Write` 以及 `1 / 2 / 4 / 8` 字节宽度监控（受 ARM64 调试寄存器硬件数量限制，最多同时管理 4 个数据硬件断点）。
- **命中现场记录**：实时记录命中次数、旧值 / 新值变化、实际读写类型判定、来源 `PC` 过滤、命中处汇编指令、调用栈以及完整寄存器快照。

### 6. BVR 代码断点与实时寄存器

从数据断点追到具体 ARM64 指令后，可继续使用 `DBGBVR` 硬件代码断点（最多 6 个硬件槽位）观察或干预执行现场：

- **执行控制**：支持启用 / 停用并保留断点条目，统计命中次数与模块偏移，按返回地址 `LR` 过滤；支持非暂停跟踪，也支持暂停命中线程、实时修改寄存器后再 `Resume` 恢复执行。
- **可查看与对比的现场状态**：
  - 通用寄存器 `X0–X28`（支持 **当前命中 vs 上一次命中** 寄存器对比）
  - 栈帧与控制寄存器 `FP / X29`、`LR / X30`、`SP`、`PC`、`PSTATE / NZCV` 条件标志位
  - 栈顶数据预览、`模块名 + 模块偏移`、IDA 风格基址换算地址以及完整调用栈

### 7. ARM64 反汇编、汇编与补丁

- **反汇编分析**：支持单条反汇编、连续反汇编与函数级反汇编，结合 `LC_FUNCTION_STARTS` 自动识别函数边界，解析条件 / 无条件分支目标，并提供中英双语指令语义说明。
- **指令汇编与跳板**：支持 `ARM64 ⇄ 机器码` 双向转换、PC 相对寻址处理以及远距离条件分支自动跳板展开。
- **可逆补丁管理**：支持一键 `NOP`、自定义 `Patch` 与 `Restore` 还原，完整保留原始字节与修改字节以便停用恢复和冲突检查。

### 8. 独立插件合成与 Flow 自动化流程

MT 的插件制作器可以直接在手机端将多种定位与修改能力合成为带磨砂悬浮球与统一多标签面板的独立 `.dylib` 插件：

| 插件项目类型 | 作用说明 |
| :--- | :--- |
| **Pointer（指针链）** | 基于模块相对多级指针链自动解链改值与高频冻结 |
| **Patch（指令补丁）** | 执行 ARM64 汇编或原始机器码补丁，关闭开关即还原原始代码 |
| **Signature（特征码）** | 运行时自动扫描内存特征定位目标并执行偏移修改 |
| **Rule Anchor（规则锚点）** | 按多偏移结构规则定位目标并批量写入 |
| **Flow（自动化流程）** | 将「先搜什么 → 再筛什么 → 条件分支判断 → 循环或偏移写哪里」整理成结构化流程，停止时自动逆序回滚原始字节 |

插件制作器内置实时 **测试** 与 **恢复** 能力，便于导出独立插件前在当前进程直接验证效果。

<p align="center">
  <img src="assets/screenshots/zh-07-plugin.png" width="265" alt="手机端独立插件制作与流程脚本" />
</p>
<p align="center">
  <sub>集指针链、指令补丁、自动/手动特征码与流程脚本于一体的手机端独立插件制作器</sub>
</p>

---

## 典型分析工作流

```mermaid
flowchart LR
    A["附加目标进程"] --> B["内存搜索"]
    B --> C1["PointerMap / 指针链"]
    B --> C2["特征码 / 规则锚点"]
    B --> D["内存与字符串查看器"]
    C1 --> E["跨重启验证"]
    C2 --> E
    D --> F["数据断点 / 代码断点"]
    E --> F
    F --> G["寄存器 / 调用栈 / ARM64 反汇编"]
    G --> H["写入 / 冻结 / NOP / Patch / 改寄存器"]
    H --> I["独立插件 / Flow 自动化"]
    I --> J["AI Agent / MCP / CE / H5"]
```

一次完整的真机逆向分析通常沿以下路径推进：

```text
数值 / 行为变化
  ↓  内存搜索锁定候选地址
  ↓  稳定定位（Pointer 指针链 / Signature 特征码 / Rule Anchor 规则锚点）
  ↓  数据硬件断点（DBGWVR）捕获真实读写指令
  ↓  代码硬件断点（DBGBVR）+ 寄存器对比 + 调用栈回溯
  ↓  ARM64 反汇编理清控制流与计算逻辑
  ↓  写入 / 冻结 / 改寄存器 / NOP / Patch 验证结论
  ↓  固化保存为独立插件或 Flow 自动化流程
```

这也是 MT 与单纯「内存搜索器」最大的区别：**发现地址只是分析的起点，不是终点。**

---

## AI / MCP / Cheat Engine / H5

### AI Agent
内置 AI 通过统一 Tool 层直接读取真实分析现场——涵盖进程与模块状态、内存读写、搜索结果、地址符号解析、非暂停断点命中、寄存器、调用栈与 ARM64 反汇编，辅助推导并验证补丁方案。支持 OpenAI / Anthropic 兼容协议，可自定义 Base URL、模型与思考深度（Thinking Level）。

### MCP Server（`53` 个实时调试工具）
内置 **MCP Server**，支持 **Streamable HTTP / Session**（含连接断开后的会话自动恢复）并保留 **SSE** 兼容路径，对外开放 **53** 个结构化运行时工具，适用于 USB 端口转发、可信局域网或同机 [**MT 智能体**](https://github.com/susu123oss/MT-Agent) 直接调用手机上的实时调试、符号解析与插件合成能力。

### Cheat Engine Server
内置 CE 协议服务端，支持 PC 端 **Cheat Engine** 通过 Wi-Fi 或 USB / `iproxy` 连接手机远程扫描、查看模块与浏览内存（建议使用 CE 7.5+，推荐 CE 7.6）。

### H5 Bridge
内置悬浮 H5 运行容器，兼容常用 **H5GG 风格**脚本接口，包含进程选择、搜索 / 改善 / 临近搜索、结果读写与 `EditAll`、模块列表、原始字节写入、悬浮窗尺寸控制及横竖屏回调（定位为常用兼容子集，不承诺完整复刻全部 H5GG API）。

> [!WARNING]
> **MCP Server** 与 **Cheat Engine Server** 属于高权限调试接口，仅建议在可信局域网或 USB 端口转发环境中启用，切勿直接暴露至不可信公网。AI 分析结论与自动化流程请务必结合真实寄存器、内存和汇编现场人工复核。

---

## 手机端系统级悬浮交互

针对单台 iPhone 独立分析场景专门设计，全程无需在 MT 与目标应用之间频繁来回切换：

- **全方向几何跟随**：支持竖屏（`Portrait`）与左右双侧横屏（`LandscapeLeft / LandscapeRight`），自动跟随前台目标 App 方向，独立记忆横竖屏悬浮位置并修正边缘触摸坐标。
- **锁屏安全重建**：锁屏自动销毁窗口上下文，解锁方向稳定后再无闪烁重建恢复。
- **多主题与实时双语**：内置 6 套强调色系，支持浅色 / 深色 / 跟随系统外观与 `SF Mono` 等宽对齐排版，支持中文 / English 实时无缝切换。
- **内置调试输入法**：自带拼音与双页符号键盘（含 `0x` / `_` / `=` / `:` 快捷输入栏、左右光标键、英文双击大写锁定）及 H5 输入桥接。

---

## 兼容性与运行边界

| 项目 | 当前支持范围与说明 |
| :--- | :--- |
| **系统版本** | iOS 14.0+ |
| **处理器架构** | iPhoneOS `arm64`；RootHide 环境使用对应 `arm64e` 打包方案 |
| **安装方式** | TrollStore（`.tipa`）/ 越狱包管理器（`Sileo`、`Zebra` 等 `.deb`） |
| **系统悬浮窗** | 支持竖屏与左右横屏，自动跟随前台 App 方向 |
| **数据硬件断点** | 最多同时管理 4 个 `DBGWVR` 槽位，受 ARM64 调试寄存器资源与内核权限限制 |
| **代码硬件断点** | 最多同时管理 6 个 `DBGBVR` 槽位，能力取决于设备与目标进程调试权限 |
| **环境与能力探测** | 区分启动器品牌、运行时家族、Root 模式与实际断点能力（覆盖 Dopamine、NathanLR、Relaxin、RootHide、Bootstrap 与 TrollStore 等环境） |
| **Cheat Engine** | 建议 CE 7.5+，推荐 CE 7.6 |
| **AI 接口** | 需自行配置可访问的 Provider / Base URL / API Key / 模型 |
| **MCP 接口** | Streamable HTTP / Session + SSE 高权限调试入口，仅限可信网络或 USB 转发 |
| **H5 兼容层** | 提供常用 H5GG 风格接口兼容映射，不承诺完整 API |

> [!TIP]
> 不同设备、系统与权限环境下硬件断点表现可能存在差异。MT 不会简单将「越狱品牌」等同于「断点能力」，而是先建立环境画像，再在真正向目标进程启用 `WVR / BVR` 时动态确认 Mach exception 监控是否真实就绪；若异常通道不可用会自动撤销硬件寄存器状态并安全降级，避免留下无人接管的断点导致目标闪退。

---

## 循序渐进使用建议

第一次接触 **MT MemoryToolkit** 时，推荐按下面 6 个台阶逐步上手，最容易理解整套工具的设计脉络：

1. 先掌握 **内存搜索 + 内存查看器**，熟悉数值定位与上下文观察。
2. 遇到重启后地址漂移时，进一步学习 **PointerMap / 指针链 / 自动特征码**。
3. 想查清某个数值为什么改变时，启用 **数据硬件断点（`DBGWVR`）** 捕获读写指令。
4. 定位到具体指令后，进入 **代码断点（`DBGBVR`）+ 寄存器 + 调用栈 + ARM64 反汇编** 理清逻辑。
5. 验证好修改方案后，用 **Patch / 独立插件 / Flow 自动化** 把成果固化下来。
6. 最后按需接入 **AI Agent / MCP / Cheat Engine / H5** 提升复杂目标的分析效率。

---

## MT 家族工具生态

**MT MemoryToolkit（MT 内存工具）** 是 **MT 家族**的核心动态分析工作台。四款工具采用统一的工程交互标准，按系统环境与任务分工彼此互补：

| 产品 | 核心定位 | 适用安装环境 | 官方下载仓库 |
| :--- | :--- | :--- | :--- |
| **MT 内存工具**（当前仓库） | iOS ARM64 动态内存分析、硬件断点调试与自动化工作台 | **`TrollStore` · `Rootless` · `RootHide` · `Rootful`**（`iOS 14.0+`） | [**前往下载**](https://github.com/susu123oss/MemoryToolkit-Release/releases/latest) |
| [**MT 内存工具 Dark**](https://github.com/susu123oss/MemoryToolkitDark-Release) | 高系统免越狱 `arm64e` 动态内存分析与硬件断点工作台 | 全能签 / 个人证书 `.tipa / .ipa` · 免越狱 · 免巨魔（`iOS 17.0–18.7.1` · `26.0–26.0.1`） | [前往下载](https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest) |
| [**MT 智能体**](https://github.com/susu123oss/MT-Agent) | 原生 iOS / iPadOS AI 工程工作站（Codex、Runtime 工具链、Git、静态逆向与 MT MCP 联动） | `TrollStore` · `Rootless` · `RootHide` · `Rootful`（`iOS 15.0+`） | [前往下载](https://github.com/susu123oss/MT-Agent/releases/latest) |
| [**MT 连点器**](https://github.com/susu123oss/MT-Auto-clicker) | 独立悬浮视觉识别（`PP-OCRv6` / 找图 / 找色 / 节点）与触控自动化运行时 | `TrollStore` · `Rootless` · `RootHide` · `Rootful`（`iOS 14.0+`） | [前往下载](https://github.com/susu123oss/MT-Auto-clicker/releases/latest) |

---

## 使用边界

- 仅在您本人拥有、开发或已获得明确测试许可的目标程序与设备上使用。
- 不得用于非法侵入、数据窃取、破坏服务公平性或其他违反法律法规的行为。
- 内存写入、进程冻结、硬件断点、寄存器修改与 ARM64 补丁均可能造成目标进程崩溃或数据损坏，操作前请保留回滚方案。
- AI 输出、MCP 自动化与插件流程结果均应结合真实寄存器、内存与汇编现场进行人工复核。

---

## 写在最后

这款工具里的每一处细节，从免切屏的全局悬浮交互、跨重启不丢链的稳定定位，到每一次硬件断点捕获和每一颗顺手的按键，都是在真实设备上一次次推翻重来、不将就地死磕体验磨出来的。

把方向、审美与真实痛点抓准，再与 **Google Gemini** 大模型并肩把算力和底层工程执行力真正用在刀刃上，加上每一位使用者挑剔而真诚的反馈，才让 **MT MemoryToolkit** 一步步长成今天的样子。好工具的意义在于趁手、踏实，感谢你的信任与陪伴，愿它在每一次抽丝剥茧的探索里都能助你把问题看透。

---

<p align="center">
  <strong>MT MemoryToolkit</strong><br>
  从发现地址，到稳定定位；从解释现场，到固化为可重复执行的方案。<br>
  <sub>与 <strong>Google Gemini</strong> 大模型共同架构与开发 · Co-engineered with Google Gemini</sub>
</p>
