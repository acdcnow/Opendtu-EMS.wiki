# Dashboards

The integration installs **two** boards. They are ordinary YAML dashboards — you can edit them
freely; the integration will not overwrite a file you changed (it keeps a `.bak` instead).

| Board | For | Contents |
| :--- | :--- | :--- |
| **EMS Overview** (`opendtu_ems/ems-overview.yaml`, title *Energy*) | everyday | power flow, status chips, today's numbers, the day's history, the daily controls |
| **EMS Expert** (`opendtu_ems/ems-expert.yaml`, title *EMS Expert*) | diagnostics and tuning | the live control law, the charge-acceptance learning, the inverter and delivery checks, the maintenance switches, and the tuning cards (revealed only while `input_boolean.ems_expert_mode` is on) |

---

## The mapping gate

Both boards start with a card that appears **only** while `sensor.ems_map_status` is not `ok`. It
lists the required entries that are still empty and says how to fill them. Without it, an unfilled
sensor mapping looks exactly like a broken dashboard: every card empty and nothing saying why.

## Overview

* **Power flow** (`custom:power-flow-card-plus`) — grid, house, battery and solar with the sign
  conventions of the card (grid positive = import, battery positive = charging).
* **Status chips** — the mode (`FULL` / `NIGHT` / … with the Victron stage), the limit, the offer
  and the charge push, the reachable inverter capacity, and `degraded`. The first chip shows
  **"day start · array open"** instead of the limit while the day-start phase is on.
* **The numbers that answer "is the loop doing its job?"** — the limit against the capacity, the
  offer, the delivered power, the grid.
* **The day so far** — PV, house, grid and battery in W plus the EMS limit in %, 24 h.
* **SoC history beside the daily controls** — `EMS enabled`, `EMS automatic mode`, the manual
  limit and the fail-safe limit.
* A diagnostics block and a pointer to the expert board.

## Expert

| Card | Shows |
| :--- | :--- |
| Status | expert mode, `EMS enabled`, `EMS automatic mode`, the **day-start open phase** latch, the mode, `degraded`, the last write, the start time |
| Control law, live | the formula with the current numbers, including whether the open phase is on and when it will be released |
| Limit, grid and battery charge (12 h) | the history graph to compare a cut with what the battery was doing |
| Battery and charge power | charge power, the calculated limit, the learned allowance, voltage, current, SoC |
| Charge power vs limit vs learned offer | ApexCharts — the visual proof that the array follows the *offer*, not the export |
| Charge acceptance learning | `ems_bat_prev`, `ems_export_ticks`, the tolerance, the grace, the re-probe delay |
| Inverters | capacity, delivery, grid, house load |
| Maintenance and fail-safe tests | verbose logging, the battery-loss simulation, `sensor.ems_bundle`, the automations |
| Tuning cards (expert mode only) | every `input_number` as a slider, grouped: charge power · day start · grid and fail-safe · charge-acceptance learning · reaction speed |

## Two easy experiments

1. **The fail-safe.** Turn on *Test - simulate battery loss* → `sensor.ems_mode` becomes
   `NO_BATTERY`, the limit drops to the house load and `binary_sensor.ems_degraded` turns on.
   The grid must stay ≥ 0 the whole time.
2. **The day-start phase.** Turn on `EMS open phase` (expert board, Status card) → the limit goes
   to 100 % and the limit chip says *"day start · array open"*. It disappears again by itself as
   soon as the battery is at its calculated maximum, PV passes 3500 W, or a lasting export starts.

## Custom cards

The boards use `power-flow-card-plus`, `mushroom-chips-card`, `mushroom-number-card`,
`mushroom-title-card`, `apexcharts-card` and `mini-graph-card`. Install them once via HACS
(*Frontend*). Without them the cards show an error box — the EMS itself is unaffected.
`tests/validate_package.py` checks that only these card types are referenced.
