---
name: blackengine-teamvoice
description: Work on the pure Wang voice core, deterministic session, frame, jitter and host-provider contract.
---

Use the exact official Wang 1.0.11 compiler and the adjacent BlackEngine minimum declaration. Package entry src/Lib.wang. Source is pure deterministic, not a real device or network integration.

- Session owns the fixed-tick clock; Frame validates the bounded protocol; JitterBuffer owns copied frames and deterministic loss counters. Keep host bridge descriptors explicit and never interpret an integer as a device pointer.
- Do not claim OPUS encode/decode from frame tags or simulate real microphones. External actual device and codec providers need independent qualification.
- Run strict ownership, 14 synthetic tests in each actual Source/WBC/native mode, and exact deterministic Harness output parity. No routine hardware or user media.
