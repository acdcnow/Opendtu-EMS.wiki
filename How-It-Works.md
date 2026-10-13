# How it works

One page for the whole control law: what it computes, why the formula looks like that, what the
mode ladder does, what the watchdog watches and where the open-phase in the morning comes from.

**Notation:** `solar`, `grid`, `bat`, `soc` are the EMS sensors (`sensor.ems_solar_power`,
`sensor.ems_grid_power`, `sensor.ems_battery_charge_power`, `sensor.ems_battery_soc`). `grid` is
**positive while importing**, `bat` is **positive while charging** (discharge is negative).

---

## 1. The one invariant: never export

The allowed arithmetic of the metering point is

```
grid = house load + bat − solar          (W, signed grid)
```

Zero export means `grid ≥ 0`, i.e. `solar ≤ house load + bat`. The EMS therefore never asks the
array for more than *the house needs plus what the battery can take*, and aims slightly into the
import side (`EMS grid bias`, +20 W) so that meter noise, the ESS ramp and a lagging meter do
not push the grid over the boundary.

## 2. The target

`sensor.ems_limit_target` is the single source of truth — one percentage for all inverters:

```
offer   = min(EMS max charge power, EMS charge allowance)      # W the battery may take
push    = max(offer − bat, 0)                                  # what is still missing
target  = clamp(solar + grid + push − EMS grid bias, 0, capacity)
limit % = target / capacity × 100
```

Read it as **battery first**: `solar + grid` is just a way to compute the house load from the
energy balance, so the formula collapses to

```
PV allowed = house load + offer − bias
```

Three consequences are the whole design:

* **No measured export appears in the formula.** A Victron that is still ramping, a load
  switching off or a lagging meter cannot ratchet the array down — that was the 1.4.x failure
  where PV was cut although the battery could still take the energy.
* **The array is only ever cut when the battery cannot take the offer** — and that decision is
  measurement driven: see [the charge-allowance learning](Charge-Allowance).
* **`push` is clamped at ≥ 0**, so a low learned allowance can never ask the array for *less*
  than the battery is already taking (a latched-down estimate cannot starve the charge).

### The bias is subtracted, not added

Until 1.6.0 the sign was the other way round, so the loop held a *permanent export* of the bias
size and raising `EMS grid bias` made that export bigger. Subtracting it makes the steady state a
small **import**; raising the knob now makes the loop more conservative.

### Why increases are capped and decreases are not

* `EMS max step` limits how much the limit may **increase** per write, so the array cannot run
  ahead of an ESS that has not started charging yet.
* **Decreases are applied immediately** — less PV can never cause an export.
* A **drop from a fully open array** (the hand-over from the day-start phase, see §5) bypasses the
  settle time for the same reason.
* An export above 500 W also bypasses it.

## 3. The mode ladder

`sensor.ems_mode` is the state machine; every other consumer keys off it.

| Mode | Entered when | What happens |
| :--- | :--- | :--- |
| `OFF` | `EMS enabled` is off | nothing is written, the watchdog stands down |
| `STARTING` | less than `EMS start grace` since Home Assistant started | nothing is written — the sensors and the ESS need their time |
| `NIGHT` | sun below the horizon **and** less than 200 W PV | nothing is written; the loop still runs to learn |
| `DTU_BLIND` | no inverter limit entity is readable | nothing is written, `binary_sensor.ems_degraded` is on, a notification explains it |
| `GRID_BLIND` | no usable grid reading (both meters dead/stale) **or** no solar reading | fail-safe percentage (`EMS fail-safe limit`, 0 = off) |
| `NO_BATTERY` | no usable battery data, or the test switch is on | pure zero export — *the charge push term is dropped* |
| `FULL` | everything fresh | the formula above |

`binary_sensor.ems_degraded` is on **only** for the fail-safe modes: `DTU_BLIND`, `GRID_BLIND`,
`NO_BATTERY`. `FULL`, `NIGHT`, `STARTING` and `OFF` are normal and stay silent. Which grid meter
is in use is *not* a fault — it is reported in the `grid_fallback` attribute.

## 4. The control loop

`automation.opendtu_ems_loop` is event driven with a slow heartbeat:

1. **Triggers** — a grid crossing (±30 W band, held 5 s), a Home Assistant start, and a 15 s
   heartbeat for drift and for re-asserting a non-persistent limit.
2. **Release the day-start open phase** if there is something to throttle (§5).
3. **Snapshot** `sensor.ems_limit_target` — the value the write and the gate both use.
4. **Learn** the charge acceptance (measurement only, nothing is written): trim, reset, probe —
   see [Charge-Allowance](Charge-Allowance).
