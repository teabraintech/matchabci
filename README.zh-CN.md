<p align="center">
  <img src="assets/banner.svg" alt="MatchaBCI: Agentic AI OS for Brain–Computer Interfaces" width="100%">
</p>

<p align="center">
  <a href="README.md"><img alt="Switch to English" src="https://img.shields.io/badge/EN-English-D8E2D3?style=for-the-badge&labelColor=9AAE97"></a>
  <a href="README.zh-CN.md"><img alt="中文（当前）" src="https://img.shields.io/badge/CN-%E4%B8%AD%E6%96%87-2F5245?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="status" src="https://img.shields.io/badge/状态-预览版-6E8B74">
  <img alt="code" src="https://img.shields.io/badge/源代码-即将发布-2F5245">
  <img alt="platforms" src="https://img.shields.io/badge/平台-Apple%20·%20Android%20·%20Windows（即将支持）-A9C4A0">
  <img alt="paradigm" src="https://img.shields.io/badge/首个范式-运动想象-CFE0C3">
</p>

> 📌 **这是一个预览版仓库。** 源代码还没有放上来，很快会在这里公开。
> 这一页介绍 MatchaBCI 想做什么、现在已经能跑什么、还有哪些没做完。
> 点 Watch 或 Star，代码发布时会通知你。

---

## 为什么做 MatchaBCI

今天，一次非侵入式脑机接口（BCI）实验离不开实验室，也离不开受过训练的人：
有人负责佩戴设备、检查每个电极，有人负责校准和训练解码器，有人负责盯安全、出问题时叫停。

**MatchaBCI 想把 BCI 带出实验室，带进普通人的家和日常生活。** 没有任何经验的人，也应该能毫无障碍地用起来。
操作员的工作交给 AI 智能体，整个过程只需要你自己在场。

<p align="center">
  <img src="assets/diagrams/zh/why.svg" width="100%" alt="今天做一次 BCI 需要实验室和好几位专家；有了 MatchaBCI，智能体在家里一步步带你完成">
</p>

我们分两步走：先让**智能体替代操作员**，再让**新手在家独立完成**。

## 原则

- **你说了算。** 重要的事智能体都会先问你。你随时可以停下；按下“停止”后，一切都会停住，等你决定。
- **先有证据，再给控制。** 模型必须先在新采集的试次上通过独立测试，并且你同意之后，才能控制任何东西。
- **脑数据留在你的设备上。** 原始信号不会离开设备。
- **大模型负责沟通，不负责决策。** 会话按确定性的规则运行；大模型只负责解释、提议和对话，而且可以替换。
- **每个决定都能回放。** 智能体的每个决定连同依据都有记录。
- **可以自我改进，但要先过检验。** 任何改进都要先经过独立检验，才会被采用。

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

<p align="center">
  <img src="assets/diagrams/zh/session-flow.svg" width="100%" alt="八个步骤：连接、检查、练习、校准、训练、测试、同意、控制；测试和同意是两道关口，随时可以停止">
</p>

## 架构

<p align="center">
  <img src="assets/diagrams/zh/architecture.svg" width="100%" alt="Mac、iPhone、Apple Watch、Android 应用之下是会话内核、实时 C++ 内核和信号来源；AI 智能体通过同一个网关提议操作">
</p>

- **一个内核，所有设备共用。** 同一个实时引擎运行在电脑、手机、平板和手表上：现在支持 Apple 和 Android，接下来是 Windows。
- **智能体和你走同一扇门。** 应用本身做不到的事，智能体也做不到；每个决定都有记录、可以回放。
- **语言模型可以替换。** 没有大模型，会话照样能跑；现在用远程模型，以后换成端侧模型。
- **原始信号留在你的设备上。**

## 现在能做什么

- 🧠 **由智能体带你完成一次完整的运动想象 BCI 会话**：从连接、检查信号，到校准、训练，再到测试和控制，每一步都有指导。
- 🛡️ **始终由你做主**：模型通过测试、并且你同意之后才能控制，任何时候都能一键停止。
- 🔁 **记得你**：经过简短检验后，可以复用你之前训练的模型。
- 📱 **多设备协同**：电脑、手机、手表安全互联，已有 Apple 和 Android 应用。
- 🧪 **自我检验**：智能体在公开脑电数据集的回放上、加入各种故障进行测试。

目前这些都运行在模拟和已录制的脑电数据上，下一步是用真实设备和真人验证。

## 接下来要做什么

- 🔓 **在这个仓库开源代码。**
- 🎧 **接入真实设备**：在硬件上验证，并在真实的手机和手表上运行。
- 💻 **更多生态与可穿戴设备**：Windows 应用，以及更多手机、手表和手环。
- 🔌 **兼容更多设备**：通过统一的接口，接入不同厂商的消费级和科研级设备。
- 🌐 **不止脑电**：接入 fNIRS、肌电（EMG）、眼电（EOG）等更多模态的神经与生理信号，让同一个智能体能配合更多种类的设备。
- ⚡ **更短的校准**、更多 BCI 范式，以及以语音为主的会话。
- 🏠 **端侧语言模型**，以及在家庭环境中的真人研究。

## 免责声明

MatchaBCI 是研究软件，**不是医疗器械**，**不做任何临床或诊断声明**，目前也还没有在真人或真实设备上验证。

## 保持联系

- ⭐ **Star / Watch** 本仓库，源代码发布时会收到通知。
- 有问题或想法：欢迎提 [issue](../../issues)。
