# Software Design Document (SDD)

> **Applies to:** opendtu-ems **1.9.0** · Home Assistant 2026.9+ · one file,
> 1626 lines, 91 Jinja templates
> **New in 1.9.0:** the dynamic charge power from the Victron DC bus, the ramp guard in the
> learning (`lrn_rising` / `input_number.ems_bat_prev`) and the expert dashboard —
> see [What it does and how it works](How-It-Works)
> **Concepts and rationale:** [Architecture Concept Document](Architecture-Concept-Document)
> **Picture book:** [Workflow Diagrams](Workflow-Diagrams)
> **Superseded design:** [Control law 1.4.x (archived)](Archive-1.4-Control-Law)

---

## 1. Delivered artifact and deployment model

| Property | Value |
| :--- | :--- |
| Artifact | `packages/opendtu_ems.yaml` — a single Home Assistant **package** |
| Deployment | copy to `<config>/packages/`, enable `packages:`, restart HA — or let HACS do it (see below) |
| Delivered by | since **v1.5.2** additionally `custom_components/opendtu_ems/`: a HACS *integration* that installs the package and the dashboard view, keeps them up to date (`.bak` on replace, newer/hand-edited files untouched) and reports the result in `sensor.ems_bundle`. It contains **no EMS logic** — the package stays the single implementation |
| Runtime dependencies | none beyond Home Assistant 2026.9+ and the *existing* integrations that provide the source sensors |
| Owned entities | 22 helpers, 6 sensors, 1 binary sensor, 2 scripts, 3 automations |
| External entities used | 3 inverter limit numbers, 1 solar power sensor, 1 SoC sensor, 1 battery power sensor, 2 grid meters, `sun.sun` |
| Persistence | nothing (the two learning memories are helpers, so they survive restarts) |
| Upgrade path | replace the file, restart; version-specific instructions in the changelog |

### Repository layout

```
packages/opendtu_ems.yaml      the whole runtime (sections 1-7 + NOTES A-L)
custom_components/opendtu_ems/ the HACS integration: delivers the file above
  bundle/                      the same two YAML files, shipped to install them
  bundle.py                    install rules (no HA imports, unit tested)
dashboards/ems-overview.yaml   example Lovelace view (not required at runtime)
docs/INSTALL.md                prerequisites, install (HACS or by hand), verification
docs/CONFIGURATION.md          modi, all helpers, arbitration, design decisions
docs/DASHBOARD.md              the view, the four HACS cards, adaptation
docs/TROUBLESHOOTING.md        symptoms → causes → fixes, HACS message, diagnostics
tests/validate_package.py      the package suite (no HA required)
tests/validate_integration.py  the integration suite (manifest, brand, install rules)
hacs.json                      HACS metadata (name, minimum HA version)
.github/workflows/validate.yml CI: run both suites on push
CHANGELOG.md                   one section per released version
```

### Package structure (deliberate order)

| Section | Content |
| :--- | :--- |
| 1 | **entity ids** — the only place with installation-specific names ("EDIT HERE ONLY") |
| 2 | helpers (switches, numbers, date/times) |
| 3 | the sensor chain (`template:` sensors + `binary_sensor`) |
| 4 | `script.ems_apply` (the actuator) and `script.ems_set_defaults` (the documented defaults) |
| 5 | `automation.opendtu_ems_loop` — the controller |
| 6 | `automation.opendtu_ems_watchdog` — supervision |
| 7 | `automation.opendtu_ems_boot` — the startup marker |
| NOTES | A–L: charge speed, backstop, what changed, fail-safe tests, visibility, meters, ramp, one inverter off, delivery check, DTU off, night/startup, the acceptance learning |

---

## 2. Runtime model

Home Assistant evaluates the file into plain entities. The **update order matters**: the
template chain is evaluated when any of its inputs changes, and each sensor depends on the
previous one.

