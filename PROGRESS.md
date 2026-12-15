# Project handoff

## 2026-12-15 — Milestone 1, CAN fundamentals (in progress)

On macOS, worked through a simulated six-motor example at 100 Hz per motor with a 30 FPS camera. Calculated 5% missing messages and explained why burst loss can make joint states harder to align with images. Reviewed interpolation and byte order.

### Resume here on Linux

1. Continue in mentor mode. Ask the learner to decode the fictional frame `101#0E1001F400190000` by hand and explain the scaling. Each field is an unsigned big-endian 16-bit integer. Bytes 0–1 give position in 0.01° units, 2–3 give velocity in RPM, 4–5 give temperature in °C, and 6–7 are reserved.
2. Check the Linux distribution, kernel, vcan support, iproute2 and can-utils. Set up a virtual interface named `vcan0` only.
3. Capture the sample frame with candump while sending it with cansend in a second terminal. Verify ID 0x101, length 8 and every payload byte against the example. Record the commands, results and decoded values here.

No Linux checks, implementation, automated tests or hardware work have been performed yet. This lab makes no assumption about the SO-101 transport. The independent C++ parser comes after the virtual lab.
