<p align="center">
  <img src="assets/banner.svg" alt="MatchaBCI OS — an agent that does the lab operator's job, so brain–computer interfaces can work at home" width="100%">
</p>

<p align="center">
  <a href="README.md"><img alt="English (current)" src="https://img.shields.io/badge/EN-English-2F5245?style=for-the-badge"></a>
  <a href="README.zh-CN.md"><img alt="切换到中文" src="https://img.shields.io/badge/CN-%E4%B8%AD%E6%96%87-D8E2D3?style=for-the-badge&labelColor=9AAE97"></a>
</p>

<p align="center">
  <img alt="status" src="https://img.shields.io/badge/status-preview-6E8B74">
  <img alt="code" src="https://img.shields.io/badge/source-coming%20soon-2F5245">
  <img alt="platforms" src="https://img.shields.io/badge/platforms-Apple%20·%20Android%20·%20Windows%20(soon)-A9C4A0">
  <img alt="paradigm" src="https://img.shields.io/badge/first%20paradigm-motor%20imagery-CFE0C3">
</p>

> [!NOTE]
> **This is a preview repository.** The source code isn't here yet; it will be published here soon.
> This page shows what MatchaBCI is trying to do, what already runs, and what's still to be done.
> Watch or star the repo to hear when the code lands.

---

## Why MatchaBCI

Today a non-invasive brain–computer interface (BCI) session needs a lab, and trained people to run it:
someone fits the headset and checks every electrode, someone runs calibration and trains a decoder,
someone watches safety and stops things when they go wrong.

**MatchaBCI wants to take BCI out of the lab and into ordinary homes.** People with no experience should be
able to use it without help. An AI agent takes over the operator's job, and you are the only person who needs to be there.

<p align="center">
  <img src="assets/diagrams/en/why.svg" width="100%" alt="Today a BCI session needs a lab and several experts; with MatchaBCI an AI agent guides you through it at home">
</p>

We're getting there in two stages: first **agents replace the operator**, then **a novice can do it alone at home**.

## Principles

- **You're in charge.** The agent asks before anything important. You can stop at any time, and when you press Stop, everything stops and waits for you.
- **Evidence before control.** A model only gets to move anything after it passes an independent test on fresh trials and you say yes.
- **Your brain data stays on your device.** Raw signals never leave it.
- **The language model talks; it doesn't decide.** The session runs on deterministic rules. The language model explains, proposes and chats, and it can be swapped out.
- **Every decision can be replayed.** Each agent decision is logged with its evidence.
- **Improve, but check first.** Any improvement is checked independently before it is used.

## What it looks like