```mermaid
flowchart LR
  src["Source sensors<br/>grid, solar, SoC, battery, sun"] --> grid["ems_grid_power"]
  src --> solar["solar/<br/>battery"]
  inv["Inverter limit entities"] --> cap["ems_inverter_capacity"]
  grid --> mode["ems_mode"]
  cap --> mode
  solar --> mode
  mode --> target["ems_limit_target"]
  grid --> target
  solar --> target
  helpers["Helpers<br/>(bias, allowance, …)"] --> target
  target --> loop["automation.opendtu_ems_loop"]
  cap --> loop
  inv --> loop
  loop --> learn["learning writes<br/>ems_charge_allowance, ems_export_ticks"]
  learn --> helpers
  loop --> script["script.ems_apply"]
  script --> inv
  watch["automation.opendtu_ems_watchdog"] --> script
  target --> dash["Lovelace dashboard"]
  mode --> dash
  house["ems_house_load"] --> dash
```

**Execution model**

* Template sensors are passive: they render when their inputs change (or on the loop's
  heartbeat, when the loop itself changes an input such as the learned allowance).
* The control loop is *event driven* (grid crossings) plus a 15 s heartbeat; a write only
  happens when the write gate passes.
* The watchdog is time driven (every 2 minutes) and re-asserts safety independently of the
  loop.
* No entity writes a value that the loop does not own: the loop is the only writer of the
  inverter limits, the watchdog writes only the fail-safe value.

---

## 3. Signal and data model

### 3.1 Conventions

| Signal | Convention | Unit | Notes |
| :--- | :--- | :--- | :--- |
| grid power | **positive = import**, negative = export | W | two meters, resolved into one value |
| solar power | AC production of the whole array | W | from OpenDTU |
| battery power | **positive = charging**, signed | W | from the BMS; must never be clamped |
| battery SoC | 0…100 | % | plausibility checked (0…100) |
| inverter limit | relative, 0…100 | % | drives every inverter of the fleet |
| capacity | sum of the ratings of *reachable* inverters | W | 1500 + 1600 + 1600 = 4700 W |
| target | relative limit to write | % | `sensor.ems_limit_target` |

### 3.2 Freshness and plausibility rules

| Input | Fresh | Plausible | If violated |
| :--- | :--- | :--- | :--- |
| primary grid meter | < 300 s since `last_updated` | numeric | fall back to the backup; if both fail → `GRID_BLIND` |
| backup grid meter | < 300 s | numeric | — |
| solar power | available | numeric | `GRID_BLIND` (the load cannot be computed) |
| battery power | < 120 s | numeric | `NO_BATTERY` |
| battery SoC | < 300 s | 0…100 | `NO_BATTERY` |
| inverter limit entity | available (`has_value`) | numeric ≥ 0 | excluded from the capacity; 0 active → `DTU_BLIND` |
| HA start time | — | timestamp > 0 | `STARTING` for `EMS start grace` seconds |

---

## 4. Component design

### 4.1 `sensor.ems_grid_power` — meter arbitration

```text
s_ok = has_value(primary)  and age(primary)  < 300 s
v_ok = has_value(backup)   and age(backup)   < 300 s
disagree = s_ok and v_ok and |primary - backup| > EMS meter tolerance
value = min(primary, backup) if disagree else (primary if s_ok else backup)
state = round(value)          availability = s_ok or v_ok
attr source = 'disagree' | 'shelly' | 'victron' | 'none'
attr shelly, victron = raw values (diagnostics)
```

*Rationale:* the smaller value is the one showing more export, so a lying meter can only make
the controller more careful, never cause an export. `source` makes the arbitration visible
(the dashboard and `binary_sensor.ems_degraded` use it).

### 4.2 `sensor.ems_mode` — the fail-soft ladder

Evaluated in a fixed order; the **first** match wins. The order encodes the safety priority
(unknown export state before comfort, actuator before calculation):

```text
OFF         if the kill switch is off
STARTING    if less than EMS start grace since HA start
NIGHT       if sun is below the horizon AND solar < 200 W
DTU_BLIND   if capacity == 0 (no inverter limit entity readable)
GRID_BLIND  if not grid_ok or not solar_ok
NO_BATTERY  if battery data unusable, or the test switch is on
FULL        otherwise
```

