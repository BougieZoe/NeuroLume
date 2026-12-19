<div align="center">

# NeuroLume

### Intent, before movement.

**A decoding layer between brain signals and physical machines — built so assistance can begin before muscle fires, and abstain when it should.**

[![NeuroLume — 20-second showcase](assets/hero-side-twin.jpg)](assets/neurolume-20s.mp4)

▶ **[Watch the 20-second showcase](assets/neurolume-20s.mp4)**

`EEG / EMG` · `Shared autonomy` · `Human veto` · `Provenance-first`

</div>

---

## The problem

Most assistive machines are reactive. A sensor waits for force, motion, or a button press — then the machine responds. By then, the moment that mattered has already passed: a step has begun without support, a body has frozen, a person who cannot move has no way to say *now*.

The brain organizes movement before muscle executes it. Cortical preparation is the earliest evidence of intent we can measure non-invasively. NeuroLume is built around that gap — the few hundred milliseconds between *deciding* and *doing*.

## The idea

NeuroLume sits between neural signals (EEG, later EMG) and physical actuators — exoskeletons, rehabilitation devices, robots. It does not issue hard commands. It outputs a **probability distribution with confidence, latency, and provenance**, and it is allowed — required — to say **"I don't know."**

<div align="center">

![Anticipatory assist: intent detected before muscle fires](assets/use-scene.png)

*Design target, not a clinical result: assist begins before muscle fires. A reactive device waits for force and arrives late.*

</div>

Three commitments shape every layer:

| Commitment | What it means |
|---|---|
| **Anticipatory, not reactive** | Decode intent from cortical preparation, so assistance can start before force — not chase it. |
| **Abstention is a feature** | Low confidence means no action and a request for confirmation. A decoder that must always answer will eventually answer wrong, with a body attached. |
| **The human holds the veto** | Shared autonomy with an always-available human override. The machine proposes; the person disposes. |

## What exists today

**A 3D EEG digital lab.** A browser-based laboratory with a 19-site 10–20 electrode cap on a translucent head model — a living brain inside glass. Six protocols (rest, eyes-open, left/right motor imagery, blink, cognitive load) drive protocol-corresponding cortical distributions: left-hand imagery cools the right motor cortex (C4 ERD), eyes-closed warms the occipital lobe, a blink flashes the frontal pole. Electrode pulses, waveforms, and laterality stay in sync, because a visualization that doesn't correspond to the physiology teaches the wrong thing.

**A real-data research pipeline.** Offline analysis of PhysioNet EEGMMIDB recordings (64 channels, 160 Hz): EDF reading with SHA-256 integrity, event-locked epochs, bandpass filtering, artifact rejection, ERD and laterality computation — every result carrying its provenance. No hash, no result.

**An agent gateway with a human veto.** Any AI agent can join a live experiment session over MCP, HTTP, or WebSocket: observe, annotate silently, and correct only at checkpoints — never mid-thought. Learners predict before reveal, with confidence; scoring uses Brier calibration, errors are classified by mechanism, and long-term learner memory is consent-gated with export and delete. Camera, hardware, and stimulation commands are rejected by design. The human can pause every agent with one click; agents cannot resume themselves.

## Scientific honesty

NeuroLume separates what is demonstrated from what is designed:

- The digital lab runs on **synthetic teaching signals**, labelled as such everywhere. It is not a clinical measurement device.
- The research pipeline runs on **real recorded EEG**, offline. Online causal decoding is a roadmap item, not a claim.
- Latency figures (≤100 ms end-to-end) are **design targets** with an explicit budget, not measured performance.
- Known open questions — reference-electrode audit, sign conventions, subject variability — are tracked as gates, not hidden. A result that cannot survive its own audit does not ship.

We think this honesty is the product. Brain–machine interfaces will be trusted exactly as far as their builders refuse to overclaim.

## Architecture

![Evidence before action — EEG prepare, EMG confirm, IMU permit](assets/evidence-loop.gif)

```text
  EEG / EMG signals
        │
        ▼
  ┌─────────────────────────────────────────────┐
  │  NeuroLume decoding layer                   │
  │  probability · confidence · latency         │
  │  provenance · fail-safe state · abstention  │
  └─────────────────────────────────────────────┘
        │                         ▲
        ▼                         │  human veto
  Actuator (exoskeleton /         │
  rehab device / robot)      Agent gateway
                             (observe · annotate ·
                              checkpoint correction)
```

Live teaching signals and offline research data never share buffers, baselines, or types; they cross only through explicit adapters. Signal loss beyond 500 ms forces a safe state. Sustained low confidence forces confirmation or stop.

## Roadmap

- **Now** — Digital lab, real-data pipeline, agent gateway with human veto.
- **Next** — Reproducible multi-subject benchmark (S001–S010) with standard-method controls, cross-validation, and failure analysis; causal online decoding harness reporting false-trigger rate, abstention rate, and latency distribution — not accuracy alone.
- **Then** — Simulated closed loop: EEG-triggered vs. EMG-triggered assistance, measured on timing and false triggers.
- **Later** — Joint experiments with labs building the hardware we deliberately don't: exoskeletons, gait systems, rehabilitation robots.

## For labs, professors, and investors

NeuroLume is an independent project, built end-to-end with AI agents under human direction — which is also its thesis: the interface between intention and machine action is the layer where the next decade of physical AI will be won or lost.

If your lab works on motor imagery decoding, EEG–EMG fusion, anticipatory control, or assistive robotics, we would rather plug into your hardware and your questions than compete with them. If you invest in the intent interface for physical AI, this repository is the front door.

**Collaboration inquiries are welcome via GitHub Issues.**

---

<div align="center">

**NeuroLume** — See. Understand. Predict.

Owner: Zoe · Synthetic teaching signals are labelled; no clinical claims are made.

</div>
