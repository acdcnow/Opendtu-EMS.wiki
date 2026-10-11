# What it does and how it works

> **Applies to:** opendtu-ems **1.9.x** · Home Assistant 2026.9+ · status: current line
> **Deeper reading:** [Architecture Concept Document](Architecture-Concept-Document) (the *why*),
> [Software Design Document](Software-Design-Document) (the exact formulas and invariants),
> [Workflow Diagrams](Workflow-Diagrams) (every flow as a picture)

This page is the one-page answer to *"what is this and how does it work?"*. It is the page to
read before you install, and the page to come back to when you tune something.

---

## 1. In one paragraph

`opendtu-ems` is a single Home Assistant **YAML package** that regulates Hoymiles micro-inverters
driven by **OpenDTU** so that the house is supplied from the **battery first** and the grid is
**never exported to**. It measures grid, solar and battery, computes the percentage the inverters
may run at, and writes it. Everything else — the learning, the fail-safes, the watchdog — exists
to make that one number safe.

## 2. What it does

| Situation | What the package does |
| :--- | :--- |
| Sun available, battery can take power | The array runs at `house load + allowed charge power`. Every watt the battery can take is offered to it, the grid stays at a small **import** (+20 W) |
| A load switches off, a Victron ramps | Nothing is cut. A momentary export is inside the tolerance band and is ignored |
| The battery really takes less than offered | After `EMS export grace` the loop learns the real acceptance (`EMS charge allowance`) and works at that level, so the export stops without starving the charge |
| The battery was only ramping | **Since 1.9.0:** the cut additionally requires that the charge power has *stopped rising*. An export during a ramp restarts the grace instead of trimming |
| Battery full | The charge push is dropped, PV covers the house load only. The stop counts only while the battery is measurably not charging |
| Battery discharging | The discharge counts as load, so the array covers it. The learned allowance is reset for the next charge cycle |
| One inverter offline | Its capacity share is redistributed to the remaining inverters (up to 100 % each) |
| OpenDTU off, MQTT down | `DTU_BLIND`: nothing is written, one notification, and the loop resumes by itself |
| Grid meter lost | The backup meter takes over; only when **both** are gone does the fail-safe limit apply |
| Night, or HA just started | `NIGHT` / `STARTING`: nothing is written, nothing alarms |
| The loop stopped writing | The watchdog re-asserts a fail-safe limit and notifies |

## 3. What it needs

| Role | Reference installation | Requirement |
| :--- | :--- | :--- |
| Micro-inverters | HM-1500 + 2 × HMS-1600 (4700 W) | a `number.<inverter>_limit_nonpersistent_relative` entity per inverter |
| DTU | OpenDTU (OpenDTU-OnBattery works too, DPL off) | MQTT/HA integration up |
| Grid meter (primary) | Shelly 3EM Pro | sign convention `+ = import` |
| Grid meter (backup) | Victron smart meter | same metering point, same sign |
| Battery | Seplos 14.6 kWh, 50 A DVCC | SoC **and a signed** power sensor (`+ = charging`) |
| Charger | Victron GX with DVCC | the ESS decides the charge current — the package only decides how much PV is allowed |