`STARTING` is derived from `input_datetime.ems_started_at` (written by the boot automation),
which is why it survives a restart of the *automation* and not only of HA.

### 4.3 `sensor.ems_inverter_capacity` — reachable capacity

```text
caps = { hm1500: 1500, hms1600_a: 1600, hms1600_b: 1600 }
state       = sum(ratings of entities with has_value)
attr active = count of those entities
attr current_pct = value currently set on the first reachable inverter
```

An inverter that is switched off (its limit entity becomes unavailable) is dropped, so the
remaining ones are driven to a **higher percentage** for the same total power. The delivered
alternative for DTUs that keep the entity available is documented in NOTES I (per-inverter
power sensors) — deliberately *not* implemented, because total power alone cannot distinguish
"dead inverter" from "clouds".

### 4.4 `sensor.ems_pv_delivery` — commanded vs. produced

```text
expected_w = target% / 100 * capacity
ratio      = 100 % if expected < 300 W          (low light / low limit guard)
           = 0 %   if capacity == 0             (DTU blind)
           = actual / expected * 100 otherwise
```

The ratio is a *hint*: with a low limit, "under-delivery" is normal. The watchdog therefore
requires several conditions at once before it notifies (§4.11).

### 4.5 `sensor.ems_house_load` — derived load

```text
available = grid_ok and solar_ok and battery_ok
state     = solar + grid - battery            (the load without a load sensor)
```

Used by the dashboard's home circle and as a sanity check: if this value looks odd, one of the
three measurements is wrong.

### 4.6 `sensor.ems_limit_target` — the control law

```text
clamp(x, lo, hi) = min(max(x, lo), hi)

if not input_boolean.ems_automatic:           target = clamp(EMS manual limit, 0, 100)
elif mode in [GRID_BLIND, OFF] or capacity == 0:
                                              target = EMS fail-safe limit
else:
    push = 0
    if mode == FULL:
        allowance = min(EMS max charge power, EMS charge allowance)   # learned
        stopped   = SoC >= EMS SoC stop charging AND battery < EMS export tolerance
        push      = 0 if stopped else max(allowance - battery, 0)
    watts  = clamp(solar + grid + push - bias, 0, capacity)
    target = watts / capacity * 100

# rate limiting: increases only, at most EMS max step per write
if current_pct >= 0 and target > current_pct:
    target = min(target, current_pct + EMS max step)
```

Published attributes: `mode`, `grid`, `solar`, `active`, `capacity`, `allowance`,
`charge_push`. The last two are the *explanation* of the target: how much charge power the
battery may take, and how much of the target is meant for charging.

