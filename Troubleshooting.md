# Troubleshooting

Start with the mode. `sensor.ems_mode` answers most questions before you open a log:

| Mode | Meaning | What to do |
| :--- | :--- | :--- |
| `OFF` | `EMS enabled` is off | turn the master switch on |
| `STARTING` | less than `EMS start grace` (120 s) since the Home Assistant start | wait — this is normal |
| `NIGHT` | sun down and < 200 W PV | nothing to do; the loop wakes up by itself at sunrise |
| `DTU_BLIND` | no inverter limit entity is readable | OpenDTU off / MQTT down / wrong ids in the mapping. **Nothing is written** |
| `GRID_BLIND` | no usable grid reading, or no solar reading | the meters are dead/stale or a mapping entry is empty → fail-safe limit |
| `NO_BATTERY` | no usable battery data (or the test switch is on) | pure zero export; check the SoC and power sensors' freshness |
| `FULL` | everything fresh | the loop regulates |

---

## The sensor mapping is not `ok`

The package holds **no** foreign entity id: if a required `input_text.ems_src_*` helper is empty,
the loop cannot read that sensor, and the symptom is always a *mode*, never an error message.

| Missing | Symptom |
| :--- | :--- |
| grid (+ backup) | `sensor.ems_grid_power` unavailable → `GRID_BLIND` → fail-safe limit |
| solar | `GRID_BLIND` |
| batt_soc / batt_power | `NO_BATTERY` (zero export, no charge push) |
| inv1..3_limit | `sensor.ems_inverter_capacity` = 0 → `DTU_BLIND`, nothing written |

`sensor.ems_map_status` reads *"N required source(s) missing"* and its `required_missing` /
`optional_empty` attributes name the entries. Both boards show the same thing in their first card.
Fill them with the blueprint (Settings → Automations & scenes → Blueprints → *OpenDTU EMS - the
sensor names* → *Create script* → run it once) or by hand under Settings → Devices & services →
**Helpers**. `automation.opendtu_ems_boot` notifies you at every start until it is complete.

## The board is empty / the EMS entities do not exist at all

1. **Was the package installed?** `sensor.ems_mode` must exist in Developer tools → States. If
   not: is `packages/opendtu_ems.yaml` in `<config>/packages/`? Is `packages:` in
   `configuration.yaml` (merged into the existing `homeassistant:` block, not a second one)? Did
   you **restart**? Helpers are only created at startup.
2. **Was a platform dropped?** An invalid key inside a platform does not raise — it silently drops
   the whole platform and logs one line. Settings → Logs, filter for `opendtu.zero_export` and for
   `Invalid config`.
3. **`sensor.ems_bundle`** (expert board) tells you what the integration installed and where.

## The loop does not write

1. **Trace** — Settings → Automations → *OpenDTU EMS loop* → ⋮ → Traces.
2. **The gate is designed to stay quiet.** It writes only if the percentage changed by
   `EMS hysteresis`, or after `EMS settle time`, or every 180 s. No writes during a quiet period
   are normal.
3. **`EMS settle time` above 15 s** delays every correction to the next heartbeat. Keep it at
   10–12 s.
4. **Template errors** in the log mean a mapping entry points at an entity that does not exist
   (see above).
5. **All three limit entities unavailable** → capacity 0 → `DTU_BLIND` → nothing is written.
   Check the DTU itself.
6. **Manual override** — `EMS automatic mode` off writes `EMS manual limit` and ignores every
   sensor.

## Exports keep appearing

* **Up to `EMS export tolerance` (150 W)** is by design: meter noise, the ESS ramp and the upward
  probe live inside that band.
* **Larger exports that end by themselves** are the Victron ramp or a load switching off. The
  loop ignores them for `EMS export grace` (60 s) on purpose — reacting faster is what used to
  starve the battery.
* **Exports during the day-start phase** are limited to ~30 s: that is the window in which the
  loop's export counter has to confirm the export before the phase is released. A *momentary*
  export does not end the morning phase at all.
* **A permanent export while the battery stays below its limit** is the case the learning is for
  ([Charge-Allowance](Charge-Allowance)). If it persists, the BMS CCL is the real ceiling — set
  `EMS max charge power` accordingly.
* **An export with `push` at 0 and the battery at its limit** means the array is producing more
  than the house plus the charge limit. That is exactly when the array *must* be curtailed;
  if it is not, check `sensor.ems_inverter_capacity` (a wrong capacity makes the percentage mean
  the wrong number of watts).

## PV is cut although the battery could take it