5. **Standby check** — in `NIGHT` the run stops here.
6. **Write gate** — write only if the percentage really changed (hysteresis), or the last write is
   older than 180 s (non-persistent limits expire), and after `EMS settle time`
   (the ESS ramp). An export > 500 W and the hand-over from the open phase bypass the settle time.
7. **`script.ems_apply`** writes one value to all mapped inverters in parallel.

The window between two writes must stay below 15 s for corrections to be prompt — keep
`EMS settle time` at 10–12 s.

## 5. Day start — the open phase

**New in 1.10.0.** At sunrise there is nothing to throttle yet, so the array is deliberately held
**wide open (100 %)** instead of being trimmed to "house load + charge need" (about 53 % with the
reference installation). The pack therefore charges as fast as the sun allows and no PV is thrown
away while the battery still has headroom.

| | |
| :--- | :--- |
| **Armed** | `automation.opendtu_ems_day_start` — at sunrise, when `sensor.ems_mode` leaves `NIGHT`, and when it leaves `STARTING` (a Home Assistant restart during the day). It arms only while PV is below the threshold, the battery still has room, nothing exports and the SoC stop is not reached. |
| **Held** | `input_boolean.ems_open_phase` is `on` **and** the mode is `FULL` **and** PV is below `EMS open until solar` (3500 W) **and** the battery is below its calculated maximum **and** no lasting export is in progress **and** the SoC stop is not reached. |
| **Released** | as soon as **any** of those stops being true — evaluated in the *same render* as the state, so the phase can never lag a write. The control loop then clears `input_boolean.ems_open_phase`, so the phase cannot re-enter at the next export; only a new day start arms it again. |
| **Off** | `EMS open until solar` = 0 disables the phase entirely (the EMS regulates from the first watt). |
| **Hand-over** | written immediately (no settle time), because a step *down* can never cause an export. |

### Why the export test is a counter, not a reading

The release on "export" uses `input_number.ems_export_ticks` — the loop's *sustained export*
counter, which is reset while the battery is still climbing (see the ramp guard in
[Charge-Allowance](Charge-Allowance)). Two consecutive ticks (~30 s) are required. A momentary
export — a load switching off, the ESS catching up — is exactly the transient that
`EMS export tolerance` (150 W) and `EMS export grace` (60 s) exist for, and it must not end the
morning phase.

While the phase is open, `sensor.ems_pv_delivery` reports 100 %: the commanded "100 %" does not
mean *"an inverter must deliver 4.7 kW now"*, it means *"nothing is being throttled"*. Without
that the watchdog would raise a false *"PV under-delivering"* notification every morning.

## 6. Inverter capacity and redistribution

`sensor.ems_inverter_capacity` counts only the inverters whose limit entity is readable; the
nameplate watts are in the package (1500 + 2×1600 W for the reference fleet — change them for a
different one). An inverter that is offline or not mapped simply drops out, and the remaining ones
are driven to a higher percentage for the same total.

If the remaining capacity is not enough, they run at 100 %, the grid imports the difference and
the watchdog raises *"PV capacity short"*.

Availability alone cannot see an inverter that is *reachable but delivering nothing* —
`sensor.ems_pv_delivery` compares commanded output (`% × capacity`) with what is really produced
and the watchdog reports *"PV under-delivering"* after three consecutive bad runs (~6 min) while
the grid imports. The ratio is forced to 100 % below 300 W expected output, so a passing cloud or
a low limit does not raise alarms.

## 7. The watchdog

`automation.opendtu_ems_watchdog` runs every two minutes and covers the cases the loop cannot
report about itself:

| Finding | Reaction |
| :--- | :--- |
| no limit written for more than 300 s (and the mode has been stable that long) | write `EMS fail-safe limit` to all inverters + a persistent notification |
| fewer than 3 inverters reachable, they already run at ~100 %, the grid still imports and PV is produced | *"PV capacity short"* notification |
| no inverter reachable at all | *"no inverter reachable"* notification (the loop writes nothing) |
| commanded output below 70 % and more than 800 W short for 3 runs | *"PV under-delivering"* notification — once per episode |

The fail-safe write refreshes the heartbeat, so the alarm is not repeated every cycle. `NIGHT`,
`STARTING` and `DTU_BLIND` are excluded from the staleness check, because the loop is *meant* to
be quiet in those.

## 8. What is *not* in here

* **The charge speed is not decided by the EMS.** The Victron charges at
  `min(DVCC max charge current, BMS CCL, ESS limits)`. Configure DVCC properly, then set
  `EMS max charge power` to `min(50 A, CCL) × pack voltage` — see [Reference](Reference).
* **The EMS cannot see the BMS charge current limit** directly, so it *learns* what the battery
  accepts instead: [Charge-Allowance](Charge-Allowance).
* **The persistent limit in OpenDTU is your backstop.** Software that is not running protects
  nothing.
