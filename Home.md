# OpenDTU Zero-Export EMS

A **single-file Home Assistant package** that runs a *battery-first, zero-export* energy
management loop for Hoymiles micro-inverters driven by [OpenDTU](https://github.com/tbnobody/OpenDTU)
(OpenDTU-OnBattery works too), next to a Victron ESS and a Seplos battery.

**Release 1.10.0** · Home Assistant **2026.10.1+** · GPL-3.0

---

## The idea in four lines

1. **Battery first.** The array may produce everything the *house load plus the battery charge
   power* needs — never "everything the sun gives".
2. **Never export.** The loop aims at a small grid **import** (`EMS grid bias`, +20 W by default),
   so the export boundary is never touched.
3. **Learn, don't guess.** Only when a *lasting* export proves that the battery cannot take what
   it is offered is the array cut back — and only down to what the battery is measurably taking.
4. **Fail safe.** No battery data → pure zero export. No grid data → a low fixed limit. No
   inverter → nothing is written and you are told. A watchdog re-asserts the fail-safe limit if
   the loop ever stops.

## Where to start

| Your question | Page |
| :--- | :--- |
| What does it do, exactly? | **[How it works](How-It-Works)** |
| How do I install it? | **[Installation](Installation)** |
| What are those `EMS source - …` helpers? | **[The sensor mapping](Sensor-Mapping)** |
| Why was my array cut? Why is it *not* cut? | **[The charge-allowance learning](Charge-Allowance)** |
| Which entity does what? | **[Reference](Reference)** |
| Something is wrong. | **[Troubleshooting](Troubleshooting)** |
| I am coming from 1.9.x / 1.8.x | **[Upgrading](Upgrading)** |

## The 1.10.0 changes in one screen

| Change | Why it matters |
| :--- | :--- |
| **The sensor mapping.** 15 `input_text` helpers hold every foreign entity id; a shipped blueprint asks for them. | A renamed sensor is now **one field** instead of ~60 occurrences in the package and both dashboards. Renaming a sensor can no longer silently break the loop. |
| **The day-start open phase.** At sunrise the array is held at 100 % until there is something to throttle. | The morning is no longer capped at "house load + charge need" while the battery still has headroom, so the pack charges as fast as the sun allows and no PV is thrown away. See [How it works → Day start](How-It-Works#5-day-start--the-open-phase). |
| **Two diagnostic flags** moved into the package (`Grid Export Throttling Required`, `High Consumption AC Mode`) with unchanged entity ids. | They were hand-made template sensors before; nothing that used them has to change. Neither one takes part in the control law. |
| **An optional house-load mapping** (`EMS source - house consumption`). | Your own consumption sensor is used for the two flags and the boards instead of the calculated `solar + grid − battery`. Display only — the control law never reads it. |
| **Three real bugs fixed** in the loop (see the [CHANGELOG](https://github.com/acdcnow/opendtu-ems/blob/main/CHANGELOG.md)). | Every inverter write was silently blocked by a template condition, `sensor.ems_map_status` always reported `ok`, and the mapping mirrors rendered a string where a number is required. |

## What you need

| | |
| :--- | :--- |
| Home Assistant | 2026.10.1 or newer, with `packages:` enabled in `configuration.yaml` |
| Inverters | one `number.<inverter>_limit_nonpersistent_relative` entity per micro-inverter |
| Grid meter | a Shelly 3EM Pro (reference) or anything else publishing W; a second meter can act as a live backup |
| Battery | SoC **and** a *signed* power sensor (`+ = charging`); a Victron ESS with DVCC is the reference |
| OpenDTU | 1.1.12 recommended — **avoid Hoymiles firmware 2.0.4**, it forgets non-persistent limits after ~4 minutes |

## Whistle-stop install

1. HACS → ⋮ → **Custom repositories** → `https://github.com/acdcnow/opendtu-ems`, type
   **Integration** → *Add* → search *OpenDTU Zero-Export EMS* → **Download** → restart.
2. Settings → Devices & services → *Add integration* → **OpenDTU Zero-Export EMS** → confirm.
   It installs `packages/opendtu_ems.yaml`, both dashboards and the blueprint.
3. Add `homeassistant: packages: !include_dir_named packages` to `configuration.yaml` **once**,
   then restart.
4. Run the blueprint **OpenDTU EMS - the sensor names** (or fill the helpers by hand) until
   `sensor.ems_map_status` reads `ok`.
5. Set a **low persistent limit** on every inverter in the OpenDTU web UI — that is the hardware
   backstop if Home Assistant is ever down.

Details, including what happens when something is missing: **[Installation](Installation)**.