This is the 1.4.x … 1.8.x failure, fixed in 1.9.0 by the ramp guard. What to check if you still
see it:

1. `input_number.ems_charge_allowance` — is it far below `EMS max charge power`? Then a trim
   happened (look for `CHARGE ALLOWANCE:` lines in the log) and the re-probe only raises it
   ×1.5 every `EMS charge re-probe` seconds. The battery really could not take more at that
   moment — check the BMS CCL.
2. `input_number.ems_bat_prev` — if it is stuck, the ramp guard cannot see a rising charge.
   Reset the tuning with `script.ems_set_defaults` if you suspect manual edits.
3. Is the **day-start phase** off in the morning while the sun is weak? It should be *on* until the
   battery reaches its calculated maximum — see [How it works → Day start](How-It-Works#5-day-start--the-open-phase).

## The array only ever covers the house load

`sensor.ems_mode` is `NO_BATTERY`, or `EMS max charge power` is 0 W. The latter is what an
installation from before 1.6.0 starts with (Home Assistant creates helpers at their minimum) — the
boot automation notifies you once PV is available. Set it to
`min(DVCC max charge current, BMS CCL) × pack voltage`, or run `script.ems_set_defaults`.

## Charging is slower than expected

`EMS max charge power` is the hard ceiling and `EMS max charge current` makes it follow the pack
voltage. Also check the Victron's DVCC settings and the BMS CCL — the EMS cannot charge faster
than `min(DVCC, CCL)`.

## Two entities with the same name / a state that keeps flipping

The package declares `binary_sensor.grid_export_throttling_required` and
`binary_sensor.high_consumption_ac_mode` itself (1.10.0). If you still have your own `template:`
definitions for them, Home Assistant logs *"entity id … is already in use"* and the state you see
is whichever definition wrote last. **Delete the hand-made copies** — `High Consumption AC Mode`
kept its `unique_id`, so its history and any automation using it survive.

## Redistribution does not kick in

An inverter whose limit entity stays *available* while the inverter is off is not detected by
availability. The delivery check reports `PV under-delivering` instead. To let the EMS exclude
such an inverter itself, map the per-inverter power sensors (optional entries) — see
[Reference → optional mapping entries](Reference#optional-entries-that-change-behaviour).

## The hardware backstop

* Set a **low persistent limit** on every inverter in the OpenDTU web UI. Without it, "no export"
  depends on software that is currently running.
* **Hoymiles firmware 2.0.4** reports 100 % after roughly four minutes without a limit update. Use
  1.1.12 or newer (but not 2.0.4). The loop's 180 s re-assert exists for exactly this case.
* If the inverters become unstable at 0 %, raise `EMS fail-safe limit` to 2 %.

## Notifications

| Notification | Meaning | Action |
| :--- | :--- | :--- |
| *the sensor mapping is incomplete* | required helpers are empty | fill them; the notification dismisses itself |
| *no charge power configured* | `EMS max charge power` = 0 W while PV is possible | set it, or run `script.ems_set_defaults` |
| *fail-safe active* | the loop did not write for 300 s | check the automations; the inverters are at the fail-safe limit |
| *PV capacity short* | fewer than 3 inverters reachable, they run at 100 %, the grid still imports | check the missing inverter in OpenDTU |
| *no inverter reachable* | `DTU_BLIND` | OpenDTU / MQTT / the mapping |
| *PV under-delivering* | commanded output is not delivered for ~6 min | an inverter is offline, shaded, or stuck on a low persistent limit — or it is heavily clouded |

## Debugging aids

* `input_boolean.ems_verbose` — one `opendtu.zero_export` line per loop run: mode, grid (+source),
  solar, SoC, battery, active inverters, capacity, limit.
* Settings → Logs, filter `opendtu.zero_export`: the learning writes
  `CHARGE ALLOWANCE: … offered, battery takes … W, grid exports … W → allowance limited to … W`,
  the day start writes `DAY START: array wide open (100 %) …`, and the boot automation writes the
  defaults.
* `tests/simulate_day.py` — replay a whole day (a `day` and a `cloud` scenario) against the real
  templates at 10 s resolution and see whether PV is curtailed while the battery could take it.

## Starting over

1. `script.ems_set_defaults` — resets every tuning helper to the documented value and turns
   automatic mode on.
2. Clear the learned estimate by setting `EMS charge allowance` = `EMS max charge power`.
3. Delete `input_boolean.ems_open_phase`'s state by turning it off (it re-arms at the next
   sunrise), and `input_number.ems_export_ticks` = 0.
4. Re-run the sensor mapping blueprint if a sensor was renamed.
