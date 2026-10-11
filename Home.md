# OpenDTU Zero-Export EMS — Documentation

Welcome to the documentation hub for **opendtu-ems**, a single-file Home Assistant package
that runs a *battery-first, zero-export* energy management loop for Hoymiles micro-inverters
controlled through [OpenDTU](https://github.com/tbnobody/OpenDTU), next to a Victron ESS and
a Seplos battery.

**Current release: 1.9.0** · requires **Home Assistant 2026.9+** · GPL-3.0

---

## 🚦 Start here

| Your question | Read |
| :--- | :--- |
| **What does it do, and how?** | **[What it does and how it works](How-It-Works)** — the one-page story: behaviour, control law, learning, mode ladder, entities, tuning |
| *Why* is it built this way? | [Architecture Concept Document (ACD)](Architecture-Concept-Document) — goals, system context, concepts, decisions, risks |
| *How* does it work, entity by entity? | [Software Design Document (SDD)](Software-Design-Document) — inventory, exact formulas, learning algorithm, invariants, sequences, tests |
| Show me the flows | [Workflow Diagrams](Workflow-Diagrams) — the GitDiagram repository map and every runtime flow |
| I want to install, tune or repair something | [Repository documents](#-repository-documents) below |
| I run an older release (≤ 1.8.0) | [Changelog archive](Changelog-Archive) |

---

## 🟢 Current line — 1.9.x (battery-first)

**Release 1.9.0** · one YAML package (1626 lines, **91 Jinja templates**) · **25 helpers**
(5 switches, 18 numbers, 2 date/times) · **9 entities** (8 sensors + 1 binary sensor) ·
2 scripts · 3 automations · 2 dashboards.

| Document | Contents |
| :--- | :--- |
| 📘 **[What it does and how it works](How-It-Works)** | The behaviour table, what the package expects from your installation, the control law, the charge-acceptance learning incl. the 1.9.0 ramp guard, the write gate, the mode ladder, the watchdog, the entities and a five-minute tuning guide. |
| 📐 **[Architecture Concept Document (ACD)](Architecture-Concept-Document)** | Goals and non-goals, system context, the control concept, the six design concepts, the architectural decisions with rationale and consequences, non-functional requirements, risks and the roadmap. |
| 🧩 **[Software Design Document (SDD)](Software-Design-Document)** | Deployment model, complete entity inventory, the signal and freshness model, component-by-component design with the exact formulas, the learning algorithm, the watchdog, invariants, sequence diagrams, test/CI design, release process and a traceability matrix. |
| 🗺️ **[Workflow Diagrams](Workflow-Diagrams)** | The GitDiagram repository map (15 components, 15 connections) plus the control cycle, the learning cycle, meter arbitration, the fail-soft ladder, startup and fault flows. |

### What is new in 1.9.0

* **The array is no longer held below what the battery can take while the ESS is still ramping.**
  An export that outlasts `EMS export grace` only counts as *"the battery refuses the offer"* once
  the charge power has **stopped rising**. Before 1.9.0 a Victron ramp was read as a refusal, the
  learned allowance was latched below the battery's real acceptance and the array stayed cut while
  the battery was nowhere near its charge limit — *"the solar power is set down even when the
  battery is not charging to its limit"*. See
  [How the learning works](How-It-Works#43-the-learning--and-the-190-ramp-guard).
* **Dynamic charge power from the Victron DC bus.** `sensor.ems_battery_charge_power` is
  `DC bus voltage × SIGNED battery current` (Seplos power as fallback) and
  `sensor.ems_charge_power_limit` is `battery voltage × EMS max charge current`, capped at
  `EMS max charge power`. A **negative** current means discharge and never curtails the array.
* **Two new helpers:** `input_number.ems_max_charge_current` (default 50 A) and the internal
  `input_number.ems_bat_prev` (the baseline of the current export episode).
* **Two dashboards instead of one:** `ems-overview.yaml` (everyday) and `ems-expert.yaml`
  (diagnostics and the tuning controls, revealed only while `input_boolean.ems_expert_mode` is on).
  The HACS integration installs both.
* **A day simulation in CI:** `tests/simulate_day.py` renders the real templates at 10 s
  resolution for a `day` and a `cloud` scenario and asserts that PV is not curtailed while the
  battery is below its limit.

> **Updating to 1.9.0** needs no entity-id surgery — helpers were only *added*. Apply the new
> package (`opendtu_ems.install_bundle` or copy the file) and restart. `EMS max charge power`
> keeps working as before; set `EMS max charge current` to your DVCC limit if 50 A is not it.

Older release notes: [Changelog archive (1.8.0 and older)](Changelog-Archive) ·
[CHANGELOG.md](https://github.com/acdcnow/opendtu-ems/blob/main/CHANGELOG.md) in the repository.

---

## 🗄 Superseded line — ≤ 1.4.0 (export-feedback law)

**Releases 1.0.0 … 1.4.0** · Home Assistant 2026.9+ (1.3.x also ran on older releases)

The control law changed fundamentally in 1.5.0. The old design is kept, clearly marked as
archived, for owners of those versions.

| Document | Notes |
| :--- | :--- |
| 🗄️ **[Control law of 1.4.x and older (archived)](Archive-1.4-Control-Law)** | The export-feedback target, the SoC taper, the exact code of that era, the two failure modes that starved the battery, the symptoms to recognise and the migration steps to 1.5.x. |
| 🗄️ **[Changelog archive](Changelog-Archive)** | Every release from 1.8.0 back to 1.0.0, unchanged and with its original date. |

> **Migrating from ≤ 1.4.0 to the current line** means copying the new package file and deleting
> the two helpers `input_number.ems_soc_taper_from` and `input_number.ems_soc_full`. Everything
> else keeps its entity id, so dashboards, your own automations and history survive. The old
> releases stay available under [Releases](https://github.com/acdcnow/opendtu-ems/releases).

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

Details and the entity ids to adapt: [INSTALL](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md).

---

## 🧰 Repository documents

| File | Purpose |
| :--- | :--- |
| [packages/opendtu_ems.yaml](https://github.com/acdcnow/opendtu-ems/blob/main/packages/opendtu_ems.yaml) | everything: section 1 entity ids, 2 helpers, 3 sensors, 4 scripts (write + defaults), 5 loop, 6 watchdog, 7 boot, then NOTES A–L |
| [custom_components/opendtu_ems](https://github.com/acdcnow/opendtu-ems/tree/main/custom_components/opendtu_ems) | the HACS integration (1.9.0): installs the package and both dashboards, brand images, safe update rules |
| [dashboards/ems-overview.yaml](https://github.com/acdcnow/opendtu-ems/blob/main/dashboards/ems-overview.yaml) | ready-made everyday Lovelace view |
| [dashboards/ems-expert.yaml](https://github.com/acdcnow/opendtu-ems/blob/main/dashboards/ems-expert.yaml) | diagnostics and tuning view, gated on `input_boolean.ems_expert_mode` |
| [docs/INSTALL.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md) | prerequisites, install, verification, fail-safe tests, tuning order |
| [docs/CONFIGURATION.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/CONFIGURATION.md) | modes, all helpers, grid-meter arbitration, design decisions |
| [docs/DASHBOARD.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/DASHBOARD.md) | the two views, the four cards, how to adapt them |
| [docs/TROUBLESHOOTING.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/TROUBLESHOOTING.md) | symptom table, fail-safe tests, the HACS message, diagnostics |
| [tests/validate_package.py](https://github.com/acdcnow/opendtu-ems/blob/main/tests/validate_package.py) | the CI suite: structure, Jinja syntax, 35 control + 6 delivery scenarios, learning checks, doc links, doc entity ids |
| [tests/validate_integration.py](https://github.com/acdcnow/opendtu-ems/blob/main/tests/validate_integration.py) | the integration suite: manifest, hacs.json, brand sizes, translations, install rules |
| [tests/simulate_day.py](https://github.com/acdcnow/opendtu-ems/blob/main/tests/simulate_day.py) | 10 s-resolution day simulation on the real templates (`day` and `cloud`) |
| [CHANGELOG.md](https://github.com/acdcnow/opendtu-ems/blob/main/CHANGELOG.md) | the current release line |

---

## ❓ HACS

HACS **can install this project** — as an **integration**: since v1.5.2 the repository ships
`custom_components/opendtu_ems/`, a small integration that installs the YAML package and both
dashboard views into the config folder and keeps them up to date. The EMS itself stays the one YAML
file it always was; the integration only delivers it.

1. HACS → ⋮ → *Custom repositories* → this repository, type **Integration**
2. Download the latest **release** (HACS installs releases, not the branch)
3. Restart, then *Add integration* → **OpenDTU Zero-Export EMS** → confirm
4. Add the `packages:` line it asks for (once) and restart again

Adding the repository with the type **Dashboard**/plugin still fails: a plugin must be a JavaScript
frontend file, and this is not one. That is what *"Repository structure for vX.Y.Z is not
compliant"* means, and why the version in the message matters — HACS validates the newest release.
See
[TROUBLESHOOTING → HACS: Repository structure is not compliant](https://github.com/acdcnow/opendtu-ems/blob/main/docs/TROUBLESHOOTING.md#hacs-repository-structure-is-not-compliant)
and [Install with HACS](https://github.com/acdcnow/opendtu-ems#install-with-hacs).

HACS is of course still the source for the four dashboard cards.

## ⚠️ Safety

This package controls real hardware and switches power. Keep a **low persistent limit** on every
inverter as a hardware backstop (OpenDTU → Inverter → Limit) and run the fail-safe tests in
[INSTALL](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md) before trusting the
system. Nobody but you is responsible for your installation, your cabling ratings and your grid
connection rules.
