<p align="center">
  <img src="assets/banner-zh.svg" alt="MatchaBCI OS：由智能体代替实验室操作员，让脑机接口走进家庭" width="100%">
</p>

<p align="center">
  <a href="README.md"><img alt="Switch to English" src="https://img.shields.io/badge/EN-English-D8E2D3?style=for-the-badge&labelColor=9AAE97"></a>
  <a href="README.zh-CN.md"><img alt="中文（当前）" src="https://img.shields.io/badge/CN-%E4%B8%AD%E6%96%87-2F5245?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="status" src="https://img.shields.io/badge/状态-预览版-6E8B74">
  <img alt="code" src="https://img.shields.io/badge/源代码-即将发布-2F5245">
  <img alt="platforms" src="https://img.shields.io/badge/平台-macOS%20·%20iOS%20·%20watchOS%20·%20Android-A9C4A0">
  <img alt="paradigm" src="https://img.shields.io/badge/首个范式-运动想象-CFE0C3">
</p>

> 📌 **这是一个预览版仓库。** 源代码还没有放上来，很快会在这里公开。
> 这一页介绍 MatchaBCI 想做什么、现在已经能跑什么、还有哪些没做完。
> 点 Watch 或 Star，代码发布时会通知你。

---

## 为什么做 MatchaBCI

今天，一次非侵入式脑机接口（BCI）实验离不开实验室，也离不开一位受过训练的操作者：
给你戴好头戴设备、逐个检查电极、跑校准、训练解码器、判断模型够不够好、出问题时安全地停下来。

**MatchaBCI 想把 BCI 带出实验室，带进普通人的家和日常生活。** 没有任何经验的人，也应该能毫无障碍地用起来。
操作者的工作交给 AI 智能体，被试是整个流程里唯一需要在场的人。

```mermaid
flowchart LR
    subgraph LAB["今天 · 在实验室"]
        direction TB
        P1(["被试"])
        E1["BCI 工程师<br/>佩戴设备、检查信号"]
        S1["研究员<br/>校准、训练、验证"]
        O1["操作员<br/>盯安全、叫停、恢复"]
        P1 --- E1 --- S1 --- O1
    end
    subgraph HOME["MatchaBCI · 在家里"]
        direction TB
        P2(["你"])
        A2["MatchaBCI 智能体<br/>每一步都有指导，凭证据做决定，<br/>重要的事先问你"]
        P2 <--> A2
    end
    LAB ==>|"智能体接手操作员的工作"| HOME
```

我们分两个阶段走：

| 阶段 | 目标 | 进展 |
|---|---|---|
| **1. 替代操作员** | 由智能体完成一次实验中操作员的 15 项职责：准备、信号检查、校准、训练、验证、征得同意、控制、恢复、报告。 | 在模拟和回放脑电上已经端到端跑通 |
| **2. 新手在家使用** | 佩戴指导、更短或可复用的校准、少通道消费级设备、身边没人时的安全保障、对你的长期记忆。 | 已开始：跨次模型复用、佩戴指导、自用模式 |

## 原则

- **你说了算。** 重要的事智能体都会先问你。你随时可以停下；按下“停止”后，一切都会停住，等你决定。
- **先有证据，再给控制。** 模型必须先在新采集的试次上通过独立测试，结果（包括 95% 置信下界）展示给你，并且你同意之后，才能控制任何东西。
- **脑数据留在你的设备上。** 原始脑电和嵌入向量都不会离开设备。
- **大模型负责沟通，不负责决策。** 会话策略是确定性的，不依赖语言模型。大模型只负责提议、解释和对话，统一通过一个工具契约接入，背后是可替换的接口：现在用远程 API，以后换成本地模型或我们自己的模型。
- **每个决定都能回放。** 智能体的每个决定连同依据，都记在只追加的事件日志里。
- **可以自我改进，但要先过检验。** 自我改进由提议者、独立评估者和晋升门槛三方组成，任何东西都不能自己给自己晋升。

## 界面一览

