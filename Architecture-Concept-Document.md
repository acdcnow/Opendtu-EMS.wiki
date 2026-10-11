# Architecture Concept Document (ACD)

> **Applies to:** opendtu-ems **1.9.x** · Home Assistant 2026.9+ · status: current line
> **One-page story:** [What it does and how it works](How-It-Works)
> **Supersedes:** the export-feedback control law of ≤ 1.4.0 —
> see [Control law 1.4.x (archived)](Archive-1.4-Control-Law)
> **Companion documents:** [Software Design Document](Software-Design-Document) (the *how*),
> [Workflow Diagrams](Workflow-Diagrams) (the flows)

---

## 1. Purpose and scope

This document describes the **concepts** behind opendtu-ems: what the system is for, which
forces shape it, which design decisions follow from that, and which trade-offs were accepted.
It deliberately contains no implementation detail — the exact formulas, entity ids and
thresholds live in the [SDD](Software-Design-Document).

**In scope**

* a Home Assistant **package** (one YAML file) that limits three micro-inverters so that a
  house with a Victron ESS and a Seplos battery charges the battery as fast as possible and
  never exports to the grid
* the failure modes of that plant (meter loss, DTU loss, battery data loss, HA restart) and
  the degraded behaviour in each case
* the reasoning for the control law, the learning observer and the SoC handling

**Out of scope**

* the ESS charging logic itself — DVCC / BMS CCL / the Victron decide the charge current
* grid-charging schedules, tariffs, forecasting, load shifting
* per-inverter MPPT behaviour and per-panel optimisation
* the Lovelace dashboard as a product (it ships as an example view)

**Audience:** the operator of such a plant (for the *why*), and developers extending the
package (for the constraints they must not break).

---

## 2. Goals and non-goals

