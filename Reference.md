# Reference

Every entity the package creates, with its meaning and its documented default
(`script.ems_set_defaults` writes exactly these values on the first start).

**Contents:** [Sensors](#sensors) · [Binary sensors](#binary-sensors) · [Tuning helpers](#tuning-helpers) ·
[Switches](#switches) · [Date/times](#datetime) · [Scripts](#scripts) · [Automations](#automations) ·
[The mapping](#the-mapping) · [Files](#files)

---

## Sensors

| Entity | Unit | Meaning | Attributes |
| :--- | :--- | :--- | :--- |
| `sensor.ems_mode` | – | the state machine: `FULL` `STARTING` `NIGHT` `DTU_BLIND` `GRID_BLIND` `NO_BATTERY` `OFF` | – |
| `sensor.ems_map_status` | – | `ok`, or *"N required source(s) missing"* | `required_missing`, `optional_empty` |
| `sensor.ems_grid_power` | W | the arbitrated grid power (positive = import) | `source` = `shelly`/`victron`/`disagree`/`none`, `shelly`, `victron` |
| `sensor.ems_solar_power` | W | the mapped PV power | – |
| `sensor.ems_battery_soc` | % | the mapped SoC | – |
| `sensor.ems_battery_power` | W | the mapped **signed** battery power (+ = charging) | – |
| `sensor.ems_battery_voltage` | V | the mapped battery / DC bus voltage (optional) | – |
| `sensor.ems_battery_current` | A | the mapped **signed** battery current (+ = charging, optional) | – |
| `sensor.ems_battery_charge_power` | W | `DC bus voltage × signed current`, **Seplos/BMS power as fallback** | `source`, `voltage`, `current` |
| `sensor.ems_charge_power_limit` | W | `battery voltage × EMS max charge current`, capped at `EMS max charge power` | `dynamic`, `voltage`, `current_limit` |
| `sensor.ems_house_load` | W | the mapped house-load sensor, else `solar + grid − battery`. **Display only** | `source` = `mapped sensor`/`calculated` |
| `sensor.ems_inverter_capacity` | W | reachable inverter capacity | `active` = inverters counted, `current_pct` = value on them |
| `sensor.ems_limit_target` | % | **the value `script.ems_apply` writes** | `mode`, `grid`, `solar`, `active`, `capacity`, `allowance`, `charge_push`, `open_phase`, `open_until` |
| `sensor.ems_pv_delivery` | % | produced ÷ commanded output | `expected_w`, `actual_w` |
| `sensor.ems_bundle` | – | state of the HACS-installed bundle (created by the integration, not the package) | `installed`, `targets`, … |

## Binary sensors

| Entity | Meaning | Notes |
| :--- | :--- | :--- |
| `binary_sensor.ems_degraded` | `on` in a fail-safe mode (`DTU_BLIND`, `GRID_BLIND`, `NO_BATTERY`) | attributes `mode`, `grid_source`, `grid_fallback` |
| `binary_sensor.grid_export_throttling_required` | `on` while the grid exports more than the allowance of the moment (150 W from 90 % SoC, else 200 W, released at −50 W) | **informational** — the visible counterpart of what the allowance learning acts on. No `unique_id` on purpose (the entity existed before). |
| `binary_sensor.high_consumption_ac_mode` | `on` when the battery takes < 1200 W while the house draws > 1200 W, the grid is not exporting and SoC < 90 % | **informational mode flag** for your own automations; delete the block if nothing consumes it |

Neither flag is read by the loop, the watchdog or the fail-safe, so a wrong threshold there can
never cause an export.

## Tuning helpers

| Helper | Default | Range | Meaning |
| :--- | ---: | :--- | :--- |
| `input_number.ems_manual_pct` | 0 | 0–100 % | the limit written while `EMS automatic mode` is off |
| `input_number.ems_grid_bias` | 20 | 0–200 W | the grid **import** the loop aims at (subtracted from the target) |
| `input_number.ems_hysteresis_pct` | 2 | 0–10 % | minimum change worth a write |
| `input_number.ems_max_charge_power` | 2500 | 0–6000 W | **hard ceiling** for the charge offer (0 = never charge from PV) |
| `input_number.ems_max_charge_current` | 50 | 0–200 A | `min(DVCC, BMS CCL)` — makes the ceiling follow the pack voltage |
| `input_number.ems_open_solar_w` | 3500 | 0–15000 W | **day start:** the array stays fully open below this PV power. 0 = phase off |
| `input_number.ems_soc_stop` | 100 | 80–100 % | stop the charge offer at/above this SoC *while the battery takes nothing* |
| `input_number.ems_charge_allowance` | 2500 | 0–6000 W | the **learned** acceptance — see [Charge-Allowance](Charge-Allowance) |
| `input_number.ems_bat_prev` | 0 | ±6000 W | internal: the baseline of the current export episode (ramp guard) |
| `input_number.ems_export_tolerance` | 150 | 0–1000 W | an export up to this size is noise and is ignored |
| `input_number.ems_export_grace` | 60 | 0–600 s | how long an export must last before it counts as proof |
| `input_number.ems_export_ticks` | 0 | 0–99 | internal: consecutive 15 s ticks with an export |
| `input_number.ems_reprobe_seconds` | 900 | 60–3600 s | no export for this long → probe the allowance upwards |
| `input_number.ems_failsafe_pct` | 0 | 0–100 % | written in `GRID_BLIND` and by the watchdog (0 = inverters off) |
| `input_number.ems_meter_tolerance` | 100 | 0–1000 W | allowed disagreement between the two grid meters |
| `input_number.ems_settle_seconds` | 12 | 0–120 s | wait after each write for the ESS ramp. **Keep it below 15 s** |
| `input_number.ems_max_step_pct` | 10 | 1–100 % | maximum **increase** per write (decreases are immediate) |
| `input_number.ems_delivery_short` | 0 | 0–9 | internal: consecutive under-delivery runs |
| `input_number.ems_start_grace` | 120 | 0–900 s | nothing is written for this long after a Home Assistant start |

## Switches

| Helper | Default | Meaning |
| :--- | :--- | :--- |
| `input_boolean.ems_enabled` | **on** | master switch — off means `OFF`, nothing is written |
| `input_boolean.ems_automatic` | **on** | off = manual override: `EMS manual limit` is written to every inverter, every sensor is ignored, the learning freezes and the watchdog stands down |
| `input_boolean.ems_open_phase` | off | **day start:** `on` = the array is held wide open. Armed by `automation.opendtu_ems_day_start`, released by the control loop. A *state*, not a setting |
| `input_boolean.ems_expert_mode` | off | dashboard only: reveals the tuning cards on *EMS Expert* |
| `input_boolean.ems_verbose` | off | one `opendtu.zero_export` log line per loop run (debug) |
| `input_boolean.ems_simulate_battery_loss` | off | test: forces `NO_BATTERY`, so you can watch the zero-export fallback |

## Date/times

| Entity | Meaning |
| :--- | :--- |
| `input_datetime.ems_last_apply` | when a limit was last written (the watchdog's heartbeat) |
| `input_datetime.ems_started_at` | when Home Assistant started (drives `STARTING`); `0` means "never started yet" → first boot |

## Scripts

| Script | Field | What it does |
| :--- | :--- | :--- |
| `script.ems_apply` | `pct` (0–100, optional) | writes **one** percentage to all mapped inverters in parallel, stamps `ems_last_apply`, and skips an unmapped inverter instead of logging an error |
| `script.ems_set_defaults` | – | writes every documented default (the table above) and turns `EMS automatic mode` on. Run it by hand to reset the tuning or to repair an installation whose helpers were created empty before 1.6.0 |

## Automations

| Automation | Triggers | What it does |
| :--- | :--- | :--- |
| `automation.opendtu_ems_loop` | grid crossing ±30 W (5 s), Home Assistant start, 15 s heartbeat | releases the open phase, snapshots the target, learns the acceptance, writes the limit |
| `automation.opendtu_ems_day_start` | sunrise, `sensor.ems_mode` `NIGHT`→`FULL`, `STARTING`→`FULL` | arms the day-start open phase (`input_boolean.ems_open_phase`) if there is nothing to throttle yet |
| `automation.opendtu_ems_watchdog` | every 2 min, Home Assistant start | fail-safe on a stale loop, capacity shortfall, no inverter reachable, under-delivery |
| `automation.opendtu_ems_boot` | Home Assistant start | records the start time, warns while the sensor mapping is incomplete, applies the defaults on the very first start |

## The mapping

`input_text.ems_src_*` — 15 helpers, the only place a foreign entity id appears. See
**[The sensor mapping](Sensor-Mapping)**.

## Files

| Path | What it is |
| :--- | :--- |
| `packages/opendtu_ems.yaml` | **the EMS** — helpers, sensors, script, automations (installed to `<config>/packages/`) |
| `dashboards/ems-overview.yaml`, `ems-expert.yaml` | the two boards (installed to `<config>/opendtu_ems/`) |
| `blueprints/script/opendtu_ems/ems_map_sensors.yaml` | the script blueprint that fills the mapping |
| `custom_components/opendtu_ems/` | the HACS integration that installs the four files above |
| `tests/` | five validation suites — see the [README](https://github.com/acdcnow/opendtu-ems#tests) |