> **Invariant:** the measured export does not appear anywhere in this formula. That is the
> core of [C1](Architecture-Concept-Document#c1-feed-forward-battery-first-control-law); see
> also the [archived 1.4 law](Archive-1.4-Control-Law).

### 4.7 `binary_sensor.ems_degraded`

```text
on  if mode not in [FULL, OFF, NIGHT, STARTING]
or  if mode == FULL and the grid value comes from the backup meter / the meters disagree
```

`NIGHT`, `STARTING` and `OFF` are *normal* states, so they must not raise a problem flag. The
meter source is only judged while the loop is really regulating (`FULL`): both meters going
stale at night used to raise a false alarm (fixed in 1.6.0).

### 4.8 `script.ems_apply` — the actuator

| Property | Value |
| :--- | :--- |
| Mode | `restart` (a newer call supersedes an older one) |
| Field | `pct` (number selector, 0…100, step 0.5) |
| Default | `states('sensor.ems_limit_target')` when called without `pct` |
| Sequence | ① write the **heartbeat** (`input_datetime.ems_last_apply`) → ② write all three inverters **in parallel** |
| Error handling | `continue_on_error: true` per inverter: one dead inverter must not block the other two |

The heartbeat is written **before** the values so a slow MQTT/DTU round trip can never look
like "the loop stopped writing" to the watchdog.

### 4.9 `automation.opendtu_ems_loop` — the controller

**Triggers**

| Trigger | Purpose |
| :--- | :--- |
| `homeassistant.start` | start regulating after a restart (subject to `STARTING`) |
| primary meter `below: -30` for 5 s | react to a real export without polling |
| primary meter `above: 60` for 5 s | react to import |
| backup meter `below: -30` / `above: 60` for 5 s | same, for the backup meter |
| `time_pattern: seconds: /15` | heartbeat: drift, re-assert the non-persistent limit, run the learning |

**Conditions** (block the whole run)

```text
input_boolean.ems_enabled is on
mode not in [STARTING, DTU_BLIND]
```

`NIGHT` is **not** filtered here — the learning must run at night (§4.10); the night *stop*
further below ends the run before any write.

**Actions, in order**

1. **Snapshot** `target_pct = states('sensor.ems_limit_target')`.
   Taken *before* the learning writes anything, so the gate, the log and the write all work on
   one consistent value instead of racing the template sensor's re-render.
2. **Learning** (§4.10) — reads measurements, writes at most two helpers.
3. **Night stop**: `if mode == NIGHT → stop` (no writes at night, nothing logged).
4. **Write gate**:
   ```text
   new       = target_pct | float(-1)
   cur       = current_pct of the reachable inverters
   refresh   = last write unknown, or older than 180 s      # non-persistent limits can expire
   emergency = grid < -500 W                                # a real export bypasses the settle time
   changed   = |cur - new| >= EMS hysteresis
   automatic = input_boolean.ems_automatic is on
   write     = new >= 0 and (not automatic or refresh or (changed and (idle >= settle or emergency)))
   ```
   `new >= 0` guards against a transient `unknown` target being written as 0 %.
5. **Verbose log** (only when `input_boolean.ems_verbose` is on) — one line with mode, grid
   (and its source), solar, SoC, battery, active inverters, capacity and the target.
6. **Call `script.ems_apply` with `pct: target_pct`.**

### 4.10 Charge acceptance learning (in the loop)

State: `input_number.ems_charge_allowance` (W, the offer) and
`input_number.ems_export_ticks` (consecutive ticks with an export).

```text
active      = manual override off AND mode in [FULL, NIGHT] AND battery + allowance readable
exporting   = grid < -EMS export tolerance
needed      = max(ceil(EMS export grace / 15 s), 1)        # ticks, not seconds
quiet       = now - charge_allowance.last_changed >= EMS charge re-probe
```

**Branch 1 — export while the battery refuses (only in `FULL`)**

```text
if active and FULL and exporting:
    if ticks + 1 >= needed and (allowance - battery) > tolerance:
        new = clamp(min(allowance, max(battery, allowance / 2)), 0, ...)   # ≤ 50 % cut per step
        log warning "CHARGE ALLOWANCE: …"
        charge_allowance = new
        export_ticks     = 0                    # the next grace starts fresh
    else:
        export_ticks = min(ticks + 1, 99)
else if active and not exporting and ticks > 0:
    export_ticks = 0
```

**Branch 2 — a new charge cycle (discharge)**

```text
if active and not exporting and battery < -tolerance and allowance < max_charge_power - 1:
    charge_allowance = EMS max charge power
```

**Branch 3 — upward probe**

```text
if active and not exporting and battery > -tolerance and allowance < max_charge_power - 1 and quiet:
    charge_allowance = min(EMS max charge power, max(allowance * 1.5, allowance + 100))
```

**Design notes**

* The grace is counted in **15 s ticks** (the loop heartbeat) because the loop is event
  driven: counting ticks keeps the deadline independent of a write gate that may swallow a run.
* The cut is bounded twice (≤ 50 % and never below the measured battery power) so a single
  bad reading cannot stop the charge.
* The trim is applied *after* the target snapshot, so the trimmed offer becomes effective on
  the next cycle (≤ 15 s later) — the alternative (reading the sensor again after the write)
  would race HA's async template update.
* The estimate is persisted in a helper, so an HA restart does not lose it; the discharge reset
  makes a stale value harmless.

```mermaid
stateDiagram-v2
  [*] --> FullOffer: EMS max charge power (default / after discharge)
  FullOffer --> Exporting: grid < -tolerance
  Exporting --> Exporting: tick + 1 (deadline not reached)
  Exporting --> FullOffer: export gone, ticks reset
  Exporting --> Trimmed: ticks >= grace AND allowance - battery > tolerance
  Trimmed --> Trimmed: another trim (≤ 50 % per step) while it keeps exporting
  Trimmed --> Probing: no export for EMS charge re-probe
  Probing --> Trimmed: probe refused (export again after the grace)
  Probing --> HigherOffer: probe absorbed (battery takes it)
  HigherOffer --> Probing: repeat until max charge power
  HigherOffer --> FullOffer: battery discharges (reset)
  Trimmed --> FullOffer: battery discharges (reset)
```

### 4.11 `automation.opendtu_ems_watchdog` — supervision

Triggers every 2 minutes and on HA start; blocked by the kill switch and by a manual override.

| Check | Condition | Action |
| :--- | :--- | :--- |
| **stale loop** | `last_apply > 0` and older than 300 s and mode stable for 300 s and mode not in `[STARTING, NIGHT, DTU_BLIND]` | log warning, notification `opendtu_ems_failsafe`, write the fail-safe limit |
| **capacity short** | 0 < active < 3 and the reachable ones already run ≥ 99.5 % and grid > 200 W and solar > 200 W | notification `opendtu_ems_capacity` |
| **no inverter** | mode is `DTU_BLIND` and the EMS is enabled | notification `opendtu_ems_dtu` |
| **under-delivery** | ratio < 70 % **and** gap > 800 W **and** expected > 500 W **and** solar > 200 W **and** grid > 0 W | `ems_delivery_short += 1` (else reset to 0); at exactly 3 → notification `opendtu_ems_delivery` |

The **mode-stability** requirement is what keeps the first run after `NIGHT → FULL` from
looking stale: the loop never writes at night, so the heartbeat can be hours old at sunrise.

The **counter** makes the delivery notification robust: a passing cloud resets it, a real
problem keeps it climbing, and the "exactly 3" test notifies once per episode.

### 4.12 `automation.opendtu_ems_boot` — startup marker and first-start defaults

On `homeassistant.start`: write `input_datetime.ems_started_at = now` and log one info line.
`STARTING` (and therefore "do not write yet") is derived from this timestamp, so the grace
period is honoured even if the automations are reloaded later.

On the **first** start after the installation (`ems_started_at` has never been written, so its
`timestamp` attribute is still 0) it also calls `script.ems_set_defaults` (§4.13) and warns with
a persistent notification while `EMS max charge power` is 0 W and PV is possible. Later starts
leave the helpers alone, so the operator's tuning and the learned charge allowance survive.

### 4.13 `script.ems_set_defaults` — the documented defaults

| Property | Value |
| :--- | :--- |
| Mode | `single` |
| Sequence | one `parallel:` block writing all 16 `input_number` helpers, then `input_boolean.turn_on` for `ems_automatic`, then an info log line |
| Called by | `automation.opendtu_ems_boot`, **once**, on the first start after the installation |
| Callable by hand | yes — Developer tools → Actions, or the *restore defaults* chip of the dashboard |
| Error handling | `continue_on_error: true` per helper: one missing helper must not stop the others |

**Why it exists.** Home Assistant creates an `input_number` that has no `initial` value at its
**minimum**, and it only restores a value that already exists (`async_get_last_state()`); a
helper that was just created has neither. Every tuning helper therefore started at 0 W / 0 s /
1 %, the offer `min(EMS max charge power, EMS charge allowance)` became 0 W, and the array only
ever covered the house load — the very *the sun is cut although the battery could take it*
symptom that 1.5.0 removed, on a fresh installation.

`initial` is deliberately **not** used: it overrides the restore, so it would also reset the
operator's tuning *and* the learned `EMS charge allowance` on **every** Home Assistant restart.
Seeding once, on the first start, keeps both properties: a fresh installation gets workable
values, and later restarts change nothing.

---

## 5. Algorithms (summary)

### 5.1 Control cycle

```mermaid
sequenceDiagram
  autonumber
  participant HA as Home Assistant
  participant L as opendtu_ems_loop
  participant S as Sensor chain
  participant G as Learnings
  participant A as script.ems_apply
  participant I as Inverters (OpenDTU)

  HA->>L: trigger (crossing / 15 s heartbeat)
  L->>L: conditions: enabled? mode not STARTING/DTU_BLIND?
  L->>S: read ems_limit_target
  S-->>L: target % (+ allowance, charge_push)
  L->>G: learning branches (FULL or NIGHT)
  G-->>L: charge_allowance / export_ticks (maybe unchanged)
  alt mode == NIGHT
    L-->>HA: stop (no writes at night)
  else write gate passes
    L->>A: pct = snapshot
    A->>A: heartbeat write (ems_last_apply)
    par three inverters in parallel
      A->>I: number.set_value(pct)
    end
  end
```

### 5.2 Learning cycle

```mermaid
sequenceDiagram
  autonumber
  participant L as Control loop
  participant M as Grid meter
  participant B as Battery (BMS)
  participant H as ems_charge_allowance

  L->>M: grid < -tolerance ?
  M-->>L: yes, for n ticks
  L->>B: battery power
  B-->>L: far below the offer
  Note over L: ticks >= grace AND offer - battery > tolerance
  L->>H: cut the offer (≤ 50 %, never below what it takes) and reset the ticks
  Note over L,H: the array now works at the real acceptance - no standing export
  L->>M: no export for EMS charge re-probe ?
  M-->>L: yes
  L->>H: probe upwards (×1.5, capped at EMS max charge power)
  Note over L,B: if the battery takes it, the offer grows. If not, the next grace trims it again
```

---

## 6. Invariants and safety properties

| # | Invariant | Enforced by |
| :--- | :--- | :--- |
| I1 | A written limit is always in `0 … 100 %` | the percentage is computed from a watt target clamped to `[0, capacity]`, then rate limited |
| I2 | The measured export is never an input of the target | §4.6 (no `grid` in the charge push path) |
| I3 | Nothing is written while the export state is unknown | `GRID_BLIND` → fail-safe, `DTU_BLIND`/`STARTING` → no run |
| I4 | Nothing is written at night | explicit `stop` action in the loop |
| I5 | Nothing is written when the kill switch is off | first condition of the loop, watchdog and boot |
| I6 | The offer never exceeds `EMS max charge power` | `min()` in the target and in every learning write |
| I7 | The SoC can only *stop* the offer, never reduce it partially, and only when the battery is measurably idle | `stopped = SoC >= EMS SoC stop charging AND battery < tolerance` |
| I8 | A missing input never increases production | `NO_BATTERY` → push = 0; `GRID_BLIND` → fail-safe |
| I9 | One dead inverter never blocks the others | parallel writes with `continue_on_error` |
| I10 | An expired heartbeat is treated as a fault, not as fine | watchdog stale check + fail-safe write |
| I11 | The learned estimate cannot permanently starve the battery | discharge reset + upward probe |
| I12 | A transient `unknown` target is never written as 0 % | `new >= 0` in the write gate |

---

## 7. Data dictionary (helpers)

| Helper | Type | Default | Range | Written by | Effect |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ems_enabled` | bool | on | — | operator | master switch; off = no writes at all |
| `ems_automatic` | bool | on | — | operator | automatic mode; off = manual override (fixed percentage, frozen learning, watchdog down) |
| `ems_simulate_battery_loss` | bool | off | — | operator | forces `NO_BATTERY` (tests the fail-safe) |
| `ems_verbose` | bool | off | — | operator | one diagnostic log line per write |
| `ems_manual_pct` | num | 0 | 0…100 | operator | the limit written while `ems_automatic` is off; ignored while it is on |
| `ems_grid_bias` | num | 20 | 0…200 W | operator | the import target, **subtracted** from the target (1.6.0) |
| `ems_hysteresis_pct` | num | 2 | 0…10 | operator | minimum change before a write |
| `ems_max_charge_power` | num | 2500 | 0…6000 W | operator | the offer's upper bound (DVCC × voltage) |
| `ems_soc_stop` | num | 100 | 80…100 | operator | SoC above which the offer stops (corroborated) |
| `ems_charge_allowance` | num | 2500 | 0…6000 W | **loop** | the learned offer |
| `ems_export_tolerance` | num | 150 | 0…1000 W | operator | export that counts as "the battery refuses" |
| `ems_export_grace` | num | 60 | 0…600 s | operator | how long such an export may last |
| `ems_export_ticks` | num | 0 | 0…99 | **loop** | consecutive 15 s ticks with an export |
| `ems_reprobe_seconds` | num | 900 | 60…3600 s | operator | quiet time before probing the offer upwards |
| `ems_failsafe_pct` | num | 0 | 0…100 | operator | written in `GRID_BLIND` and by the watchdog |
| `ems_meter_tolerance` | num | 100 | 0…1000 W | operator | allowed difference between the two meters |
| `ems_settle_seconds` | num | 12 | 0…120 s | operator | minimum time between writes |
| `ems_max_step_pct` | num | 10 | 1…100 | operator | maximum increase per write |
| `ems_delivery_short` | num | 0 | 0…9 | **watchdog** | consecutive short deliveries |
| `ems_start_grace` | num | 120 | 0…900 s | operator | `STARTING` duration after an HA start |
| `ems_last_apply` | datetime | — | — | **script** | heartbeat of the last write |
| `ems_started_at` | datetime | — | — | **boot** | HA start time |

---

> **Where the "Default" column comes from.** None of these helpers has an `initial` value in the
> package, so Home Assistant creates each one at its *minimum* and only restores a value that
> already exists. The defaults above are what `script.ems_set_defaults` writes **once**, on the
> first start after the installation (§4.13); a helper that was already set by the operator is
> never touched again.

## 8. Notifications

| `notification_id` | Raised by | Meaning |
| :--- | :--- | :--- |
| `opendtu_ems_failsafe` | watchdog | the loop stopped writing; the fail-safe limit was applied |
| `opendtu_ems_capacity` | watchdog | fewer than 3 inverters reachable, the rest at 100 %, grid still importing |
| `opendtu_ems_dtu` | watchdog | no inverter limit entity readable (DTU off / MQTT down / ids changed) |
| `opendtu_ems_delivery` | watchdog | commanded output far below the command for ~6 minutes while the grid imports |

All use a fixed `notification_id`, so they update in place instead of piling up.

## 9. Observability checklist

| Question | Entity / attribute |
| :--- | :--- |
| What is it doing? | `sensor.ems_mode`, `sensor.ems_limit_target` |
| Why? | attributes `allowance` and `charge_push`; `input_number.ems_charge_allowance` |
| Is the grid safe? | `sensor.ems_grid_power` (+ `source`), `binary_sensor.ems_degraded` |
| Is the array delivering? | `sensor.ems_pv_delivery` (+ `expected_w`, `actual_w`) |
| How many inverters answer? | attribute `active`, `current_pct` of `sensor.ems_inverter_capacity` |
| Is the learning active? | `input_number.ems_export_ticks`, the `CHARGE ALLOWANCE` log line |
| When did it last write? | `input_datetime.ems_last_apply` (history = write frequency) |
| What is the load? | `sensor.ems_house_load` (sanity check of the three measurements) |

---

## 10. Test and CI design

`tests/validate_package.py` is a static + behavioural suite that needs **no Home Assistant**:
it parses the YAML, renders every Jinja template in a sandbox with Home Assistant's functions
(`states`, `has_value`, `state_attr`, `expand`, `now`, `is_state`, `namespace`) and executes
the sensor chain against scenario tables.

| Section | What it verifies |
| :--- | :--- |
| structure | required domains present; every top-level key is a config domain (catches the wrong `packages:` include); automation entity ids match the alias slugs; the dashboard uses only known cards and only entities the package creates; the header version has a changelog section |
| Jinja syntax | all 76 templates parse |
| consistency | the inverters written by the script == the capacity map |
| control scenarios | **30** cases: normal, export with battery headroom, battery at its allowance, allowance-capped offer, discharging battery, SoC stop idle vs. charging, both meters (dead/frozen/disagreeing), battery data loss, redistribution, DTU off, night, startup grace, slew and settle behaviour |
| charge allowance learning | **31** checks: grace → ticks, tick counting/capping, trim criteria and step size, discharge reset, probe conditions/value/cap, night stop |
| house load | 4 cases (normal, exporting, discharging, battery sensor gone) |
| delivery check | 6 cases incl. expected watts and the notification condition |
| delivery counter | counter persistence and the "notify exactly once" rule |
| OpenDTU unreachable | `DTU_BLIND` notifies, does not write; `FULL`/`NO_BATTERY` write |
| standby states | `STARTING` and `NIGHT` do not write and do not alarm |
| documentation links | all 41 relative links and heading anchors resolve |

Known gap: the suite cannot verify Home Assistant's *runtime* behaviour (scheduler ordering,
service calls, MQTT latency). Those are covered by the manual fail-safe tests in
[INSTALL §7](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md#7-fail-safe-tests).

Run locally:

```powershell
$env:PYTHONPATH = "$env:TEMP\ha-ems-libs"     # pip install pyyaml jinja2 --target
python tests/validate_package.py
```

## 11. Release process

1. change the package and/or docs
2. add a `CHANGELOG.md` section for the new version (**CI enforces** that the version in the
   package header has one)
3. run the suite locally (the CI runs it on every push anyway)
4. bump the version comment in the package header
5. commit, tag `vX.Y.Z`, publish a GitHub **release** (not just a tag)
6. version policy: `MAJOR` = breaking for operators (entity ids, modes, control law),
   `MINOR` = new behaviour/entities, `PATCH` = fixes and documentation

## 12. Traceability

| Goal ([ACD §2](Architecture-Concept-Document#2-goals-and-non-goals)) | Concepts | Components | Tests |
| :--- | :--- | :--- | :--- |
| G1 battery first | C1, C2 | `ems_limit_target`, learning branches | control scenarios (export with headroom, allowance-capped), learning checks |
| G2 never export | C3, C4 | bias, arbitration §4.1, fail-safe, `script.ems_apply` | grid scenarios, `GRID_BLIND`, slew/settle, counter checks |
| G3 resilience | C4, C5 | mode ladder §4.2, capacity §4.3, watchdog §4.11 | DTU/battery/meter scenarios, standby, stale-mode guard |
| G4 no standing export | C2 | learning branches 1–3 | trim/probe checks, "battery at allowance" scenario |
| G5 transparency | C6 | attributes `allowance`/`charge_push`, verbose log, docs | link checks, dashboard reference checks |
| G6 zero maintenance | AD-1, AD-12 | single file, CI suite | whole suite + CI workflow |

## 13. Known limitations

* the acceptance observer learns from *total* power flows; it cannot tell "BMS limiting" from
  "one inverter delivering less" (the delivery check reports the latter as a possibility)
* the delivery metric compares against the command, which is an upper bound — with a low sun
  the ratio is low by design (guarded by 5 conditions before notifying)
* percentage↔watt rounding can command less than an inverter's start threshold
* an OpenDTU that keeps limit entities available for offline inverters is not detected
  (documented upgrade: per-inverter power sensors, NOTES I)
* the absolute limit variant is not supported (it lags too much)