| Id | Goal | How it is met (concept) |
| :--- | :--- | :--- |
| **G1** | **Battery first** — never withhold PV while the battery can still take it | the limit is derived from *what the battery can consume*, never from a momentary export ([C1](#c1-feed-forward-battery-first-control-law)) |
| **G2** | **Never export** — not even during a fault | small import bias, conservative meter arbitration, fail-safe limit, hardware backstop ([C4](#c4-fail-soft-ladder-never-export-first)) |
| **G3** | **Resilience** — one dead sensor must not stop the system, and no failure may cause an export | degraded modes + watchdog ([C4](#c4-fail-soft-ladder-never-export-first)) |
| **G4** | **No standing export while the battery is limited** | the acceptance observer cuts the *offer* instead of the *export* ([C2](#c2-charge-acceptance-observer)) |
| **G5** | **Transparency** — the operator can see and tune every decision | the package's own sensors expose mode, target, allowance and delivery; all thresholds are helpers |
| **G6** | **Zero maintenance** — nothing to run, nothing to update | a package, no custom integration, no external service, CI-verified on every push |

| Id | Non-goal | Why |
| :--- | :--- | :--- |
| **NG1** | controlling the battery charge current | the ESS owns that; duplicating it would fight DVCC and the BMS |
| **NG2** | importing from the grid to charge | the package only sets the *array's* ceiling; it never raises consumption |
| **NG3** | a HACS-installable component | HACS has no type for packages; the file copy is the deployment model |
| **NG4** | replacing OpenDTU-OnBattery's Dynamic Power Limiter | the DPL runs in firmware and expects exclusive control — never both at once |
| **NG5** | minute-accurate energy accounting | the grid meter is the source of truth for the HA Energy dashboard; this system only *steers* |

---

## 3. System context

```mermaid
flowchart LR
  subgraph plant["Plant"]
    grid["Utility grid"]
    sab["House loads"]
    pv["Micro-inverters<br/>HM-1500 + 2x HMS-1600<br/>4700 W"]
    ess["Victron ESS / MultiPlus<br/>DVCC, charge current limit"]
    bat["Seplos battery<br/>14.6 kWh, BMS CCL"]
  end

  subgraph meters["Metering"]
    shelly["Shelly 3EM Pro<br/>PRIMARY grid meter"]
    vsm["Victron smart meter<br/>BACKUP grid meter"]
  end

  subgraph ha["Home Assistant 2026.9+"]
    pkg["opendtu_ems package<br/>helpers, sensors, script, 3 automations"]
    opendtu["OpenDTU integration<br/>limit_nonpersistent_relative"]
    bms["Battery integration<br/>SoC + signed power"]
  end

  grid --- meters
  meters -->|"grid W (+ = import)"| pkg
  pv -->|"PV W"| pkg
  bms -->|"SoC, battery W (+ = charging)"| pkg
  pkg -->|"limit %"| opendtu
  opendtu -->|"AC limit, non-persistent"| pv
  pv --> sab
  pv --> ess
  ess <--> bat
  ess --- sab
```

**Actors and boundaries**

* **Home Assistant** is the only controller. The package contains no Python and no external
  service; if HA is down, the fallback is the inverters' **persistent** limit
  ([AD-8](#ad-8-keep-a-hardware-backstop-the-persistent-limit)).
* **OpenDTU** is the actuator: the package writes a percentage, OpenDTU enforces it on each
  inverter. The actuator cannot *create* energy — a limit is an upper bound, never a demand.
* **The Victron ESS** is the battery actuator. It charges with whatever surplus is available,
  limited by DVCC and the BMS CCL. The package can only decide *how much headroom* the array
  gets; it cannot make the charger charge.
* **The grid meters** are the only trustworthy reference for "is energy flowing the wrong
  way". Two of them exist so that a single dead meter cannot blind the controller.

---

## 4. Operating environment and assumptions

| Assumption | Value in the reference plant | Consequence if wrong |
| :--- | :--- | :--- |
| Array | 1500 W + 2 × 1600 W on one DTU | capacity map in the package must match, otherwise percentages are wrong |
| Relative limits available | `number.*_limit_nonpersistent_relative` | the absolute variant lags up to ~4 min and would break the loop |
| Battery | 14.6 kWh, **50 A** DVCC ≈ 2500 W at ~50 V | a wrong `EMS max charge power` only changes the *offer*, not the truth |
| Battery power sensor | **signed**, `+ = charging` | with an inverted sign the loop would drive the array up and export |
| Grid sign | `+ = import` | inverting it turns "never export" into "always export" |
| Metering point | both meters measure the same point | a backup upstream of the Multi would not see loads behind it |
| Actuator latency | limit changes are reported immediately | a lagging actuator turns corrections into oscillation |
| ESS latency | seconds to minutes to change the charge current | the ramp must be tolerated, not fought ([C3](#c3-the-ramp-is-tolerated-with-a-deadline)) |

---

## 5. The control concept

### 5.1 The physics

With `grid` positive = import and `battery` positive = charging, the balance at the metering
point is:

```
grid + solar = load + battery_charge
```

Two consequences shape the whole design:

1. **The house load can be measured without a load sensor:**
   `load = solar + grid − battery`.
2. **The array's ceiling should be "what the house and the battery can consume":**
   `target = load + allowed charge power - bias`.

Substituting the balance gives the law actually implemented:

```
target_PV = solar + grid + (allowance − battery_power) - bias
          = load + allowance - bias          (identical, by construction)
```

> The bias is **subtracted** (since 1.6.0): the loop aims at `EMS grid bias` watts of grid
> **import**, so the array stops `bias` watts short of `load + allowance`. Until 1.6.0 the sign
> was the other way round, which made the loop hold a permanent export of the same size.

### 5.2 Why the measured export must not appear in the law

A feedback term on the export ("if the grid exports, reduce the array") looks obvious and is
**the mistake that 1.4.x made**. The export is not a measure of "too much PV"; it is a measure
of "more energy is being produced right now than is being consumed right now", and *right now*
is dominated by transients the controller must not act on:

* the ESS needs seconds to minutes to raise its charge current, so during the ramp the surplus
  is genuinely exported although the battery will take it;
* a load switching off creates an export in one cycle;
* the PV and grid measurements are not taken at the same instant.

Reacting to those transients with an immediate cut produces a **ratchet**: the array is cut to
"the charge power the battery is already taking", the battery then has nothing new to grow
into, and the charge power freezes at whatever level it had reached. The plant looks like "the
sun is wasted while the battery is half empty".

The design therefore separates two questions:

| Question | Answered by | Mechanism |
| :--- | :--- | :--- |
| *How much may the array produce?* | feed-forward from the measured load and the allowed charge power | [C1](#c1-feed-forward-battery-first-control-law) |
| *How much can the battery really take?* | observation of the export over a grace period | [C2](#c2-charge-acceptance-observer) |

### 5.3 Equilibrium and the bias

At equilibrium the array produces `load + allowance - bias` (the bias is *subtracted* from the
target), the battery takes *up to* `allowance`, and the grid sits at the small **import bias**
(+20 W) rather than exactly on the zero line. The bias is a safety margin against meter noise:
the system is designed to be a few watts on the import side, never on the export side. Until
1.6.0 the sign was inverted, so the loop held a permanent *export* of the same size.

---

## 6. The design concepts

### C1: Feed-forward battery-first control law

**Concept.** The limit is the solution of "what do the house and the battery need", computed
from the measured balance, not the correction of an error signal.

**Consequences.**

* Transient exports are ignored by the law → the ramp problem disappears structurally rather
  than being tuned away.
* The law is stateless: if the sun cannot deliver, nothing winds up; when a load changes, the
  next cycle is already correct.
* The array is only cut when the *measured* consumption is lower than the production —
  which, with a healthy battery, means the battery is at its limit.

**Trade-off.** A feed-forward law can only be as good as its estimate of "allowed charge
power". That estimate is the subject of C2.

### C2: Charge acceptance observer

**Concept.** "How much charge power the battery accepts" is a property of the *battery*
(BMS current limit, cell temperature, CV phase, cell imbalance, SOC) and not of the array. It
is therefore **learned by measurement**: a lasting export while the battery takes measurably
less than it is offered is proof that the offer exceeds the acceptance. The offer
(`EMS charge allowance`) is then reduced to what the battery is actually taking.

Three properties make it safe:

* **It needs a deadline, not a snapshot.** Only an export that outlasts `EMS export grace`
  (60 s, counted in loop ticks) counts. The ESS ramp and load steps never reach the deadline.
* **It can never stop the charge by accident.** A cut removes at most half of the offer, and
  never drops below what the battery is measurably taking; the step repeats while the export
  persists, so it converges in a few minutes even from a bad estimate.
* **It can never under-charge permanently.** The estimate is **reset** to
  `EMS max charge power` on every discharge (a new charge cycle starts with a clean slate) and
  **probed upwards** (×1.5) after a quiet period (`EMS charge re-probe`), so a battery that
  frees up is charged at full power again without any operator action.

**Trade-off (explicit).** Each upward probe deliberately offers slightly more than the battery
takes, so a *refused* probe exports a few Wh until the grace expires. That is the price for
never starving the battery; the operator can lengthen `EMS charge re-probe` to make the grid
quieter at the cost of a slower recovery.

### C3: The ramp is tolerated, with a deadline

**Concept.** The Victron needs time. Instead of reacting to the ramp, the system gives it a
budget and acts only when the budget is exceeded.

* the export tolerance (150 W) and the export grace (60 s) form that budget;
* the write gate (`EMS settle time`) prevents chasing the ESS within one ramp;
* increases are rate limited (`EMS max step`) while decreases are immediate, because less PV
  can never cause an export.

### C4: Fail-soft ladder, "never export" first

**Concept.** Every input can fail, and the safe answer differs per input. The controller
therefore runs a **mode state machine** whose evaluation order encodes the safety priorities:
a missing input that could hide an export (grid, solar) leads to a *failsafe limit* (0 %);
a missing input that only affects comfort (battery) leads to *pure zero export*; a missing
actuator (no inverter reachable) leads to *no writes at all*.

| Mode | Situation | Behaviour | Why |
| :--- | :--- | :--- | :--- |
| `FULL` | everything plausible | feed-forward target | normal operation |
| `NO_BATTERY` | SoC/power missing, stale, implausible | target = house load + battery - bias (no charge push) | without battery data the balance cannot be trusted |
| `GRID_BLIND` | neither grid meter usable, or no PV reading | fail-safe limit (0 %) | export cannot be ruled out |
| `DTU_BLIND` | no inverter entity readable | nothing is written, notification | writing is pointless; the inverters are not listening |
| `NIGHT` | sun down, PV < 200 W | nothing is written, no alarms | the inverters are asleep; this is not a fault |
| `STARTING` | HA started < `EMS start grace` ago | nothing is written | neither the sensors nor the ESS are ready |
| `OFF` | kill switch off | nothing is written | operator intent wins |

### C5: Redundancy by measurement, not by device

**Concept.** Redundancy is only useful if the two sources are *compared*, not blindly
averaged:

* the primary grid meter is preferred while fresh;
* the backup is used automatically when the primary dies or freezes;
* if both are alive but disagree beyond `EMS meter tolerance`, the value showing **more
  export** wins — a lying meter can then never cause an export, only a slightly lower limit.

The same principle covers the array: an inverter whose limit entity is unavailable is
excluded from the capacity, so its share is redistributed to the reachable ones (up to 100 %
each) instead of being lost.

### C6: Observability as a design requirement

**Concept.** A controller of a physical plant must explain itself. The package therefore
publishes its *decision inputs* as first-class entities — mode, resolved grid power and which
meter it came from, reachable capacity and the percentage currently set, the commanded target
and its two components (`allowance`, `charge_push`), the delivery ratio, the learned
acceptance and the export tick counter — plus a `problem` binary sensor for degraded
operation. Everything an AI or a human needs to answer "why is it doing that" is visible
without reading YAML.

---

## 7. Architectural decisions

| Id | Decision | Rationale | Consequence / what it rules out |
| :--- | :--- | :--- | :--- |
| **AD-1** | Ship as a **Home Assistant package**, not a custom integration | no Python, no config flow, no HACS, nothing to maintain; the entities are plain HA entities | updates are file copies; HACS cannot track it (NG3) |
| **AD-2** | Control by **relative (%) limits** | one value drives a mixed 1500/1600 W fleet, stays inside every rating, is reported immediately | requires `limit_nonpersistent_relative`; absolute-only DTUs need per-inverter watts |
| **AD-3** | **Feed-forward** target, no export feedback (C1) | export feedback ratchets the array down during the ESS ramp | the array cannot be cut by a transient; acceptance must be observed instead |
| **AD-4** | Learn the **charge acceptance** instead of trusting `EMS max charge power` (C2) | the real acceptance is a battery state, not a constant | small, bounded export during probes; the estimation is visible and tunable |
| **AD-5** | The **SoC never throttles** the array; it only *stops the offer*, corroborated by battery power | a stuck/miscalibrated SoC is a single point of failure that can waste the whole array | no SoC taper (removed in 1.5.0); `EMS SoC stop charging` defaults to 100 % |
| **AD-6** | Use the **signed** battery power in the law | a discharging battery must *raise* the ceiling | a wrong sign is a configuration error that causes export — verified in INSTALL |
| **AD-7** | **Two grid meters**, conservative arbitration (C5) | "never export" must survive one dead sensor | the backup must measure the same point and sign |
| **AD-8** | Keep a **hardware backstop**: the persistent limit | software cannot protect against a dead DTU, a rebooted inverter or HA being down | the operator must set it once; documented as mandatory |
| **AD-9** | **Deferred writes**: hysteresis, settle time, 180 s re-assert | the ESS is slower than the controller; non-persistent limits can expire | ~99 % fewer writes than polling; corrections wait at most one heartbeat |
| **AD-10** | **Fail-safe on ambiguity** (C4): 0 % when the export state is unknown | an export may cost money and is not allowed by some grid operators | a blind system stops producing rather than guessing |
| **AD-11** | Learn **at night as well**, but never write | the discharge is the natural "new cycle" boundary for the estimate | the loop runs continuously; the night stop is an explicit action, not a condition |
| **AD-12** | Verify **in CI**, not on the roof | the package is data, not code: Jinja parsing and scenario rendering catch almost every mistake | 91 templates parsed, 35 control + 6 delivery scenarios, a 10 s-resolution day simulation, learning checks, doc links, defaults/first-boot/degraded guards |

> **Where the helper defaults come from (1.6.0).** Home Assistant creates an `input_number`
> without an `initial` value at its *minimum*, and only restores a value that already exists, so
> a fresh installation would run with 0 W of charge power and never charge from PV. `initial` is
> not the answer: it overrides the restore, so it would reset the operator's tuning *and* the
> learned charge allowance on every restart. Instead `script.ems_set_defaults` holds the
> documented default set and `automation.opendtu_ems_boot` calls it **once**, on the first start
> after the installation (SDD §4.13).

---

## 8. Cross-cutting concerns

| Concern | How it is addressed |
| :--- | :--- |
| **Safety** | fail-safe first ([C4](#c4-fail-soft-ladder-never-export-first)), conservative meter arbitration, hardware backstop ([AD-8](#7-architectural-decisions)), kill switch (`input_boolean.ems_enabled`), automatic switch (`input_boolean.ems_automatic`) |
| **Failure containment** | every failure has a mode with a defined, non-exporting behaviour; the watchdog re-asserts a safe limit when the loop stops writing |
| **Observability** | C6: mode, target, allowance, push, delivery, capacity, ticks, degraded flag; verbose logging option; automation traces |
| **Tunability** | every threshold is a helper with a documented default; no magic numbers in templates. Since 1.6.0 `script.ems_set_defaults` holds that default set and the boot automation applies it once on a fresh installation |
| **Determinism / testability** | pure functions of sensor states + helpers; the CI suite renders the whole chain against scenario tables |
| **Idempotence** | the script writes a percentage; repeated writes are harmless; the loop is stateless apart from the two learning memories |
| **Security** | no credentials, no network calls, no cloud; everything runs inside HA |
| **Portability** | entity ids are isolated in section 1 of the file; the capacity map is the only fleet-specific structure |
| **Internationalisation** | not applicable (no UI strings); notifications are English and reference entity ids |

---

## 9. Quality attributes (non-functional requirements)

| Attribute | Requirement | Verification |
| :--- | :--- | :--- |
| **No export under a single fault** | any single sensor failure must not lead to an export | control scenarios for dead/frozen meters, dead solar, dead battery, DTU off; fail-safe tests in INSTALL §7 |
| **Charge at maximum acceptance** | the array must not be cut while the battery can take power | 35 control scenarios include "export while the battery has headroom", "battery at its allowance", "the charge power is still climbing" and the manual-override precedence |
| **Reaction time** | a real export must be visible in the decision within ≤ 1 cycle | 5 s crossing debounce + 15 s heartbeat + settle deadline |
| **Write economy** | no more than a handful of writes per hour in steady state | hysteresis 2 %, settle 12 s, 180 s re-assert (AD-9) |
| **Recoverability** | after an HA restart everything resumes without operator action | `STARTING` grace, watchdog mode-stability guard, automatic mode exits |
| **Explainability** | every written value must be explainable from published entities | C6, `charge_push` + `allowance` attributes, verbose log line |
| **Traceability to requirements** | each goal maps to concepts, components and tests | traceability matrix in the [SDD](Software-Design-Document#12-traceability) |
| **Maintainability** | one file, ordered sections, notes A–L | package structure and NOTES sections |

---

## 10. Deltas versus the 1.4 line

| Aspect | ≤ 1.4.0 | 1.5.x – 1.9.x | Reason |
| :--- | :--- | :--- | :--- |
| Export in the law | charge term dropped while exporting | **not part of the law** | the ratchet (C1) |
| Bias sign | added to the target (`+ bias`) | **subtracted** (`- bias`), so the steady state is a small import | the loop must hold a few watts of import, not a permanent export (1.6.0) |
| SoC handling | linear taper 90 → 99 %, 0 at 99 % | `EMS SoC stop charging` (100 %), corroborated by battery power | a stuck SoC could waste the array (AD-5) |
| Acceptance | assumed constant (`EMS max charge power`) | observed and adapted | the real acceptance varies (C2) |
| Night behaviour | loop skipped entirely | loop runs, writes nothing | the estimate needs the discharge (AD-11) |
| Watchdog stale test | time since the last write | + mode stability | no false alarm after `NIGHT → FULL` |
| Helpers | 21 (incl. the two taper helpers) | 25 (5 switches, 18 numbers, 2 date/times; seeded by `script.ems_set_defaults` on the first start; `EMS automatic mode` as a switch since 1.7.0, the two battery helpers since 1.9.0) | see [CONFIGURATION](https://github.com/acdcnow/opendtu-ems/blob/main/docs/CONFIGURATION.md#numbers) |
| CI | scenarios only | + learning checks, dashboard references, documentation links and anchors, version/changelog guard, defaults/first-boot/degraded guards | AD-12 |

The archived control law, its exact code and the migration steps are in
[Control law 1.4.x (archived)](Archive-1.4-Control-Law).

---

## 11. Risks, open points and roadmap

| Risk / open point | Impact | Mitigation / next step |
| :--- | :--- | :--- |
| The BMS CCL is unknown to the package (no CCL sensor wired in) | the offer can be higher than the battery's real acceptance → the observer cuts it | optional: feed `min(DVCC A, CCL) × voltage` into `EMS max charge power` (NOTES A) |
| An OpenDTU that keeps the limit entity available for an offline inverter | the capacity over-estimates → other inverters are not driven higher | the delivery check reports it; per-inverter power sensors are the documented upgrade (NOTES I) |
| "One inverter dead" vs "heavy clouds" are indistinguishable from total power alone | the delivery notification can be a false alarm | documented limitation; per-inverter sensors remove the ambiguity |
| Percentage↔watt rounding at very low limits (inverter start threshold) | a commanded % may produce nothing | delivery check; `EMS failsafe_pct` can be raised to 2 % if 0 % is unstable |
| Hoymiles firmware 2.0.4 drops the non-persistent limit after ~4 min | the array could produce unlimited for a moment | avoid that firmware; the 180 s re-assert covers it |
| Grid operator rules differ (zero export vs limited export) | a stricter rule may need a larger import bias | `EMS grid_bias` is a helper (subtracted from the target since 1.6.0); the default assumes "no export at all" |
| Learning probes export a few Wh | a strict metering setup may notice | `EMS charge re-probe` can be raised; the trade-off is documented (C2) |

### Roadmap (not committed)

1. optional battery CCL/voltage input to replace the manual `EMS max charge power`
2. optional per-inverter power sensors for exact capacity and unambiguous delivery diagnosis
3. a Lovelace **dashboard strategy** so the example view can be installed in one line
4. richer statistics (energy charged from PV vs. curtailed) built from the existing entities
