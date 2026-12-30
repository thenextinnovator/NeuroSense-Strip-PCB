# NeuroSense-Strip-PCB

> **What happens when you try to pack calm, low-noise, meeting-ready nervous-system hardware into a 350 mm strip of copper and fiberglass?**

Welcome to the hardware documentation repository for **NeuroSense-Strip-PCB**—the long-strip PCB design phase of **NeuroSense**, a slim wearable neckband built to deliver targeted neck vibration therapy, sound and frequency therapy, and real-time in-ear AI audio guidance over Bluetooth Low Energy (BLE).

Most wearable projects hide their messy early revisions. This repo documents the *actual* engineering journey: how we tried to squeeze multi-domain electronics into an 11.9 mm × 350 mm continuous C-shaped form factor, what broke along the way, how we kept noisy actuation away from sensitive audio and sensor paths, and why those exact constraints reshaped the next generation of the hardware.

MY project is a neckband that can read stress level and relieves stress and anxiety and depression . It can read HRV,ECG,bodytemp,Oxygen,Blood pressure & GSR values
It has Vibration haptics therapies that we give to the vagus nerve that relieves users stress and it also has audio therapues ,You can also choose the Therapy type 
---

## Live Release & Walkthrough
Want to inspect the phase without cloning anything? Start with the published GitHub Release:
and 
* **Release:** [`v0.1.0-strip-pcb-demo`](https://github.com/thenextinnovator/NeuroSense-Strip-PCB/releases/tag/v0.1.0-strip-pcb-demo)
* **Offline Bundle:** `neurosense-strip-pcb-demo-v0.1.0.zip` (`DEMO_GUIDE.md` + redacted PCB/schematic PNG views)
* **Video Walkthrough:** `PCB_Routing_demowalkaround_compressed.mp4` (attached directly to the Release)
* **Deep-Dive Docs:** [Architecture](docs/architecture.md) · [Demo Guide](DEMO_GUIDE.md) · [Changelog](CHANGELOG.md)

---

## Redacted Board & Schematic Views

### Central Strip Section
![Central PCB view](media/Central_PCB_view.png)

### Left-Side Layout
![Left side PCB view](media/Leftside_PCB_View.png)

### Right-Side Layout
![Right side PCB view](media/Rightside_PCB_view.png)

### Sanitized Schematic Overview
![Schematic view](media/Schematic_view.png)

---

## Why This Project Exists
Stress-relief wearables usually fail in one of two ways: either they look like clunky medical straps you'd never wear in a meeting, or they shrink down so much that the electronics become a noise and reliability nightmare.

The goal for **NeuroSense** was a slim, continuous C-shaped neckband wrapped in flexible TPU that could:
1. Deliver targeted vibration cues to specific neck regions for stress relief.
2. Pair sound/frequency therapy with live, conversational AI guidance straight to the user's ear.
3. Stay unobtrusive enough (~11.9 mm wide) to wear comfortably all day.

*(Note: NeuroSense does **not** perform EEG brainwave monitoring or make medical-grade claims.)*

---

## Architecture & Tech Stack
This strip-PCB phase explored packing the following subsystems across a long, narrow board:

* **Form Factor:** ~350 mm length × ~11.9 mm width target inside a C-shaped TPU enclosure
* **Compute & Control:** ESP32-S3-PICO-1 and STM32F411CEU6 coprocessor exploration
* **Audio Subsystem:** INMP441 digital MEMS microphone path (`INMP441ACEZ-R7`)
* **Actuation & Therapy:** Neck vibration driver paths and sound/frequency routing
* **Power & Rails:** Separated power distribution to isolate actuation/audio spikes from sensitive low-level lines
* **Companion App Link:** Bluetooth Low Energy (BLE) connection to the NeuroSense Flutter mobile app, which relays queries to the Gemini API for in-ear AI audio guidance
* **Documentation Stack:** Markdown (`README.md`, `docs/architecture.md`, `DEMO_GUIDE.md`, `CHANGELOG.md`)

---

## What Broke & What We Learned
Stretching a PCB out to **350 mm** while keeping it **11.9 mm wide** sounds clean in CAD—until you actually route it:

* **Routing Bottlenecks:** With almost no vertical room to spare, running power, digital audio, and control lines past each other without creating crosstalk or awkward bottlenecks became a constant puzzle.
* **Power Integrity Over Distance:** Long, thin rails mean higher resistance and bigger headaches when vibration motors or audio loads switch on.
* **Mechanical Stress:** A long strip sitting inside a curved TPU band experiences bending stress that compact square boards don't have to worry about.
* **The Big Pivot:** Fighting bare-IC assembly and long-strip routing constraints is exactly what pushed the later evolution of NeuroSense away from a single ultra-long strip and toward a standard, affordable rigid PCB with modular components inside a detachable clip-on housing.

---

## Repository Structure
```text
NeuroSense-Strip-PCB/
├── docs/
│   └── architecture.md        # Rail strategy, subsystem boundaries & design trade-offs
├── media/
│   ├── Central_PCB_view.png   # Redacted central routing view
│   ├── Leftside_PCB_View.png  # Redacted left-side routing view
│   ├── Rightside_PCB_view.png # Redacted right-side routing view
│   └── Schematic_view.png     # Redacted schematic snapshot
├── CHANGELOG.md               # Revision history for the strip-PCB phase
├── DEMO_GUIDE.md              # Step-by-step guide to the Release bundle & video
└── README.md                  # You are here
