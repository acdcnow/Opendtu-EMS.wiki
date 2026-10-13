# Upgrading

The package is one YAML file. Updating replaces that file; **your sensor mapping survives**,
because it lives in `input_text` entities whose values Home Assistant restores — not in the file.

**The routine for every update**

1. Update via HACS (or copy the new `packages/opendtu_ems.yaml`).
2. Apply the bundle: the action `opendtu_ems.install_bundle`, or re-add the integration. The
   previous package file is kept as `.bak` beside it.
3. **Restart** Home Assistant — new helpers are only created at startup.
4. Check `sensor.ems_map_status` → must read `ok`.
5. Look at the boards once; the mapping gate card disappears by itself when everything is filled.

---

## Updating to 1.10.0

### 1. Fill the sensor mapping (the big one)

1.10.0 removes **every** foreign entity id from the package. Until the mapping is filled, the loop
cannot read a single sensor and stays in `GRID_BLIND` / `NO_BATTERY` — the boards look empty. That
is expected and it is why both boards start with a card that says so.

* Run the blueprint **OpenDTU EMS - the sensor names** (Settings → Automations & scenes →
  Blueprints → *Create script* → run it once), or
* fill the 15 `EMS source - …` helpers by hand under Settings → Devices & services → **Helpers**.

Required: grid, solar, batt SoC, batt power, and the three inverter limit entities. Everything
else is optional. See [The sensor mapping](Sensor-Mapping).

The reference ids the shipped tests run against:

| Role | Entity |
| :--- | :--- |
| grid (primary) | `sensor.shelly_3em_pro_leistung` |
| grid (backup) | `sensor.smart_meter_electric_consumption_w` |
| PV power | `sensor.solarleistung_gesamt` |
| battery SoC / power | `sensor.serialbattery_seplos_ladestand` / `sensor.serialbattery_seplos_leistung` |
| battery voltage / current | `sensor.serialbattery_seplos_dc_bus_spannung` / `sensor.venus_dc_batterie_stromstarke` |
| inverter limits | `number.hm1500_limit_nonpersistent_relative`, `number.hms1600_a_limit_nonpersistent_relative`, `number.hms1600_b_limit_nonpersistent_relative` |

### 2. Delete your hand-made template sensors

`binary_sensor.grid_export_throttling_required` and `binary_sensor.high_consumption_ac_mode` are
declared **by the package** now, with the same names (and the same `unique_id` where there was
one). If you keep your own `template:` definitions, Home Assistant logs *"entity id … is already in
use"* and the state becomes a coin toss between the two definitions.

Delete the hand-made copies. Automations and history that use them keep working — with the
exception of `Grid Export Throttling Required`, which deliberately has **no** `unique_id` (it never
had one; adding one now would create a `…_2` entity).

### 3. New helpers

| Helper | Default | What it does |
| :--- | ---: | :--- |
| `input_number.ems_open_solar_w` | 3500 W | **day start:** the array stays fully open below this PV power. 0 = no open phase |
| `input_boolean.ems_open_phase` | off | the state of that phase (armed at sunrise, released by the loop) |
| `input_text.ems_src_house_load` | – | optional: your own house-consumption sensor |

They are created at the next restart and seeded by `script.ems_set_defaults` on a fresh install. If
your installation is older, run `script.ems_set_defaults` once (or set the two values by hand).

### 4. The new day-start behaviour

If you do **not** want it, set `EMS open until solar` = 0 — then the EMS regulates from the first
watt, exactly as 1.9.0 did. Otherwise, expect the limit chip to show *"day start · array open"* in
the morning. See [How it works → Day start](How-It-Works#5-day-start--the-open-phase).

### 5. Three bugs fixed — you may notice the difference

* **Every inverter write was silently blocked.** `script.ems_apply` guards each inverter with a
  template *condition*, and the guard rendered the entity id (a non-empty string ⇒ **false**). No
  inverter was ever written, and because the write is inside `continue_on_error` nothing was
  logged. If your array appeared to ignore the EMS while `sensor.ems_limit_target` looked correct,
  this was why.
* **`sensor.ems_map_status` always read `ok`.** A `set` inside a Jinja `for` does not survive the
  loop, so the counter stayed 0 and the warning card never appeared.
* **The mapping mirrors rendered a string.** A template sensor with a `unit_of_measurement` or
  `state_class` must render a **number**, not `unknown`/`unavailable`. They render `float(0)`
  behind an availability check now.

---

## Updating to 1.9.0 (from 1.8.0 or older)

* New helpers: `EMS max charge current` (50 A) and the internal `EMS battery power baseline`.
* `sensor.ems_battery_charge_power` is `DC bus voltage × SIGNED current` when the Victron pair is
  mapped, with the BMS power as fallback. `sensor.ems_charge_power_limit` is
  `battery voltage × EMS max charge current`, capped at `EMS max charge power`.
* **The ramp guard:** an export while the charge power is still climbing is no longer read as a
  refusal, so the array is not held below what the battery can take.
* Two boards instead of one (`ems-overview`, `ems-expert`).

## Coming from 1.4.x or older

The control law changed fundamentally twice:

| Version | Change |
| :--- | :--- |
| 1.5.0 | the SoC taper was removed (it cut the array before the battery was full) and the measured export dropped out of the target (it ratcheted the array down on every ESS ramp) |
| 1.6.0 | the sign of `EMS grid bias`: it is *subtracted*, so the steady state is a small import instead of a small export |
| 1.9.0 | the ramp guard — see above |
| 1.10.0 | the sensor mapping, the day-start open phase, and the three bug fixes |

If you are on 1.4.x, expect the 1.10.0 package to be a different architecture: no entity ids inside
the package, one percentage for all inverters (no `/3` arithmetic), signed battery power, a
fail-soft mode ladder and a watchdog. Read [How it works](How-It-Works) before you update.
