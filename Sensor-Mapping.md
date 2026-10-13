# The sensor mapping

Since **1.10.0** `packages/opendtu_ems.yaml` contains **no foreign entity id**. Section 1 of
the file declares 15 `input_text` helpers, and every template, trigger, script and dashboard
reads the ids from there.

Up to 1.9.0 the ids were typed in roughly 60 places across the package and both dashboards —
**one rename** broke the loop silently, usually by dropping it into `DTU_BLIND` or `GRID_BLIND`.

---

## Why `input_text` and not `input_select`?

`input_text` entities are restored by Home Assistant, so **your mapping survives** a restart, a
package update and a HACS download. The values live in the entity registry's state restoration,
not in the file that gets replaced.

---

## How to fill it

| Way | How |
| :--- | :--- |
| **Blueprint** (easiest) | Settings → Automations & scenes → Blueprints → **OpenDTU EMS - the sensor names** → *Create script* → run it once. The 7 required sensors use entity pickers, the 8 optional ones are free text (leave empty). |
| **By hand** | Settings → Devices & services → **Helpers** → the `EMS source - …` rows → paste the entity id. |

Both write to the same helpers — the blueprint is a convenience script, not a second system.

---

## What each entry has to be

### Required (7)

| Helper | What it must be |
| :--- | :--- |
| `input_text.ems_src_grid` | grid meter, **positive = import** |
| `input_text.ems_src_solar` | PV power, **all** inverters summed |
| `input_text.ems_src_batt_soc` | battery state of charge, % |
| `input_text.ems_src_batt_power` | battery power, **signed — positive = charging** |
| `input_text.ems_src_inv1_limit` … `ems_src_inv3_limit` | the three `number.*_limit_nonpersistent_relative` entities |

### Optional (8)

| Helper | What it must be | When to leave it empty |
| :--- | :--- | :--- |
| `input_text.ems_src_grid_backup` | a second meter on the **same metering point**, same sign | you have one meter |
| `input_text.ems_src_house_load` | your own house-consumption sensor | you are happy with the EMS-calculated value |
| `input_text.ems_src_batt_voltage` | battery / DC bus voltage, V | your battery publishes power only |
| `input_text.ems_src_batt_current` | battery current, **signed — positive = charging** | see above |
| `input_text.ems_src_inv1_power` … `ems_src_inv3_power` | per-inverter AC power | dashboards only |
| `input_text.ems_src_victron_state` | Victron charge stage (`Bulk`, `Absorption`, …) | display only |

### Optional entries that change behaviour

* **`ems_src_grid_backup`** — both meters are read every cycle. If the primary goes quiet for
  more than 300 s the backup takes over and the mode stays `FULL`; if the two differ by more
  than `EMS meter tolerance`, the **smaller** value (the one showing more export) wins, so a
  lying meter can never cause an export. Which meter is in use shows up in the `source`
  attribute of `sensor.ems_grid_power` and in `grid_fallback` on `binary_sensor.ems_degraded`.
* **`ems_src_batt_voltage` + `ems_src_batt_current`** — when both are readable,
  `sensor.ems_battery_charge_power` is their product (`V × I`, signed), which is faster and
  finer-grained than the BMS power value. Without them the Seplos/BMS power is used.
* **`ems_src_house_load`** — `sensor.ems_house_load` prefers it over its own
  `solar + grid − battery` and says so in its `source` attribute. **Display and diagnostics
  only:** the control law never reads the house load.

---

## What "missing" does

`sensor.ems_map_status` is `ok`, or *"N required source(s) missing"* with two attributes:

* `required_missing` — `grid`, `solar`, `batt_soc`, `batt_power`, `inv1_limit` … `inv3_limit`
* `optional_empty` — everything optional that is still empty

A **required** entry that is empty is not an error, it is a degraded mode:

| Missing | Effect |
| :--- | :--- |
| grid (and no backup) | `sensor.ems_grid_power` unavailable → mode `GRID_BLIND` → fail-safe limit, export impossible |
| solar | mode `GRID_BLIND` (the house load cannot be computed) |
| batt_soc / batt_power | mode `NO_BATTERY` → pure zero export, no charge push |
| inv1..3_limit | `sensor.ems_inverter_capacity` = 0 → mode `DTU_BLIND`, nothing is written |

An **incorrect** (not empty) id is visible in Developer tools → States: the helper holds the id,
but the entity does not exist, so the mirror reads `unavailable` and the loop degrades exactly as
above.

> **Renaming an entity in Home Assistant does not change the mapping.** That is the point of it —
> and the one thing to remember when you rename something yourself.

---

## Where the mapping is used

| Consumer | Uses |
| :--- | :--- |
| the mirrors `sensor.ems_solar_power`, `ems_battery_soc`, `ems_battery_power`, `ems_battery_voltage`, `ems_battery_current` | the value of the entity the mapping points at |
| `sensor.ems_grid_power` | both meter entries, with arbitration |
| `sensor.ems_inverter_capacity` | the three limit entries (capacity + redistribution) |
| `sensor.ems_house_load` | the optional house-load entry |
| `script.ems_apply` | the three limit entries (write targets — a templated `data: entity_id`, which *is* rendered) |
| `automation.opendtu_ems_loop` | through the sensors above, never directly |
