# Control law of 1.4.x and older — ARCHIVED

> ## 🗄️ Archived documentation
> **Applies to:** opendtu-ems **1.0.0 … 1.4.0**
> **Status:** **superseded** by the battery-first rework in 1.5.0. It is kept here because
> those releases still exist and are still installed, and because the failure it produced is
> worth understanding.
> **Do not apply this design to a current installation.** Current design:
> [Architecture Concept Document](Architecture-Concept-Document) ·
> [Software Design Document](Software-Design-Document) ·
> [Workflow Diagrams](Workflow-Diagrams)

---

## 1. Where the old file is

The old package is still available at its release tags:

* `https://github.com/acdcnow/opendtu-ems/blob/v1.4.0/packages/opendtu_ems.yaml` (last release of that line)
* `…/v1.3.1/…`, `…/v1.3.0/…`, and the `docs/` of the same tag for the documentation of that era
* the release notes of [1.5.0](https://github.com/acdcnow/opendtu-ems/releases/tag/v1.5.0) describe the change
  from the perspective of that release

## 2. The old control law

```jinja
# FULL:  PV = house load + allowed charge power + bias
#          = solar + grid + (charge_limit - battery_power) + bias
# NO_BATTERY: PV = house load + bias          (zero export only)

{%- set soc      = ... -%}
{%- set from     = states('input_number.ems_soc_taper_from') | float(90) -%}
{%- set full     = states('input_number.ems_soc_full')       | float(99) -%}
{%- set cmax     = states('input_number.ems_max_charge_power') | float(2500) -%}
{%- set frac     = [((full - soc) / ([full - from, 1] | max)), 0] | max -%}
{%- set charge_limit = cmax * ([frac, 1] | min) -%}
{%- set bat_power    = states('sensor.serialbattery_seplos_leistung') | float(0) -%}
{%- set deficit      = [charge_limit - bat_power, 0] | max -%}
{#- never push more PV while the grid is already exporting -#}
{%- set headroom     = deficit if grid > -30 else 0 -%}

{%- set target = [[solar + grid + headroom + bias, 0] | max, cap] | min -%}
{%- set pct    = target / cap * 100 -%}
```

Two things define that line, and both of them starve the battery:

1. **`headroom = deficit if grid > -30 else 0`** — the charge term is dropped whenever the
   grid exports. The target then degenerates to `solar + grid + bias`, which is *exactly*
   `house load + the charge power the battery is already taking`.
2. **the SoC taper** — `charge_limit` falls linearly from 100 % at `EMS SoC taper from`
   (default 90 %) to **0 %** at `EMS SoC full` (default 99 %).

Everything else of that era still exists in the current design and is **not** obsolete: the
relative limits, the two grid meters with conservative arbitration, the fail-soft mode ladder,
the delivery check, the redistribution of an offline inverter, the settle-time/hysteresis
write discipline and the watchdog. Only the *charge* path changed.

---

## 3. Failure mode A — the export ratchet

Any export is read as "too much PV", although it usually means "more than is being consumed
*at this instant*". The classic causes are the ESS ramp, a load switching off, and the
difference in sampling time between the PV and the grid measurement.

| Step | Array | Load | Battery takes | Grid | Target calculated by the 1.4 law |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 0 | 4700 W | 500 W | 800 W (CV phase, CCL limited) | −3400 W (export) | `headroom = 0` → 1300 W |
| 1 | ↓ 1300 W | 500 W | ↓ 800 W | +20 W | `grid > −30` → 1300 + 20 + 1700 = 3020 W |
| 2 | ↑ 3020 W (rate-limited) | 500 W | 800 W (ESS ramping slowly) | −1700 W (export) | `headroom = 0` → ~1320 W |
| 3 | ↓ 1320 W | 500 W | 800 W | +20 W | starts over at step 1 |

The array oscillates between "what the battery takes anyway" and "what it was offered", and
because **decreases were applied immediately while increases were rate limited**, the system
spent most of its time at the *bottom* of the oscillation. The observable result: the charge
power never grows, PV is thrown away on a sunny day, and the grid looks perfect (+20 W) the
whole time.

## 4. Failure mode B — the SoC taper stops the charge before the battery is full

| SoC | `frac = (99 − SoC) / (99 − 90)` | allowed charge power (2500 W base) |
| ---: | ---: | ---: |
| 90 % | 1.00 | 2500 W |
| 95 % | 0.44 | 1111 W |
| 98 % | 0.11 | 277 W |
| 99 % | 0.00 | **0 W** |

From 90 % SoC the array was deliberately cut below what the battery could take, and at 99 %
it was cut to the house load alone. Since a Seplos BMS typically reports 99 % *during the CV
phase*, the plant could sit at "99 %, not full, PV wasted" indefinitely — and because the
taper was the *only* mechanism preventing export near the top, removing it without the
acceptance observer would simply have exported instead.

## 5. How to recognise a system running that line

* `sensor.ems_limit_target` ≈ `house load + the battery power currently flowing`, and
  `sensor.ems_limit_target` has **no** `allowance` / `charge_push` attributes
* `input_number.ems_soc_taper_from` and `input_number.ems_soc_full` exist in Settings → Helpers
* the battery plateaus below 100 % while the sun is still strong
* PV is far below what the array could deliver, yet the grid never exports — the system looks
  "correct" while energy is being thrown away
* the strings `never push more PV while the grid is already exporting` or
  `SoC taper from` appear in the package header/NOTES

---

## 6. Migrating to 1.5.x

1. **Copy the new file** over `<config>/packages/opendtu_ems.yaml` (keep the same file name).
2. **Delete two helpers** in Settings → Devices & Services → Helpers: *EMS SoC taper from* and
   *EMS SoC full*. They no longer exist in the package — leaving them behind would only
   suggest a behaviour that is gone. All other helper values (bias, settle time, max step,
   hysteresis, failsafe, start grace, `EMS max charge power`) are kept.
3. **Restart Home Assistant.** No entity id changed, so dashboards, recorded history and your
   own automations keep working.
4. **Check the new knobs** (they appear with defaults): `EMS SoC stop charging` (100 % = never
   stop early), `EMS export tolerance` (150 W), `EMS export grace` (60 s),
   `EMS charge re-probe` (900 s) and the two internal ones
   (`EMS charge allowance`, `EMS export ticks`).
5. **Expect a different picture on the first sunny day:** the array will run higher, the
   battery will charge further, and during the current-limited/CV phase you may see short
   exports. Watch `input_number.ems_charge_allowance` — it should settle at the power the
   battery really accepts, and short `EMS export ticks` bursts during the learning phase are
   normal (they are the probe).
6. **If the grid exports for long stretches,** the battery is the bottleneck (BMS CCL, cold
   pack, CV phase) or the ESS is slow:
   * give the ESS more time: raise `EMS export grace` (e.g. 180 s)
   * tolerate a noisy meter: raise `EMS export tolerance` (e.g. 200 W)
   * make the grid quieter: raise `EMS charge re-probe` (e.g. 3600 s)
7. **Re-run the fail-safe tests** (INSTALL §7). The degraded modes themselves are unchanged,
   but the watchdog's stale check now also requires a stable mode, so the first run after
   sunrise no longer raises a false fail-safe alarm.

> **Re-tuning the acceptance by hand** is allowed: `EMS charge allowance` can be set to any
> value ≤ `EMS max charge power` (e.g. `min(DVCC A, BMS CCL) × pack voltage`). The observer
> continues from there — it resets on discharge and probes upwards when the grid is quiet.

---

## 7. What remains valid from that era (kept for reference)

* `EMS max charge power` = `min(DVCC max A, BMS CCL) × battery voltage` — still the upper
  bound of the offer
* the signed battery power convention (`+ = charging`) — unchanged, and still mandatory
* the relative-limit rationale (one percentage for a mixed 1500/1600 W fleet) — unchanged
* the persistent-limit hardware backstop and the Hoymiles 2.0.4 note — unchanged
* the grid-meter arbitration and the "take the more export" rule — unchanged
* the write discipline (settle time, max step, 180 s re-assert, heartbeat) — unchanged
