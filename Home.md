# OpenDTU Zero-Export EMS â€” Documentation

Welcome to the documentation hub for **opendtu-ems**, a single-file Home Assistant package
that runs a *battery-first, zero-export* energy management loop for Hoymiles micro-inverters
controlled through [OpenDTU](https://github.com/tbnobody/OpenDTU), next to a Victron ESS and
a Seplos battery.

> **This wiki documents two lines of the EMS at the same time.** The control law changed
> fundamentally in 1.5.0, so the older documentation is *kept*, clearly marked as archived,
> instead of being deleted. Use the tables below to pick the right document.

---

## ðŸš¦ Which documentation do I need?

| Your situation | Read |
| :--- | :--- |
| You run **1.5.x** (current release) | **[Current line â€” 1.5.x](#current-line)** |
| You still run **1.4.0 or older** | **[Superseded line â€” â‰¤ 1.4.0](#superseded-line)** |
| You want to understand *why* it is built this way | [Architecture Concept Document (ACD)](Architecture-Concept-Document) |
| You want to understand *how* it works, entity by entity | [Software Design Document (SDD)](Software-Design-Document) |
| You want to see the flows and diagrams | [Workflow Diagrams](Workflow-Diagrams) |
| You want to install, tune or repair something | The [repository documents](#repo-documents) |

| I want toâ€¦ | Page |
| :--- | :--- |
| install it, verify it, test the fail-safes | [INSTALL](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md) |
| know what every helper does and how to tune it | [CONFIGURATION](https://github.com/acdcnow/opendtu-ems/blob/main/docs/CONFIGURATION.md) |
| fix a symptom ("PV is cut although the battery could take it", â€¦) | [TROUBLESHOOTING](https://github.com/acdcnow/opendtu-ems/blob/main/docs/TROUBLESHOOTING.md) |
| build the Lovelace dashboard | [DASHBOARD](https://github.com/acdcnow/opendtu-ems/blob/main/docs/DASHBOARD.md) |

---

<a id="current-line" name="current-line"></a>

## ðŸŸ¢ Current line â€” 1.5.x (battery-first)

**Release 1.5.1** Â· requires **Home Assistant 2026.9+** Â· one YAML file, 21 helpers,
7 entities, 1 script, 3 automations, 73 templates.

| Document | Contents |
| :--- | :--- |
| ðŸ“ **[Architecture Concept Document (ACD)](Architecture-Concept-Document)** | Goals and non-goals, system context, the control concept, the six design concepts, 12 architectural decisions with rationale and consequences, non-functional requirements, risks and the roadmap. |
| ðŸ§© **[Software Design Document (SDD)](Software-Design-Document)** | Deployment model, complete entity inventory, the signal and freshness model, component-by-component design with the exact formulas, the learning algorithm, the watchdog, invariants, sequence diagrams, test/CI design, release process and a traceability matrix. |
| ðŸ—ºï¸ **[Workflow Diagrams](Workflow-Diagrams)** | The GitDiagram repository map (14 components, 19 connections) plus the control cycle, the learning cycle, meter arbitration, the fail-soft ladder and the startup sequence. |

### What is new in 1.5.x

* **The measured export is gone from the control law.** The target is now purely feed
  forward â€” `house load + allowed charge power + bias` â€” so a momentary export (Victron ramp,
  a load switching off, a lagging meter) can no longer cut the array while the battery still
  has headroom. In 1.4.x any export ratcheted the array down to *house load + the charge power
  it was already taking*, which meant the charge power could never grow.
* **Charge acceptance learning** (`EMS charge allowance`): the offer is reduced to what the
  battery measurably takes when an export outlasts `EMS export grace`, reset to
  `EMS max charge power` on every discharge, and probed upwards (Ã—1.5) again after
  `EMS charge re-probe`. This is what keeps "battery first" and "never export" compatible.
* **The SoC no longer throttles the array.** `EMS SoC stop charging` (default 100 %) is the
  only remaining SoC influence, and it only stops the *offer* while the battery is measurably
  idle â€” a wrong or stuck SoC can no longer cut the array (that was the second cause of the
  1.4.x starvation).
* **The loop also runs at night** â€” no writes, but that is when the battery discharges and
  the estimate is reset.
* **Watchdog:** the stale check now also requires the mode to have been stable, so the first
  run after the `NIGHT â†’ FULL` transition cannot raise a spurious fail-safe alarm.
* **CI:** documentation links *and* heading anchors are verified (41 links), and the version
  in the package header must have a changelog section.

---

<a id="superseded-line" name="superseded-line"></a>

## ðŸ—„ï¸ Superseded line â€” â‰¤ 1.4.0 (export-feedback law)

**Releases 1.0.0 â€¦ 1.4.0** Â· Home Assistant 2026.9+ (1.3.x also ran on older releases)

These pages are kept for owners of those versions. They describe the design **before** the
battery-first rework.

| Document | Notes |
| :--- | :--- |
| ðŸ—„ï¸ **[Control law of 1.4.x and older (archived)](Archive-1.4-Control-Law)** | The export-feedback target, the SoC taper, the exact code of that era, the two failure modes that starved the battery, the symptoms to recognise and the migration steps to 1.5.x. |

> **Migrating from â‰¤ 1.4.0 to 1.5.x** means copying the new package file and deleting the two
> helpers `input_number.ems_soc_taper_from` and `input_number.ems_soc_full`. Everything else
> keeps its entity id, so dashboards, automations you wrote yourself and history survive.
> The old releases stay available under
> [Releases](https://github.com/acdcnow/opendtu-ems/releases) and in
> [CHANGELOG.md](https://github.com/acdcnow/opendtu-ems/blob/main/CHANGELOG.md).

---

## ðŸ  What the package expects

| Role | Reference installation | Requirement |
| :--- | :--- | :--- |
| Micro-inverters | HM-1500 + 2 Ã— HMS-1600 (4700 W) | a `number.<inverter>_limit_nonpersistent_relative` entity per inverter (the absolute variant lags up to ~4 minutes) |
| DTU | OpenDTU (OpenDTU-OnBattery works too, DPL off) | MQTT/HA integration up |
| Grid meter (primary) | Shelly 3EM Pro | `+ = import` |
| Grid meter (backup) | Victron smart meter | same metering point, same sign â€” it takes over automatically when the primary dies |
| Battery | Seplos 14.6 kWh, 50 A DVCC | SoC **and a signed** power sensor (`+ = charging`) |
| Charger | Victron GX with DVCC | the ESS decides the charge current; the package only decides how much PV is allowed |

Details and the entity ids to adapt: [INSTALL](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md#3-adapt-to-your-installation).

---

<a id="repo-documents" name="repo-documents"></a>

## ðŸ§° Repository documents

| File | Purpose |
| :--- | :--- |
| [packages/opendtu_ems.yaml](https://github.com/acdcnow/opendtu-ems/blob/main/packages/opendtu_ems.yaml) | everything: section 1 entity ids, 2 helpers, 3 sensors, 4 script, 5 loop, 6 watchdog, 7 boot, then NOTES Aâ€“L |
| [dashboards/ems-overview.yaml](https://github.com/acdcnow/opendtu-ems/blob/main/dashboards/ems-overview.yaml) | ready-made Lovelace view |
| [docs/INSTALL.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md) | prerequisites, install, verification, fail-safe tests, tuning order |
| [docs/CONFIGURATION.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/CONFIGURATION.md) | modes, all helpers, grid-meter arbitration, design decisions |
| [docs/DASHBOARD.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/DASHBOARD.md) | the view, the four cards, how to adapt them |
| [docs/TROUBLESHOOTING.md](https://github.com/acdcnow/opendtu-ems/blob/main/docs/TROUBLESHOOTING.md) | symptom table, fail-safe tests, the HACS message, diagnostics |
| [tests/validate_package.py](https://github.com/acdcnow/opendtu-ems/blob/main/tests/validate_package.py) | the CI suite: structure, Jinja syntax, 30 control + 6 delivery scenarios, learning checks, doc links |
| [CHANGELOG.md](https://github.com/acdcnow/opendtu-ems/blob/main/CHANGELOG.md) | every release, including the 1.5.0 control-law change |

---

## â“ HACS

HACS **cannot install this project**: it has no repository type for packages (only
`integration`, plugin/dashboard, `theme`, `template`, `python_script`, `appdaemon`), so a
custom-repository entry always ends in
*"Repository structure for vX.Y.Z is not compliant"*. The install is a file copy; HACS is only
used for the four dashboard cards. See
[TROUBLESHOOTING â†’ HACS: Repository structure is not compliant](https://github.com/acdcnow/opendtu-ems/blob/main/docs/TROUBLESHOOTING.md#hacs-repository-structure-is-not-compliant).

## âš ï¸ Safety

This package controls real hardware and switches power. Keep a **low persistent limit** on
every inverter as a hardware backstop (OpenDTU â†’ Inverter â†’ Limit) and run the fail-safe tests
in [INSTALL Â§7](https://github.com/acdcnow/opendtu-ems/blob/main/docs/INSTALL.md#7-fail-safe-tests)
before trusting the system. Nobody but you is responsible for your installation, your cabling
ratings and your grid connection rules.
