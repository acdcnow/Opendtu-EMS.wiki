# Installation

The EMS is **one YAML package**. The HACS integration exists only to install and update it
(and the two dashboards and the blueprint). If you prefer, you can copy the files by hand.

---

## 1. Check the prerequisites

| # | Requirement | How to check |
| :--- | :--- | :--- |
| 1 | Home Assistant **2026.10.1+** | Settings → About |
| 2 | `packages:` enabled | step 3 below |
| 3 | one `number.<inverter>_limit_nonpersistent_relative` per inverter | Developer tools → States |
| 4 | a grid meter that is **positive while importing** | switch on a big load and compare |
| 5 | battery **SoC** *and* a **signed** power sensor (**positive = charging**) | Developer tools → States while charging |
| 6 | a Victron ESS with DVCC max charge current configured | Victron GX → DVCC |
| 7 | a **low persistent limit** on every inverter | OpenDTU → Inverter → Limit |
| 8 | the old automation this package replaces | **disable** it — never let two automations write the limits |

### 1.1 The battery power sign decides between charging and exporting

```jinja
{# must be POSITIVE while the battery charges #}
{{ states('sensor.serialbattery_seplos_leistung') }}
```

With the wrong sign the loop would read a *discharge* as *charging* and drive the inverters to
full output. If your sensor has the other convention, map the Victron pair instead (the package
uses `DC bus voltage × SIGNED current` when it is available) or negate the sensor with a template.

### 1.2 An offline inverter should become `unavailable`

Switch one inverter off in the OpenDTU web UI and watch its limit entity. If it goes
`unavailable`, the EMS automatically redistributes its share to the remaining inverters. If it
keeps its last value, the EMS cannot see the loss — add the optional per-inverter power sensors
(see [Reference → optional mapping entries](Reference#optional-entries-that-change-behaviour)).

---

## 2. Install the package

### 2.1 With HACS (recommended)

1. HACS → ⋮ (top right) → **Custom repositories**
2. `https://github.com/acdcnow/opendtu-ems`, type **Integration** → *Add*
3. Search for **OpenDTU Zero-Export EMS** → **Download**
4. **Restart** Home Assistant
5. Settings → Devices & services → **Add integration** → **OpenDTU Zero-Export EMS** → confirm

The integration writes:

| File | Target |
| :--- | :--- |
| `packages/opendtu_ems.yaml` | `<config>/packages/opendtu_ems.yaml` |
| `ems-overview.yaml`, `ems-expert.yaml` | `<config>/opendtu_ems/` |
| `ems_map_sensors.yaml` | `<config>/blueprints/script/opendtu_ems/` |

It never overwrites a file you edited (that one becomes `.bak` beside it), and reports its state
in `sensor.ems_bundle`. The action `opendtu_ems.install_bundle` re-applies a newer bundle by hand.

### 2.2 By hand

Copy `packages/opendtu_ems.yaml` to `<config>/packages/`, the two dashboards to
`<config>/opendtu_ems/` (or import them via *Edit dashboard → Raw configuration editor*), and the
blueprint to `<config>/blueprints/script/opendtu_ems/`.

---

## 3. Enable `packages:` (once)

`configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

If a `homeassistant:` block already exists, **merge** the key into it — a second `homeassistant:`
block is not allowed. Then **restart** Home Assistant: helpers are only created at startup.

---

## 4. Fill the sensor mapping

The package contains **no foreign entity id**. Every sensor it reads is named in one of 15
`input_text` helpers — the *sensor mapping*.

* easiest: Settings → Automations & scenes → **Blueprints** → *OpenDTU EMS - the sensor names* →
  **Create script** → run it once (entity pickers ask for every name), or
* by hand: Settings → Devices & services → **Helpers** → the `EMS source - …` rows.

`sensor.ems_map_status` reads **`ok`** when everything required is filled, otherwise
*"N required source(s) missing"* and its attributes name the gaps. Until then the loop cannot
read a single sensor and stays in `GRID_BLIND` / `NO_BATTERY` — an empty dashboard is the normal
state right after an update, not a broken one.

Full details: **[The sensor mapping](Sensor-Mapping)**.

---

## 5. The hardware backstop (do not skip)

Everything above is software that has to be *running*. Set a **low persistent limit** on every
inverter in the OpenDTU web UI (Inverter → Limit). That is what the inverter falls back to when
no non-persistent limit is in force: after a reboot, when the DTU is offline, or when the limit
expires.

**Hoymiles firmware 2.0.4** forgets a non-persistent limit after roughly four minutes and then
reports 100 %. Use **1.1.12** or newer (but not 2.0.4). The loop re-asserts the limit every
180 s, which papers over it — but only while Home Assistant runs.

---

## 6. First start

1. `sensor.ems_mode` is `STARTING` for `EMS start grace` seconds (120 s by default). Nothing is
   written during that time, so a half-booted ESS cannot be driven wrong.
2. Then it becomes `NIGHT` (sun down, no PV) or `FULL`.
3. `automation.opendtu_ems_boot` raises a persistent notification while the sensor mapping is
   incomplete, and dismisses it by itself once `sensor.ems_map_status` is `ok`.
4. On the very first start the documented defaults are applied automatically
   (`script.ems_set_defaults`), because Home Assistant creates an `input_number` without an
   `initial` value at its **minimum** — an unseeded installation would run with 0 W of charge
   power and never charge from PV.

Then check the boards: **[Dashboards](Dashboards)**.
