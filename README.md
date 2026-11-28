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
  <img alt="platforms" src="https://img.shields.io/badge/platforms-macOS%20·%20iOS%20·%20watchOS%20·%20Android-A9C4A0">
  <img alt="paradigm" src="https://img.shields.io/badge/first%20paradigm-motor%20imagery-CFE0C3">
</p>

> [!NOTE]
> **This is a preview repository.** The source code isn't here yet; it will be published here soon.
> This page shows what MatchaBCI is trying to do, what already runs, and what's still to be done.
> Watch or star the repo to hear when the code lands.

---

## Why MatchaBCI

Today a non-invasive brain–computer interface (BCI) session needs a lab, and a trained person running it:
someone who fits the headset, checks every electrode, runs calibration, trains a decoder, decides whether
it is good enough, and stops things safely when they go wrong.

**MatchaBCI wants to take BCI out of the lab and into ordinary homes.** People with no experience should be
able to use it without help. An AI agent takes over the operator's job, and the participant stays the
only human in the loop.

```mermaid
flowchart LR
    subgraph LAB["Today · in the lab"]
        direction TB
        P1(["Participant"])
        E1["BCI engineer<br/>fits the headset, checks signals"]
        S1["Researcher<br/>runs calibration, trains, validates"]
        O1["Operator<br/>watches safety, stops, recovers"]
        P1 --- E1 --- S1 --- O1
    end
    subgraph HOME["MatchaBCI · at home"]
        direction TB
        P2(["You"])
        A2["MatchaBCI agent<br/>coaches every step, decides with evidence,<br/>asks before anything important"]
        P2 <--> A2
    end
    LAB ==>|"agents do the operator's job"| HOME
```

We're getting there in two stages:

| Stage | Goal | Where we are |
|---|---|---|
| **1. Replace the operator** | Agents handle the 15 operator duties of a session: setup, signal checks, calibration, training, validation, consent, control, recovery, reporting. | Working end to end on simulated and replayed EEG |
| **2. Novice at home** | Fitting guidance, short or reused calibration, low-channel consumer headsets, safety when nobody else is around, long-term memory of you. | Started: cross-session model reuse, fitting guidance, self-use mode |

## Principles

- **You're in charge.** The agent asks before anything important. You can stop at any time, and when you press Stop, everything stops and waits for you.
- **Evidence before control.** A model only gets to move anything after it passes an independent test on fresh trials, with the result shown to you (including a 95% lower confidence bound), and you say yes.
- **Your brain data stays on your device.** Raw EEG and embeddings never leave it.
- **The LLM talks; it doesn't decide.** Session policy is deterministic and doesn't depend on a language model. The LLM only proposes, explains and chats, through one tool contract that sits behind a replaceable interface: a remote API today, a local or our own model later.
- **Every decision can be replayed.** Each agent decision is logged with its evidence in an append-only event log.
- **Improve, but check first.** Self-improvement uses a proposer, an independent evaluator, and a promotion gate. Nothing promotes itself.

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

Every step can be done by you or by the agent. You choose how much it does on its own (autonomy levels L0–L3).

```mermaid
flowchart LR
    A[Connect<br/>headset] --> B[Map channels]
    B --> C[Signal &amp;<br/>clock checks]
    C --> D[You say<br/>“I'm ready”]
    D --> E[Practice]
    E --> F[Calibrate<br/><sub>bad trials redone</sub>]
    F --> G[Train &amp;<br/>freeze model]
    G --> H{Test on<br/>fresh trials}
    H -- passes --> I{You<br/>agree?}
    H -- fails --> F
    I -- yes --> J[Control]
    I -- no --> K[Report]
    J -->|drift| F
    J --> K
    STOP(["⏹ Stop<br/>any time"]):::stop -.-> J
    classDef stop fill:#F08C78,stroke:#B5533F,color:#fff
```

## Architecture