Every screenshot below comes from the current builds with the interface set to English
([中文界面截图](README.zh-CN.md#界面一览)). They run on **simulated or replayed EEG**, and the app says so on screen ("Data: Synthetic", "Sample").

### Mac: the agent sits beside the workspace

<p align="center">
  <img src="assets/screens/en/mac-home-agent.png" width="100%" alt="MatchaOS on Mac: the home screen, with the agent panel on the right">
</p>

<table>
  <tr>
    <td width="64%"><img src="assets/screens/en/mac-signal-check.png" alt="Mac signal check: electrode map and per-channel status, with the agent beside it"></td>
    <td width="36%"><img src="assets/screens/en/agent-plan-card.png" alt="Agent plan card: step 4 of 9, practice"></td>
  </tr>
  <tr>
    <td><sub>Signal check: where each electrode sits and whether it has been measured yet.</sub></td>
    <td><sub>The agent's 9-step plan, from choosing a signal source to looking at the results.</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="assets/screens/en/electrode-16.png" width="260" alt="16-channel motor imagery montage with each electrode contact state"></td>
    <td align="center"><img src="assets/screens/en/mac-agent.png" width="260" alt="Agent conversation: I want to control something with my brain"></td>
    <td align="center"><img src="assets/screens/en/mac-agent-confirm.png" width="260" alt="The agent reads back the decision and waits for yes or no"></td>
  </tr>
  <tr>
    <td align="center"><sub>Electrode fitting guidance (C3 · Cz · C4)</sub></td>
    <td align="center"><sub>"I want to control something with my brain"</sub></td>
    <td align="center"><sub>Read-back: nothing runs until you confirm</sub></td>
  </tr>
</table>

### iPhone and Apple Watch: the whole flow in your pocket

<table>
  <tr>
    <td align="center"><img src="assets/screens/en/iphone-start.png" width="190" alt="iPhone: What would you like to do?"></td>
    <td align="center"><img src="assets/screens/en/iphone-agent.png" width="190" alt="iPhone: the agent explains what it can do"></td>
    <td align="center"><img src="assets/screens/en/iphone-calibration.png" width="190" alt="iPhone: follow the cue and imagine the movement"></td>
  </tr>
  <tr>
    <td align="center"><sub>Start from a sentence</sub></td>
    <td align="center"><sub>The agent explains every step</sub></td>
    <td align="center"><sub>Calibration</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screens/en/iphone-consent.png" width="190" alt="iPhone: agree to control with this model? validation evidence shown"></td>
    <td align="center"><img src="assets/screens/en/iphone-control.png" width="190" alt="iPhone: control active, consent can be withdrawn"></td>
    <td align="center"><img src="assets/screens/en/watch-calibrating.png" width="190" alt="Apple Watch: big Stop and Neutralize buttons during calibration"></td>
  </tr>
  <tr>
    <td align="center"><sub>The evidence first, then your decision</sub></td>
    <td align="center"><sub>Control you can withdraw at any time</sub></td>
    <td align="center"><sub>Stop is always one tap away on the watch</sub></td>
  </tr>
</table>

The watch follows the session over an encrypted, mutually authenticated link between Mac, iPhone and Watch.
On a later day, MatchaBCI can offer the model you trained last time, but only after a short fresh test that day.

### Android

<table>
  <tr>
    <td align="center"><img src="assets/screens/en/android-step1.png" width="190" alt="Android: step 1 of 8, put the headset on"></td>
    <td align="center"><img src="assets/screens/en/android-calibration.png" width="190" alt="Android: calibration, imagine moving your left hand"></td>
    <td align="center"><img src="assets/screens/en/android-consent.png" width="190" alt="Android: agree to control? validation evidence shown"></td>
    <td align="center"><img src="assets/screens/en/android-finished.png" width="190" alt="Android: finished"></td>
  </tr>
  <tr>
    <td align="center"><sub>Put the headset on</sub></td>
    <td align="center"><sub>"Imagine moving your left hand"</sub></td>
    <td align="center"><sub>Evidence, then your decision</sub></td>
    <td align="center"><sub>Finished</sub></td>
  </tr>
</table>

## How a session goes

<p align="center">
  <img src="assets/diagrams/en/session-flow.svg" width="100%" alt="Eight steps: connect, check, practice, calibrate, train, test, agree, control. Test and agree are gates; stop works at any moment">
</p>

## Architecture

<p align="center">
  <img src="assets/diagrams/en/architecture.svg" width="100%" alt="Apps on Mac, iPhone, Apple Watch and Android sit on a session kernel, a real-time C++ core and signal sources; an AI agent proposes actions through the same gateway">
</p>

- **One core, every device.** The same real-time engine runs on computers, phones, tablets and watches: Apple and Android today, Windows next.
- **The agent goes through the same door as you.** It can't do anything the app itself couldn't, and every decision is logged and can be replayed.
- **The language model is swappable.** The session runs without one; a remote model today, an on-device one later.
- **Your raw signals stay on your device.**

## What it can do today

- 🧠 **Run a complete motor-imagery BCI session with an agent**: from connecting and checking the signal, through calibration and training, to testing and control, coached step by step.
- 🛡️ **Keep you in charge**: control only after the model passes a test and you agree, and Stop works at any moment.
- 🔁 **Remember you**: it can reuse your model from an earlier session after a short check.
- 📱 **Work across your devices**: computer, phone and watch linked securely, with apps for Apple and Android.
- 🧪 **Check itself**: the agent is tested against replays of public EEG datasets with injected faults.

So far this runs on simulated and recorded EEG. Validation with real headsets and with people is next.

## What's next

- 🔓 **Open-source the code** in this repository.
- 🎧 **Work with real headsets**, validated on hardware and on real phones and watches.
- 💻 **More ecosystems and wearables**: a Windows app, and more phones, watches and bands.
- 🔌 **Support many more devices**: consumer and research headsets from different vendors, through one interface.
- 🌐 **Go beyond EEG**: bring in other neural and physiological signals such as fNIRS, EMG and EOG, so the same agent can work with more kinds of devices.
- ⚡ **Shorter calibration**, more BCI paradigms, and voice-first sessions.
- 🏠 **On-device language model**, and studies with people at home.

## Disclaimer

MatchaBCI is research software. It is **not a medical device**, makes **no clinical or diagnostic
claims**, and has not been tested with people or validated on real headsets yet.

## Stay in touch

- ⭐ **Star / watch** this repo to get notified when the source code is published.
- Questions or ideas: open an [issue](../../issues).