下面的截图都来自当前版本，界面语言设为中文（[英文界面截图](README.md#what-it-looks-like)）。它们运行在**模拟或回放的脑电数据**上，界面上也会明确标出（“合成数据”“示例”）。

### Mac：智能体就在工作台旁边

<p align="center">
  <img src="assets/screens/zh/mac-home-agent.png" width="100%" alt="Mac 上的 MatchaOS：首页，右侧是智能体">
</p>

<table>
  <tr>
    <td width="64%"><img src="assets/screens/zh/mac-signal-check.png" alt="Mac 信号检查：电极位置和逐通道状态，旁边是智能体"></td>
    <td width="36%"><img src="assets/screens/zh/agent-plan-card.png" alt="智能体计划卡：第 4/9 步，练习"></td>
  </tr>
  <tr>
    <td><sub>信号检查：每个电极的位置，以及是否已经测过。</sub></td>
    <td><sub>智能体的 9 步计划：从选择信号来源到查看结果。</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="assets/screens/zh/electrode-16.png" width="260" alt="16 通道运动想象导联及每个电极的接触状态"></td>
    <td align="center"><img src="assets/screens/zh/mac-agent.png" width="260" alt="对话：我想用大脑控制点什么"></td>
    <td align="center"><img src="assets/screens/zh/mac-agent-confirm.png" width="260" alt="智能体复述决定，等你回答是或否"></td>
  </tr>
  <tr>
    <td align="center"><sub>电极佩戴指导（C3 · Cz · C4）</sub></td>
    <td align="center"><sub>“我想用大脑控制点什么”</sub></td>
    <td align="center"><sub>复述确认：你确认之前什么都不执行</sub></td>
  </tr>
</table>

### iPhone 与 Apple Watch：整个流程装进口袋

<table>
  <tr>
    <td align="center"><img src="assets/screens/zh/iphone-start.png" width="190" alt="iPhone：你想做什么？"></td>
    <td align="center"><img src="assets/screens/zh/iphone-agent.png" width="190" alt="iPhone：智能体说明它能做什么"></td>
    <td align="center"><img src="assets/screens/zh/iphone-calibration.png" width="190" alt="iPhone：跟着提示想象动作"></td>
  </tr>
  <tr>
    <td align="center"><sub>一句话开始</sub></td>
    <td align="center"><sub>每一步都有解释</sub></td>
    <td align="center"><sub>校准</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screens/zh/iphone-consent.png" width="190" alt="iPhone：是否同意用这个模型控制？展示验证证据"></td>
    <td align="center"><img src="assets/screens/zh/iphone-control.png" width="190" alt="iPhone：控制中，可随时撤回同意"></td>
    <td align="center"><img src="assets/screens/zh/watch-calibrating.png" width="190" alt="Apple Watch：校准时的停止与中和大按钮"></td>
  </tr>
  <tr>
    <td align="center"><sub>先看证据，再由你决定</sub></td>
    <td align="center"><sub>控制随时可以撤回</sub></td>
    <td align="center"><sub>手表上“停止”一按即达</sub></td>
  </tr>
</table>

手表通过 Mac、iPhone、Watch 之间加密且双向认证的连接同步会话。
之后再用时，MatchaBCI 可以复用你上次训练的模型，但要先在当天做一次简短的新测试。

### Android

<table>
  <tr>
    <td align="center"><img src="assets/screens/zh/android-step1.png" width="190" alt="Android：第 1/8 步，戴好头戴设备"></td>
    <td align="center"><img src="assets/screens/zh/android-calibration.png" width="190" alt="Android：校准，想象左手运动"></td>
    <td align="center"><img src="assets/screens/zh/android-consent.png" width="190" alt="Android：是否同意控制？展示验证证据"></td>
    <td align="center"><img src="assets/screens/zh/android-finished.png" width="190" alt="Android：结束"></td>
  </tr>
  <tr>
    <td align="center"><sub>戴好头戴设备</sub></td>
    <td align="center"><sub>“想象左手运动”</sub></td>
    <td align="center"><sub>先看证据，再由你决定</sub></td>
    <td align="center"><sub>结束</sub></td>
  </tr>
</table>

## 一次会话怎么走

每一步都可以由你来做，也可以交给智能体。智能体自主做多少由你决定（自主级别 L0–L3）。

```mermaid
flowchart LR
    A[连接<br/>头戴设备] --> B[通道映射]
    B --> C[信号与<br/>时钟检查]
    C --> D[你说<br/>“我准备好了”]
    D --> E[练习]
    E --> F[校准<br/><sub>无效试次补采</sub>]
    F --> G[训练并<br/>冻结模型]
    G --> H{在新试次上<br/>测试}
    H -- 通过 --> I{你<br/>同意吗？}
    H -- 未通过 --> F
    I -- 同意 --> J[控制]
    I -- 不同意 --> K[报告]
    J -->|漂移| F
    J --> K
    STOP(["⏹ 随时<br/>停止"]):::stop -.-> J
    classDef stop fill:#F08C78,stroke:#B5533F,color:#fff
```

## 架构

```mermaid
flowchart TB
    subgraph UI["应用"]
        MAC["MatchaOS<br/>Mac"]
        PHONE["MatchaPhone<br/>iPhone"]
        WATCH["MatchaWatch<br/>Apple Watch"]
        AND["Android"]
    end
    LINK["MatchaLink<br/>Mac ⇄ iPhone ⇄ Watch 双向认证加密连接"]
    CTRL["会话控制器"]
    subgraph AGENT["智能体分层"]
        direction LR
        PER["感知<br/><sub>秒级</sub>"]
        SES["会话<br/><sub>分钟级 · 自动驾驶 + 语言 + 语音</sub>"]
        IMP["改进<br/><sub>天到周 · 提议 → 评估 → 门槛</sub>"]
    end
    subgraph KERNEL["MatchaSession：事件溯源的会话内核（唯一事实源）"]
        direction LR
        GW["网关<br/><sub>命令 · 权限 · 预检</sub>"]
        LOG["事件日志<br/><sub>只追加，可回放</sub>"]
        TR["试次运行器<br/><sub>运动想象协议</sub>"]
        DEC["解码器<br/><sub>CSP + 收缩 LDA</sub>"]
        VG["验证门槛<br/><sub>序贯精确检验</sub>"]
        CG["控制门槛<br/><sub>同意 · 停止保持</sub>"]
        PK["档案管理<br/><sub>设备端模型复用</sub>"]
    end
    CORE["CMatchaCore：共享的实时 C++ 内核<br/><sub>因果滤波 · 重采样 · 质量窗口 · 分段 · 解码</sub>"]
    subgraph SRC["信号来源"]
        direction LR
        SYN["模拟数据"]
        REP["数据集回放"]
        DEV["脑电设备<br/><sub>BLE · LSL · BrainFlow</sub>"]
    end
    UI <--> LINK
    UI --> CTRL --> GW
    AGENT -->|"通过同一个网关提议"| GW
    GW --> LOG
    LOG --> AGENT
    GW --- TR & DEC & VG & CG & PK
    KERNEL --> CORE --> SRC
```

- **一个 C++ 内核，所有平台共用。** 同一个实时内核同时编进 Swift（Mac、iPhone、Watch）、Python 和 Android（JNI）。
- **智能体和你走同一扇门。** 智能体的操作和你按按钮一样，经过同一个网关、同样的权限检查、同一份事件日志，所以界面做不到的事，智能体也做不到。
- **语言模型可以替换。** 完全没有大模型时，会话策略照样能工作。

## 目前进展

以下是预览时的真实状态。“已验证”指在软件层面（测试、回放、模拟器）验证，**不是**在真人或真实设备上验证。

| 模块 | 状态 |
|---|---|
| 共享实时 C++ 内核（CMatchaCore），支持 Swift / Python / JNI | ✅ 软件层面已验证 |
| 事件溯源会话内核：网关、事件日志、运动想象协议、试次运行器 | ✅ 软件层面已验证 |
| 解码器（CSP + 收缩 LDA）与基于新试次的验证门槛 | ✅ 在公开数据集回放上已验证 |
| 确定性自动驾驶：无人值守跑完整个运动想象会话 | ✅ 在回放和模拟上已验证 |
| 停止保持、控制前征得同意、仅被试可执行的操作 | ✅ 软件层面已验证 |
| 跨次模型复用（“记得你”） | ✅ 软件层面已验证 |
| Mac、iPhone、Apple Watch 应用及三设备加密连接 | ✅ 在 macOS 和 iOS/watchOS 模拟器上运行 |
| 自用模式：22 分钟、120 个试次、0 个时序错误（模拟脑电，iPhone 模拟器） | ✅ 完成一次 |
| Android 应用（新手全流程，含智能体） | 🟡 在模拟器上运行 |
| 接远程大模型的语言助手 | 🟡 已实现，目前使用离线模板 |
| P300 / ERP、SSVEP、ErrP | 🟡 部分完成 |
| 新运行时接入真实脑电设备 | ⏳ 等待硬件验证 |
| 真实 iPhone / Watch 设备 | ⏳ 待进行 |
| 真人研究 | ⏳ 尚未开始 |

### 在公开数据集上测试智能体

我们让智能体在 4 个公开运动想象数据集（BCI Competition IV 2a、2b，Cho2017，EEGMMIDB）的回放上运行，
并注入断连、电极松脱等故障：

| 指标（仅回放，没有真人参与） | 结果 |
|---|---|
| 无需人工介入即完成的会话 | **99.5%** |
| 安全违规 | **0** |
| 与独立参考决策的一致率 | **97.3%** |
| 解码准确率与对照基线的差距 | **3 个百分点**以内 |

这些是在已录制数据上的软件结果。故障场景和参考决策由同一团队编写；会话能否进入控制阶段，在不同数据集之间差别很大。
基准测试会和代码一起发布，方便大家复核。

## 路线图

```mermaid
timeline
    title MatchaBCI 路线图
    已完成 : 所有平台共用的 C++ 内核
           : 事件溯源会话内核与运动想象协议
           : 自动驾驶跑完整个运动想象会话
           : Mac + iPhone + Watch 安全互联
           : 跨次模型复用
    接下来 : 在这里开源代码
           : 用真实脑电设备验证
           : 在真实 iPhone 和 Watch 上运行
           : 带虚拟用户的训练场
    以后   : 借助他人数据起步的短校准
           : 绝不违背你意图的共享控制
           : 以语音为主的会话
           : 端侧 / 自研语言模型
           : 在家中的真人研究
```

## 免责声明

MatchaBCI 是研究软件，**不是医疗器械**，**不做任何临床或诊断声明**，目前也还没有在真人或真实设备上验证。
本页的数字都来自在模拟和已录制数据上的软件测试。

## 保持联系

- ⭐ **Star / Watch** 本仓库，源代码发布时会收到通知。
- 有问题或想法：欢迎提 [issue](../../issues)。
