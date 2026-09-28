# OpenDTU Zero-Export EMS — Documentation

Welcome to the documentation hub for **opendtu-ems**, a single-file Home Assistant package
that runs a *battery-first, zero-export* energy management loop for Hoymiles micro-inverters
controlled through [OpenDTU](https://github.com/tbnobody/OpenDTU), next to a Victron ESS and
a Seplos battery.

> **This wiki documents two lines of the EMS at the same time.** The control law changed
> fundamentally in 1.5.0, so the older documentation is *kept*, clearly marked as archived,
> instead of being deleted. Use the tables below to pick the right document.

---

## 🚦 Which documentation do I need?

| Your situation | Read |
| :--- | :--- |
| You run **1.7.x** (current release) | **[Current line — 1.7.x](#-current-line--17x-battery-first)** |
| You still run **1.4.0 or older** | **[Superseded line — ≤ 1.4.0](#-superseded-line---140-export-feedback-law)** |
| You want to understand *why* it is built this way | [Architecture Concept Document (ACD)](Architecture-Concept-Document) |
| You want to understand *how* it works, entity by entity | [Software Design Document (SDD)](Software-Design-Document) |
| You want to see the flows and diagrams | [Workflow Diagrams](Workflow-Diagrams) |
| You want to install, tune or repair something | The [repository documents](#-repository-documents) |

| I want to… | Page |
| :--- | :--- |
| install it, verify it, test the fail-safes | [INSTALL](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md) |
| know what every helper does and how to tune it | [CONFIGURATION](https://github.com/acdcnow/opendtu-ems/blob/main/docs/CONFIGURATION.md) |
| fix a symptom ("PV is cut although the battery could take it", …) | [TROUBLESHOOTING](https://github.com/acdcnow/opendtu-ems/blob/main/docs/TROUBLESHOOTING.md) |
| build the Lovelace dashboard | [DASHBOARD](https://github.com/acdcnow/opendtu-ems/blob/main/docs/DASHBOARD.md) |

---

## 🟢 Current line — 1.7.x (battery-first)

**Release 1.7.0** · requires **Home Assistant 2026.9+** · one YAML file, 22 helpers,
7 entities, 2 scripts, 3 automations, 75 templates.

| Document | Contents |
| :--- | :--- |
| 📐 **[Architecture Concept Document (ACD)](Architecture-Concept-Document)** | Goals and non-goals, system context, the control concept, the six design concepts, 12 architectural decisions with rationale and consequences, non-functional requirements, risks and the roadmap. |
| 🧩 **[Software Design Document (SDD)](Software-Design-Document)** | Deployment model, complete entity inventory, the signal and freshness model, component-by-component design with the exact formulas, the learning algorithm, the watchdog, invariants, sequence diagrams, test/CI design, release process and a traceability matrix. |
| 🗺️ **[Workflow Diagrams](Workflow-Diagrams)** | The GitDiagram repository map (14 components, 19 connections) plus the control cycle, the learning cycle, meter arbitration, the fail-soft ladder and the startup sequence. |

### What is new in 1.7.0

* **Automatic mode is a switch.** The manual override used to be the magic value `-1` in
  `EMS manual limit`; it is now `input_boolean.ems_automatic` — **on** (default) = the loop
  regulates, **off** = manual override. `input_number.ems_manual_pct` became a plain `0…100`
  helper (`min: 0`, default `0` = inverters off) and is ignored while automatic mode is on.
  The precedence is unchanged: a manual override wins over every sensor *and* over the
  fail-safe ladder, freezes the charge-allowance learning and stands the watchdog down.
  `script.ems_set_defaults` now switches automatic mode back on as well, and the ready-made
  dashboard gained the switch.
* **The percentage is clamped in the law.** The limit template evaluates
  `[[manual, 0] | max, 100] | min`, so a stale or out-of-range helper value can no longer
  produce a negative percentage that the write gate would then silently reject.

> **Updating to 1.7.0** needs no entity-id surgery: one helper was *added*
> (`input_boolean.ems_automatic`) and none was renamed. Run `opendtu_ems.install_bundle`
> (or copy the file) and restart. The new switch comes up **on**, so nothing changes by itself;
> a leftover `-1` in `EMS manual limit` is clamped to `0` by Home Assistant and is harmless
> while automatic mode is on. If you deliberately want to write a fixed percentage, turn
> `EMS automatic mode` off first — the manual value alone no longer does it.

### What is new in 1.6.0

* **The grid bias had the wrong sign.** It was *added* to the target, so the loop settled at
  `-(push + bias)` — a permanent **export** of about `EMS grid bias` watts: the opposite of the
  goal "never export" and of what the helper description promised, and raising the bias made
  that export bigger instead of safer. It is now **subtracted**, so the steady state is a small
  grid **import**: `target = house load + max(allowance, battery power) - bias`. With the
  reference defaults the limit moves from 3258 W (69.3 %) to **3218 W (68.5 %)** and the grid
  from -20 W to **+20 W**. The learning, the tolerance band and the fail-safe ladder are
  unchanged.
* **A fresh installation starts with workable helpers.** Home Assistant creates an
  `input_number` without `initial` at its *minimum* and only restores a value that already
  exists, so every tuning helper started at 0 W / 0 s / 1 %, the offer became 0 W and the array
  only ever covered the house load. `initial` is not the answer — it overrides the restore and
  would reset the tuning and the learned allowance on every restart — so
  `script.ems_set_defaults` holds the documented defaults and
  `automation.opendtu_ems_boot` calls it **once**, on the first start after the installation.
  Installations created before 1.6.0 that were never set by hand are reported by a
  *no charge power configured* notification while `EMS max charge power` is 0 W.
* **`binary_sensor.ems_degraded` no longer alarms in a standby state.** The "which meter is in
  use" clause is only judged while the mode is `FULL`, so both meters going stale at `NIGHT` no
  longer raises a problem alarm — which NOTES §K and the v1.3.0 changelog promised all along.

> **Updating from 1.5.x to 1.6.0** needs no file surgery: no entity id and no helper changed its
> name. Two things behave differently. The array produces `bias` watts less than before (that is
> the point: the grid bias is now a real import), and the helpers are seeded automatically only on
> a *fresh* installation. Check `input_number.ems_max_charge_power` and
> `input_number.ems_grid_bias` against the README table, and run `script.ems_set_defaults` once if
> the `charge_push` attribute of `sensor.ems_limit_target` stays 0 while the sun is up.

### What is new in 1.5.x

* **The measured export is gone from the control law.** The target is now purely feed
  forward — the house load plus the allowed charge power, with the `EMS grid bias` margin
  (*subtracted* since 1.6.0) — so a momentary export (Victron ramp,
  a load switching off, a lagging meter) can no longer cut the array while the battery still
  has headroom. In 1.4.x any export ratcheted the array down to *house load + the charge power
  it was already taking*, which meant the charge power could never grow.
* **Charge acceptance learning** (`EMS charge allowance`): the offer is reduced to what the
  battery measurably takes when an export outlasts `EMS export grace`, reset to
  `EMS max charge power` on every discharge, and probed upwards (×1.5) again after
  `EMS charge re-probe`. This is what keeps "battery first" and "never export" compatible.
* **The SoC no longer throttles the array.** `EMS SoC stop charging` (default 100 %) is the
  only remaining SoC influence, and it only stops the *offer* while the battery is measurably
  idle — a wrong or stuck SoC can no longer cut the array (that was the second cause of the
  1.4.x starvation).
* **The loop also runs at night** — no writes, but that is when the battery discharges and
  the estimate is reset.
* **Watchdog:** the stale check now also requires the mode to have been stable, so the first
  run after the `NIGHT → FULL` transition cannot raise a spurious fail-safe alarm.
* **CI:** documentation links *and* heading anchors are verified (50 links), the version in the
  package header must have a changelog section, and the defaults script, the first-start seeding
  and the degraded sensor have their own guards.

---

## 🗄 Superseded line — ≤ 1.4.0 (export-feedback law)

**Releases 1.0.0 … 1.4.0** · Home Assistant 2026.9+ (1.3.x also ran on older releases)

These pages are kept for owners of those versions. They describe the design **before** the
battery-first rework.

| Document | Notes |
| :--- | :--- |
| 🗄️ **[Control law of 1.4.x and older (archived)](Archive-1.4-Control-Law)** | The export-feedback target, the SoC taper, the exact code of that era, the two failure modes that starved the battery, the symptoms to recognise and the migration steps to 1.5.x. |

> **Migrating from ≤ 1.4.0 to 1.5.x** means copying the new package file and deleting the two
> helpers `input_number.ems_soc_taper_from` and `input_number.ems_soc_full`. Everything else
> keeps its entity id, so dashboards, automations you wrote yourself and history survive.
> The old releases stay available under
> [Releases](https://github.com/acdcnow/opendtu-ems/releases) and in
> [CHANGELOG.md](https://github.com/acdcnow/opendtu-ems/blob/main/CHANGELOG.md).

---

## 🏠 What the package expects

| Role | Reference installation | Requirement |
| :--- | :--- | :--- |
| Micro-inverters | HM-1500 + 2 × HMS-1600 (4700 W) | a `number.<inverter>_limit_nonpersistent_relative` entity per inverter (the absolute variant lags up to ~4 minutes) |
| DTU | OpenDTU (OpenDTU-OnBattery works too, DPL off) | MQTT/HA integration up |
| Grid meter (primary) | Shelly 3EM Pro | `+ = import` |
| Grid meter (backup) | Victron smart meter | same metering point, same sign — it takes over automatically when the primary dies |
| Battery | Seplos 14.6 kWh, 50 A DVCC | SoC **and a signed** power sensor (`+ = charging`) |
| Charger | Victron GX with DVCC | the ESS decides the charge current; the package only decides how much PV is allowed |

Details and the entity ids to adapt: [INSTALL](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md#3-adapt-to-your-installation).

---

## 🧰 Repository documents

| File | Purpose |
| :--- | :--- |
| [packages/opendtu_ems.yaml](https://github.com/acdcnow/opendtu-ems/blob/main/packages/opendtu_ems.yaml) | everything: section 1 entity ids, 2 helpers, 3 sensors, 4 scripts (write + defaults), 5 loop, 6 watchdog, 7 boot, then NOTES A–L |
| [custom_components/opendtu_ems](https://github.com/acdcnow/opendtu-ems/tree/main/custom_components/opendtu_ems) | the HACS integration (v1.7.0): installs the package, brand images, safe update rules |
| [dashboards/ems-overview.yaml](https://github.com/acdcnow/opendtu-ems/blob/main/dashboards/ems-overview.yaml) | ready-made Lovelace view |
| [docs/INSTALL.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md) | prerequisites, install, verification, fail-safe tests, tuning order |
| [docs/CONFIGURATION.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/CONFIGURATION.md) | modes, all helpers, grid-meter arbitration, design decisions |
| [docs/DASHBOARD.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/DASHBOARD.md) | the view, the four cards, how to adapt them |
| [docs/TROUBLESHOOTING.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/TROUBLESHOOTING.md) | symptom table, fail-safe tests, the HACS message, diagnostics |
| [tests/validate_package.py](https://github.com/acdcnow/opendtu-ems/blob/main/tests/validate_package.py) | the CI suite: structure, Jinja syntax, 32 control + 6 delivery scenarios, learning checks, doc links, doc entity ids |
| [tests/validate_integration.py](https://github.com/acdcnow/opendtu-ems/blob/main/tests/validate_integration.py) | the integration suite: manifest, hacs.json, brand sizes, translations, install rules |
| [CHANGELOG.md](https://github.com/acdcnow/opendtu-ems/blob/main/CHANGELOG.md) | every release, including the 1.5.0 and 1.6.0 control-law changes and the 1.7.0 automatic-mode switch |

---

## ❓ HACS

HACS **can install this project** — as an **integration**, since **v1.5.2** the repository ships
`custom_components/opendtu_ems/`: a small integration that installs the YAML package (and the
dashboard view) into the config folder and keeps it up to date. The EMS itself stays the one YAML
file it always was; the integration only delivers it.

1. HACS → ⋮ → *Custom repositories* → this repository, type **Integration**
2. Download the latest **release** (HACS installs releases, not the branch)
3. Restart, then *Add integration* → **OpenDTU Zero-Export EMS** → confirm
4. Add the `packages:` line it asks for (once) and restart again

Adding the repository with the type **Dashboard**/plugin still fails: a plugin must be a
JavaScript frontend file, and this is not one. That is what
*"Repository structure for vX.Y.Z is not compliant"* means, and why the version in the message
matters — HACS validates the newest release. See
[TROUBLESHOOTING → HACS: Repository structure is not compliant](https://github.com/acdcnow/opendtu-ems/blob/main/docs/TROUBLESHOOTING.md#hacs-repository-structure-is-not-compliant)
and [Install with HACS](https://github.com/acdcnow/opendtu-ems#install-with-hacs).

HACS is of course still the source for the four dashboard cards.

## ⚠️ Safety

This package controls real hardware and switches power. Keep a **low persistent limit** on
every inverter as a hardware backstop (OpenDTU → Inverter → Limit) and run the fail-safe tests
in [INSTALL §7](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md#7-fail-safe-tests)
before trusting the system. Nobody but you is responsible for your installation, your cabling
ratings and your grid connection rules.