Adapting the entity ids is the only mandatory edit, in **section 1** of
[`packages/opendtu_ems.yaml`](https://github.com/acdcnow/opendtu-ems/blob/main/packages/opendtu_ems.yaml).
Steps: [INSTALL](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md).

---

## 4. How the control works

### 4.1 The measurements

Everything is derived from four numbers the package reads — no load sensor is needed:

```
house load   = solar + grid - battery charge power
```

* `solar` — the sum of the reachable inverters' output
* `grid` — the resolved meter value (primary, else backup, else the more conservative one)
* `battery charge power` — `DC bus voltage × SIGNED battery current` (Victron DC bus), or the
  Seplos BMS power as fallback. **Positive = charging, negative = discharging**

Because the battery value is *signed*, a discharge increases the target instead of being clamped
away, and a negative value is never mistaken for a charge limit.

### 4.2 The target

With `grid` positive = import and `battery` positive = charging, the balance at the metering
point is `grid + solar = load + battery_charge`. Solving it for the array gives the whole control
law:

```
charge power = battery voltage x SIGNED battery current
charge limit = min(battery voltage x EMS max charge current, EMS max charge power)
allowance    = min(charge limit, EMS charge allowance)      <- learned
target W     = house load + max(allowance, charge power) - EMS grid bias
limit %      = target W / reachable inverter capacity x 100
```

Two properties are worth noticing:

* **The measured export is not in the formula.** A Victron that is still ramping is therefore not
  read as "too much PV" — the array is only reduced when the *battery* proves it cannot use the
  power, which is what the learning below establishes.
* **`bias` is subtracted**, so the steady state is a small grid **import**, not a small export.

If the battery takes *more* than the allowance (DVCC opened up, or the allowance was learned down
earlier) the array follows the battery through `max(allowance, charge power)`.

### 4.3 The learning — and the 1.9.0 ramp guard

`EMS charge allowance` starts at `EMS max charge power` and is the *second* cap on the offer. The
loop decides between three branches every run:

```mermaid
flowchart TD
  Start["allowance = EMS max charge power<br/>(on discharge and at the first start)"] --> Exp{"export > EMS export tolerance<br/>for longer than EMS export grace?"}
  Exp -- no --> Quiet{"grid quiet longer than<br/>EMS charge re-probe?"}
  Quiet -- yes --> Probe["probe: allowance x1.5, capped at the charge limit"]
  Quiet -- no --> Dis{"battery discharging?"}
  Dis -- yes --> Reset["reset: allowance = charge limit"]
  Dis -- no --> Exp
  Exp -- "yes, battery takes less than offered,<br/>charge power has STOPPED RISING,<br/>and ticks >= grace" --> Trim["trim: allowance =<br/>min(offer, max(battery, offer/2))"]
  Exp -- "yes, but the charge power is still rising" --> Ramp["ramp: restart the grace,<br/>do not trim (1.9.0)"]
  Trim --> Exp
  Ramp --> Exp
  Exp -- "yes, grace not reached yet" --> Tick["ticks + 1"]
  Tick --> Exp
```

**Why the ramp guard is the point of 1.9.0.** A Victron ESS takes seconds to minutes to climb from
0 A to its charge current limit. During that climb the battery *always* takes less than it was
offered — which looks exactly like a refusal. Before 1.9.0 that export trimmed the allowance,
the allowance was then latched below the battery's real acceptance, and the array stayed cut while
the battery was nowhere near its limit: *"the solar power is set down even when the battery is not
charging to the limit"*. The guard (`lrn_rising`, fed by the internal helper
`input_number.ems_bat_prev`) makes the trim conditional on the charge power having settled, so an
export during a ramp only restarts the grace. `tests/simulate_day.py` reproduces the old
behaviour and asserts the new one.

> A "floor" such as `allowance = max(allowance, battery)` in the target is a provable no-op
> (`max(max(a,b) - b, 0) == max(a - b, 0)`) — the guard belongs where it is, in the learning.

### 4.4 The write gate

Writing more often than the hardware can follow creates nothing but export transients. Every run
therefore passes a gate before `script.ems_apply` is called:

| Gate | Rule |
| :--- | :--- |
| Mode | never write in `STARTING`, `NIGHT`, `DTU_BLIND` or `OFF` |
| Heartbeat | every write refreshes `input_datetime.ems_last_apply`; the limit is re-asserted after `180 s` even without a change (Hoymiles firmware 2.0.4 drops back to 100 % after ~4 min) |
| Hysteresis | the new percentage must differ by `EMS hysteresis` (2 %) from the last one |
| Settle | at least `EMS settle time` (12 s) since the last write — unless the export exceeds 500 W |
| Step | an **increase** is limited to `EMS max step` (10 %) per write; a decrease is immediate |

### 4.5 The mode ladder

The evaluation order *is* the safety priority: an unknown export state before comfort data, and
the actuator (are the inverters reachable?) before any calculation.

```mermaid
flowchart TD
  A{"enabled?"} -- no --> OFF["OFF<br/>no writes"]
  A -- yes --> B{"< EMS start grace<br/>since HA start?"}
  B -- yes --> STARTING["STARTING<br/>no writes"]
  B -- no --> C{"sun below horizon<br/>AND solar < 200 W?"}
  C -- yes --> NIGHT["NIGHT<br/>no writes"]
  C -- no --> D{"any inverter<br/>reachable?"}
  D -- no --> DTU["DTU_BLIND<br/>no writes + notification"]
  D -- yes --> E{"usable grid reading<br/>AND solar reading?"}
  E -- no --> GRID["GRID_BLIND<br/>fail-safe limit"]
  E -- yes --> F{"battery data fresh<br/>and plausible?"}
  F -- no --> NOBAT["NO_BATTERY<br/>load - bias, zero export"]
  F -- yes --> FULL["FULL<br/>load + allowance - bias"]
```

`binary_sensor.ems_degraded` is **on** only for the three fail-safe modes `DTU_BLIND`,
`GRID_BLIND` and `NO_BATTERY`. `NIGHT` and `STARTING` are normal states and stay silent — as does
a fallback to the backup meter or a disagreement between the two meters, which is reported in the
`grid_source` / `grid_fallback` attributes instead.