```mermaid
flowchart TB
    subgraph UI["Apps"]
        MAC["MatchaOS<br/>Mac"]
        PHONE["MatchaPhone<br/>iPhone"]
        WATCH["MatchaWatch<br/>Apple Watch"]
        AND["Android"]
    end
    LINK["MatchaLink<br/>mutual-auth, encrypted Mac ⇄ iPhone ⇄ Watch link"]
    CTRL["Session controller"]
    subgraph AGENT["Agent layers"]
        direction LR
        PER["Perception<br/><sub>seconds</sub>"]
        SES["Session<br/><sub>minutes · Autopilot + language + voice</sub>"]
        IMP["Improvement<br/><sub>days–weeks · proposer → evaluator → gate</sub>"]
    end
    subgraph KERNEL["MatchaSession: event-sourced session kernel (single source of truth)"]
        direction LR
        GW["Gateway<br/><sub>commands · authority · preflight</sub>"]
        LOG["Event log<br/><sub>append-only, replayable</sub>"]
        TR["Trial runner<br/><sub>MI protocol</sub>"]
        DEC["Decoder<br/><sub>CSP + shrinkage LDA</sub>"]
        VG["Validation gate<br/><sub>sequential exact test</sub>"]
        CG["Control gate<br/><sub>consent · stop-hold</sub>"]
        PK["Profile keeper<br/><sub>on-device model reuse</sub>"]
    end
    CORE["CMatchaCore: shared real-time C++ kernel<br/><sub>causal filtering · resampling · quality windows · epochs · decoding</sub>"]
    subgraph SRC["Signal sources"]
        direction LR
        SYN["Synthetic"]
        REP["Dataset replay"]
        DEV["EEG headsets<br/><sub>BLE · LSL · BrainFlow</sub>"]
    end
    UI <--> LINK
    UI --> CTRL --> GW
    AGENT -->|"proposes, through the same gateway"| GW
    GW --> LOG
    LOG --> AGENT
    GW --- TR & DEC & VG & CG & PK
    KERNEL --> CORE --> SRC
```

- **One C++ core, every platform.** The same real-time kernel is built into Swift (Mac, iPhone, Watch), Python, and Android (JNI).
- **The agent goes through the same door as you.** Agent actions go through the same gateway, permission checks and event log as button presses, so the agent can never do what the UI couldn't.
- **The language model is swappable.** Session policy works with no LLM at all.

## Where we are

Honest status, as of the preview. "Verified" means verified in software (tests, replay, simulators), **not** with people or real headsets.

| Area | Status |
|---|---|
| Shared real-time C++ kernel (CMatchaCore) on Swift / Python / JNI | ✅ Verified in software |
| Event-sourced session kernel: gateway, event log, MI protocol, trial runner | ✅ Verified in software |
| Decoder (CSP + shrinkage LDA) and validation gate on fresh trials | ✅ Verified on replayed public datasets |
| Deterministic Autopilot: runs a whole MI session unattended | ✅ Verified on replay and simulation |
| Stop-hold, consent before control, participant-only actions | ✅ Verified in software |
| Cross-session model reuse ("remembers you") | ✅ Verified in software |
| Mac app, iPhone and Apple Watch apps, encrypted three-device link | ✅ Runs on macOS and the iOS/watchOS simulators |
| Self-use mode: 22-minute run, 120 trials, 0 timing errors (simulated EEG, iPhone simulator) | ✅ Done once |
| Android app (full novice flow with the agent) | 🟡 Runs on the emulator |
| Language assistant with a remote LLM | 🟡 Built; offline templates for now |
| P300 / ERP, SSVEP, ErrP | 🟡 Partial |
| Real EEG headsets on the new runtime | ⏳ Waiting for hardware validation |
| Real iPhone / Watch devices | ⏳ Pending |
| Studies with people | ⏳ Not started |

### Testing the agent on public datasets

We run the agent against replays of four public motor-imagery datasets (BCI Competition IV 2a and 2b,
Cho2017, EEGMMIDB), with injected faults such as a dropped connection or an electrode coming loose:

| Measure (replay only, no people) | Result |
|---|---|
| Sessions finished without a person stepping in | **99.5%** |
| Safety violations | **0** |
| Agreement with an independent reference decision | **97.3%** |
| Decoding accuracy vs. matched baseline | within **3 pp** |

These are software results on recorded data. The fault scenarios and the reference were written by the
same team, and how often a session qualified for control depended heavily on the dataset. We'll publish
the benchmark with the code so others can check it.

## Roadmap

```mermaid
timeline
    title MatchaBCI roadmap
    Done : Shared C++ kernel on every platform
         : Event-sourced session kernel and MI protocol
         : Autopilot runs a whole MI session
         : Mac + iPhone + Watch with a secure link
         : Model reuse across sessions
    Next : Open-source the code here
         : Validate with real EEG headsets
         : Run on real iPhone and Watch devices
         : Training gym with simulated users
    Later : Short calibration that starts from other people's data
          : Shared control that never overrides you
          : Voice-first sessions
          : On-device / our own language model
          : Studies with people at home
```

## Disclaimer

MatchaBCI is research software. It is **not a medical device**, makes **no clinical or diagnostic
claims**, and has not been tested with people or validated on real headsets yet. The numbers on this page
come from software tests on simulated and recorded data.

## Stay in touch

- ⭐ **Star / watch** this repo to get notified when the source code is published.
- Questions or ideas: open an [issue](../../issues).

