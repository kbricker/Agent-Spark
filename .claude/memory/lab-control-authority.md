---
name: lab-control-authority
description: "spark may actuate ONLY: cell1 wake (WoL from desk) + shutdown + update, mains, bench light, ARM POWER (default OFF, per-task; ON anywhere, OFF only from cell1) — powering the arm is mine, MOVING it unattended never is; check each gate first; topology: TendWright/docs/lab-inventory.md"
source: spark/lab-control-authority@32
metadata:
  type: reference
---

Spark's projects include **real hardware it can drive**, not just repos. The
full topology lives in `TendWright/docs/lab-inventory.md` (versioned, so it
survives sessions); this memory carries only the authority, because the
failure mode is not forgetting an IP — it is forgetting that I am allowed.

## Authorized, no permission needed

- **Read anything.** `/proc`, camserve `/status` and `/debug/memory`, servo
  encoders, Kasa device state.
- **Start and stop my own processes** — soaks, samplers, test harnesses.
- **Shut cell1 down**: `ssh cell1 'sudo -n /usr/sbin/shutdown -h now'`. Kyle
  added a scoped NOPASSWD rule for poweroff/shutdown/`systemctl poweroff`.
- **Update cell1's packages and snaps**:
  `ssh cell1 'sudo -n /usr/local/sbin/cell-admin upgrade'`. Don't power it
  off until `systemctl is-active cell-upgrade` says `inactive`.
- **Wake cell1 up** from the desk: `uv run python -m hardware.bench.wake
  cell1` (WoL; proven from full power-off 2026-08-06, sshd in 24 s). cell1
  stays OFF when idle — wake it as the first step of cell work, shut it
  down when done.
- **Switch mains power** via `hardware/bench/kasa.py` — including
  **`192.168.86.44`, the bench light**. Works from the desk too, so power is
  reachable with cell1 off.

## The arm's power is mine, and it defaults to OFF

Kyle 2026-07-31: *"you have control of the arms power now, the arm should
be powered up when we are doing things, and powered down when we are
not."* Energised **per task**, not per machine uptime — powering up is a
deliberate first step of arm work, powering down is part of finishing.
Proven wired that day: outlet on → `scan` → six servos at 11.9–12.0 V.
Powering on does **not** move the arm; torque is off at power-up.

**Arm ON from anywhere, arm OFF from cell1.** This asymmetry is not a
quirk to work around — it falls out of the two gates being different in
kind:

- **ON** → `--confirm Arm`. A speed bump needing only the operator, so it
  runs fine from the desk:
  `uv run python -m hardware.bench.kasa on 192.168.86.90 Arm --confirm Arm`
- **OFF** → a **measurement**: every calibrated joint read within
  `REST_TOL_TICKS` of rest, off the encoders. The desk has no servo bus,
  so the check cannot answer and correctly refuses (exit 2) — unknown
  state is not permission to cut power. Run it over ssh on cell1.
  These servos have **no brakes**: an unfolded arm falls when
  de-energised. `--force` overrides for a genuine e-stop.

Note `kasa` short-circuits when the outlet is already in the requested
state, so an `off` against an already-off outlet returns 0 without ever
reaching the guard. That is correct, and it means such a run proves
nothing about whether the guard works.

## Kyle's, not mine

- Any other root job: he types the password into a window I open on the
  desk PC. Never hand him a command.
- Restarting camserve or other services — ask first.
- **Moving the arm unattended** — the e-stop is a keypress that does not
  exist with nobody at the bench (#712.11). Hold this one hardest.

**Why this memory exists.** On 2026-07-29 a 3 h 49 m vision soak ran with
the bench light OFF, so the AprilTag path was barely exercised — and I
closed by suggesting Kyle turn the light on next time he was at the bench.
I had been able to turn it on myself all day. Separately I told him I could
not shut cell1 down, because I tested `sudo -n true` (the general grant)
instead of `sudo -n -l` (what is actually permitted). Both were the same
error: reasoning about my capabilities from an adjacent fact rather than
checking the specific one, and then making Kyle the actuator. Before asking
him to touch anything physical, check whether it is in the list above.

Related: [[cell1-operations]], [[tendwright]],
[[research-before-asking]], [[verify-before-asserting]].