### 4.6 The watchdog

A second automation runs every 2 minutes and covers what the loop itself cannot report:

| Check | Reaction |
| :--- | :--- |
| no write for 300 s, in a mode that should write | fail-safe limit + *fail-safe active* notification |
| `active < 3` inverters, all reachable ones at 100 %, grid still importing | *PV capacity short* notification |
| mode `DTU_BLIND` | *no inverter reachable* notification |
| delivery below 70 % and more than 800 W short for ~6 minutes | *PV under-delivering* notification at exactly 3 consecutive runs |

Notifications are shown to **every** Home Assistant user; there is no per-user targeting. The
watchdog stands down while `EMS automatic mode` is off, so it never fights your manual value.

---

## 5. The entities it creates

| Entity | What it tells you |
| :--- | :--- |
| `sensor.ems_mode` | the ladder state — `FULL`, `STARTING`, `NIGHT`, `DTU_BLIND`, `GRID_BLIND`, `NO_BATTERY`, `OFF` |
| `sensor.ems_limit_target` | the percentage to write, with `allowance`, `charge_push`, `mode`, `grid`, `solar`, `active`, `capacity` |
| `sensor.ems_grid_power` | resolved grid power and which meter it came from (`source`: `shelly` / `victron` / `disagree` / `none`) |
| `sensor.ems_house_load` | house consumption in W, derived without a load sensor |
| `sensor.ems_battery_charge_power` | battery power in W from the Victron DC bus (Seplos as fallback), signed |
| `sensor.ems_charge_power_limit` | the dynamic charge power limit in W |
| `sensor.ems_inverter_capacity` | reachable capacity in W and how many inverters answer (`active`) |
| `sensor.ems_pv_delivery` | produced vs. commanded output in % |
| `binary_sensor.ems_degraded` | on for the fail-safe modes only; `grid_source` and `grid_fallback` show the meter in use |
| `script.ems_apply` / `script.ems_set_defaults` | the single actuator / restore the documented defaults |
| `automation.opendtu_ems_loop` / `_watchdog` / `_boot` | control loop, supervision, start-time recording |

Plus **25 helpers** (5 switches, 18 numbers, 2 date/times). The HACS integration adds
`sensor.ems_bundle` (installed version, last action, `restart_required`, `update_available`).
Every helper is described in
[CONFIGURATION](https://github.com/acdcnow/opendtu-ems/blob/main/docs/CONFIGURATION.md) and in the
[README](https://github.com/acdcnow/opendtu-ems#settings-what-every-value-does).

## 6. Tuning in five minutes

1. **Leave everything alone first.** On a fresh install `automation.opendtu_ems_boot` seeds the
   documented defaults once (`script.ems_set_defaults`); every scenario in CI is checked against
   them.
2. **Watch three numbers while the sun is up:** `sensor.ems_mode` = `FULL`,
   `sensor.ems_grid_power` a few watts **positive**, `input_number.ems_export_ticks` = 0.
3. **Using too little of the array?** Raise `EMS max charge power` and/or
   `EMS max charge current`, but only up to what DVCC and the BMS allow. If the allowance then
   stays below the maximum, the battery is the bottleneck, not the EMS.
4. **Exporting for a moment?** Raise `EMS export tolerance` (meter noise) or `EMS export grace`
   (give the ESS more time to ramp). Do not set the tolerance to 0.
5. **Everything back to the start:** run the action `script.ems_set_defaults`.

Guided tuning, with the meaning of every value and what changes when you raise or lower it:
[CONFIGURATION](https://github.com/acdcnow/opendtu-ems/blob/main/docs/CONFIGURATION.md).

## 7. Where to read more

| Page | Contents |
| :--- | :--- |
| [Architecture Concept Document](Architecture-Concept-Document) | goals and non-goals, system context, the six concepts, decisions with rationale, risks, roadmap |
| [Software Design Document](Software-Design-Document) | entity inventory, exact formulas, the learning algorithm, invariants, sequences, test design, traceability |
| [Workflow Diagrams](Workflow-Diagrams) | the GitDiagram repository map and all runtime flows |
| [Changelog](https://github.com/acdcnow/opendtu-ems/blob/main/CHANGELOG.md) | what changed in the current line |
| [Changelog archive](Changelog-Archive) | the release notes of 1.8.0 and older |
| [Control law 1.4.x (archived)](Archive-1.4-Control-Law) | the superseded export-feedback design and why it starved the battery |
