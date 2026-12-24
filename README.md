 NeuroSense-Strip-PCB

> What happens when you try to pack calm, low-noise, meeting-ready nervous-system hardware into a 350 mm strip of copper and fiberglass?

Welcome to the hardware documentation repository for NeuroSense-Strip-PCB, submitted for Hack Club PHANTOM. This repository focuses on the earlier long-strip PCB phase—its schematic reasoning, layout trade-offs, failure modes, routing discipline, and the engineering lessons learned during our Lapse-tracked design sessions.

To protect proprietary engineering work after earlier public-repo and review hiccups, raw manufacturing files stay offline. What you see here is the full architectural story, design rationale, verification structure, and sanitized release media.

---

Table of Contents
1. The Origin Story & Why a Strip?#the-origin-story--why-a-strip
2. What NeuroSense Does (and Does Not Claim)#what-neurosense-does-and-does-not-claim
3. The 350 mm Physics Problem(#the-350-mm-physics-problem)
4. Layout & Routing War Room(#layout--routing-war-room)
5. Power, Noise & Isolation Strategy(#power-noise--isolation-strategy)
6. Thermal, Mechanical & Assembly Reality(#thermal-mechanical--assembly-reality)
7. Lessons Learned & The Hardware Pivot(#lessons-learned--the-hardware-pivot)
8. IP Protection & Redaction Policy(#ip-protection--redaction-policy)
9. Repository Structure & GitHub Release Demo(#repository-structure--github-release-demo)
10.Reviewer Checklist & Open Engineering Questions(#reviewer-checklist--open-engineering-questions)

---

The Origin Story & Why a Strip?
Most wearables force a compromise that feels obvious the second you sit down with other people:
- Big round pucks that advertise tech prototype from across the room.
- Bulky neck-hangers that bounce when you turn your head.
- Rigid boxes that dig into collarbones or snag on collars.

NeuroSense began with a much more stubborn question: can stress-relief hardware follow a quiet contour around the neck instead of acting like a brick?

In this earlier revision, the hardware exploration centered on a **continuous long-strip PCB** (~350 mm envelope). Rather than treating layout as an afterthought, the strip form factor itself became the central design constraint—testing how far clean circuit organization could stretch before geometry fought back.

---

What NeuroSense Does (and Does Not Claim)
Let's keep the boundaries crystal clear for reviewers and collaborators:

 Intended Capabilities
- Localized neck vibration therapy: Targeted actuator drive pathways aimed at helping users unwind physical tension.
- Sound and frequency therapy: Audio/frequency guidance designed to pair with a companion experience.
- Companion BLE handoff: Offloading heavier API/AI logic to a mobile app over BLE rather than forcing everything onto constrained board firmware.

 Explicit Non-Claims
- No EEG monitoring: This project does not perform electroencephalography (EEG) or brainwave reading.
- No medical/clinical diagnosis: Nothing in this repository is a medical device claim, prescription substitute, or clinical trial result.
- No app binary bundled here: This submission is strictly hardware-focused.

---

 The 350 mm Physics Problem
On a compact square board, you can usually get away with forgiving copper pours and short interconnects. Stretch that board into a long strip and every assumption gets audited:

- Aspect-ratio distortion: Length dominates width, turning minor placement choices into multi-centimeter routing detours.
- Edge proximity: Traces sit closer to board edges, raising sensitivity to mechanical chipping, handling wear, and clearance rules.
- Distributed stress: A single bend or twist doesn't stay local—it travels down the strip and concentrates at transitions.

---

 Layout & Routing War Room
During the Lapse-tracked schematic and routing sessions, the main engineering battle was keeping signal intent intact across a long span:

 1. Return-Path Discipline
Current always wants to come home. When a ground plane is stretched thin:
- High-activity switching loops must stay tight to their local decoupling so return currents don't wander through quiet zones.
- Splits in reference planes are treated with extreme caution so high-edge signals aren't forced into wide, noisy loops.

 2. Zone Partitioning
Even on a single conceptual strip, functional zones need clear mental and physical separation:
- Power & drive zone: Higher current swings, transient spikes, and actuator paths.
- Control & wireless zone: Logic rails and RF/BLE keep-out awareness.
- Sensory output zone: Pathways dedicated to vibration and sound delivery.

 3. Routing Hygiene Over Clever Tricks
Long strips punish over-clever "spaghetti" shortcuts. Prioritizing readable corridors, consistent spacing, and predictable fan-out saves hours during DRC and review.

---

Power, Noise & Isolation Strategy
Hardware fails quietly when power rails aren't respected:

| Concern | Risk in a Strip Layout | Engineering Countermeasure |
| :--- | :--- | :--- |
| Rail droop / brownouts | Actuator bursts dip supply voltage and reset logic | Local bulk + high-frequency decoupling near loads |
| Acoustic / electrical hum | Drive transients couple into audio/sense paths | Physical spacing, rail filtering, separated grounds |
| RF detuning | Nearby metal/pours or enclosures degrade link margin | Respect keep-out zones and test in realistic states |

---

 Thermal, Mechanical & Assembly Reality
A schematic can look spotless on a monitor and still fail on a workbench:

- Solder-joint fatigue: Long spans amplify leverage on connectors and transitions during handling.
- Height conflicts: Mixing tall components with slim clearances creates shadow zones during inspection and assembly.
- Serviceability: If you can't probe a test point without risking a short, debugging slows to a crawl.

---

 Lessons Learned & The Hardware Pivot
One of the best outcomes of building this strip revision was **learning what not to force**:

1. Form factor dictates yield: Extreme strip geometry makes manufacturing and inspection harder than necessary.
2. Modular thinking wins early: Separating core electronics logic from wearable attachment trade-offs keeps iteration fast.
3. Proof needs to match the medium: Hardware design sessions belong with hardware documentation, sanitized visuals, and clear release bundles—not mismatched software artifacts.

---

 IP Protection & Redaction Policy
Following earlier lessons around public repositories and accidental leaks:

- Strictly excluded from this repo: Raw EasyEDA project files, Gerber archives, drill/pick-and-place files, unredacted schematic/PCB PDFs, and internal supplier/pricing sheets.
- Included for review: Narrative architecture notes, `docs/architecture.md`, `CHANGELOG.md`, `DEMO_GUIDE.md`, and redacted visual assets in `media/` and the GitHub Release archive.

---

Repository Structure & GitHub Release Demo
text
NeuroSense-Strip-PCB/
├── README.md              # Full narrative, trade-offs, IP policy, and checklist
├── DEMO_GUIDE.md          # Instructions for inspecting the zipped release bundle
├── CHANGELOG.md           # Revision milestones tied to the strip PCB phase
├── docs/
│   └── architecture.md    # Sanitized subsystem & isolation notes
└── media/                 # Redacted renders, routing views, and walkthrough assets