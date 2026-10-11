# Workflow Diagrams

> Applies to **1.9.x** (current line). The design behind the pictures is in the
> [Architecture Concept Document](Architecture-Concept-Document); the component-level detail
> is in the [Software Design Document](Software-Design-Document); the one-page story is in
> [What it does and how it works](How-It-Works).

---

## 1. Repository architecture (GitDiagram)

Generated with **[GitDiagram](https://gitdiagram.com/acdcnow/opendtu-ems)** —
**15 components, 15 connections** (regenerated 11 Oct 2026 for the 1.9.x line).

> **Provenance note.** GitDiagram indexes the **default branch** (`main`) — the current 1.9.x
> line — and reports **5 source files read** (the Python of the HACS integration) with
> *"14/15 connections with evidence"*. The EMS itself is a **YAML package**, so its internals
> cannot be parsed by the tool. The map is therefore a **two-level** view: the integration half
> (bundle delivery and setup) comes from source, the EMS half (groups, components, data flows)
> from the README. GitDiagram says so itself: *"the package and dashboard implementations are
> present in the tree but were not sampled, so their internal calls are not inferred."*
> The authoritative wiring of the runtime is §4–§7 of this page and
> [SDD §2](Software-Design-Document#2-runtime-model).

```mermaid
flowchart TD

subgraph group_control["Energy control"]
  node_measurements["Energy measurements<br/>[opendtu_ems.yaml]"]
  node_acceptance["Charge learning<br/>[opendtu_ems.yaml]"]
  node_safety["Fail-safe modes<br/>[opendtu_ems.yaml]"]
  node_target["PV target control<br/>[opendtu_ems.yaml]"]
  node_inverters["Inverter limits<br/>[opendtu_ems.yaml]"]
  node_watchdog["Control watchdog<br/>[opendtu_ems.yaml]"]
  node_overview["Overview dashboard<br/>[ems-overview.yaml]"]
  node_expert["Expert dashboard<br/>[ems-expert.yaml]"]
end

subgraph group_delivery["Bundle delivery"]
  node_bundle["Bundle installer<br/>[bundle.py]"]
  node_bundled["Bundled files"]
end

subgraph group_integration["HA integration"]
  node_setup["Setup flow<br/>[config_flow.py]"]
  node_integration["Integration setup<br/>[__init__.py]"]
  node_status["Bundle status sensor<br/>[sensor.py]"]
  node_notifications["Setup notifications<br/>[__init__.py]"]
end

node_ha(("Home Assistant"))

node_ha -->|"runs package"| node_measurements
node_measurements -->|"informs learning"| node_acceptance
node_measurements -->|"determines mode"| node_safety
node_acceptance -->|"sets allowance"| node_target
node_safety -->|"constrains output"| node_target
node_target -->|"writes limits"| node_inverters
node_watchdog -->|"reasserts safe limit"| node_inverters
node_ha -->|"configures integration"| node_setup
node_setup -->|"creates entry"| node_integration
node_integration -->|"runs installer"| node_bundle
node_bundle -->|"installs files"| node_bundled
node_bundle -->|"provides runtime data"| node_status
node_integration -->|"reports install state"| node_notifications

node_ha -.->|"displays status"| node_overview
node_ha -.->|"displays diagnostics"| node_expert

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_measurements,node_acceptance,node_safety,node_target,node_inverters,node_watchdog,node_overview,node_expert toneBlue
class node_bundle,node_bundled toneAmber
class node_setup,node_integration,node_status,node_notifications toneMint
class node_ha toneIndigo
```

**Reading the map.** The dashed edges from *Home Assistant* are the two dashboards — the
observability half, and the only place the two views differ. The solid chain
*Energy measurements → Charge learning → PV target control → Inverter limits* is the runtime,
with `Fail-safe modes` constraining the target beside it: that is the whole design in four
arrows. *Bundle delivery* and *HA integration* are what makes HACS work — they ship
`opendtu_ems.yaml`, `ems-overview.yaml` and `ems-expert.yaml`, report their state through the
bundle status sensor and speak through the setup notifications. The `Control watchdog`
re-asserts a safe limit independently of the loop.

---

## 2. Mode state machine (fail-soft ladder)

The evaluation order is the safety priority: an unknown *export* state before comfort data,
the actuator before calculations.

```mermaid
stateDiagram-v2
  [*] --> Evaluate
  Evaluate --> OFF: kill switch off
  Evaluate --> STARTING: < EMS start grace since HA start
  Evaluate --> NIGHT: sun below horizon AND solar < 200 W
  Evaluate --> DTU_BLIND: capacity == 0
  Evaluate --> GRID_BLIND: no grid reading OR no solar reading
  Evaluate --> NO_BATTERY: battery data missing / stale / implausible
  Evaluate --> FULL: otherwise

  STARTING --> FULL: grace elapsed and sensors ready
  NIGHT --> FULL: sunrise (PV > 200 W)
  DTU_BLIND --> FULL: an inverter entity is readable again
  GRID_BLIND --> FULL: a grid reading and a solar reading are back
  NO_BATTERY --> FULL: battery data fresh and plausible

  note right of DTU_BLIND
    nothing is written
    notification: no inverter reachable
  end note
  note right of GRID_BLIND
    fail-safe limit (default 0 %)
    export impossible
  end note
  note right of NO_BATTERY
    load + battery - bias
    (no charge push at all)
  end note
```

| Mode | Writes | Alarms | `ems_degraded` |
| :--- | :--- | :--- | :--- |
| `FULL` | yes | no | off |
| `NO_BATTERY` | yes (zero export) | no | **on** |
| `GRID_BLIND` | yes (fail-safe) | no | **on** |
| `DTU_BLIND` | no | yes | **on** |
| `NIGHT` | no | no | off |
| `STARTING` | no | no | off |
| `OFF` | no | no | off |

> `ems_degraded` judges the meter source only in `FULL` (since 1.6.0), so the standby rows above
> stay quiet even when the primary meter is gone. The bias is *subtracted* from the target since
> 1.6.0, so `FULL` holds a small grid import instead of a permanent export. Neither
> `script.ems_set_defaults` nor the first-start seeding of `automation.opendtu_ems_boot` is drawn
> here: they run once, at the first start after the installation (SDD §4.13).

---

## 3. Grid meter arbitration

```mermaid
flowchart TD
  A["read both meters"] --> B{"primary fresh?<br/>(&lt; 300 s)"}
  B -- no --> C{"backup fresh?"}
  B -- yes --> D{"backup fresh?"}
  D -- no --> E["use primary<br/>source = shelly"]
  D -- yes --> F{"|primary - backup| &gt; tolerance?"}
  F -- no --> E
  F -- yes --> G["use min(primary, backup)<br/>source = disagree"]
  C -- yes --> H["use backup<br/>source = victron"]
  C -- no --> I["sensor unavailable<br/>source = none"]
  E --> J["sensor.ems_grid_power"]
  G --> J
  H --> J
  I --> K["mode GRID_BLIND<br/>fail-safe limit"]
```

The rule "when in doubt, take the value showing **more export**" is the reason a lying meter
can never cause an export: the worst case is a slightly lower array limit.

---

## 4. Control cycle

The control cycle performs, in this order: read the target → learn → stop if it is night →
check the write gate → write through the script. Full sequence:
[SDD §5.1](Software-Design-Document#51-control-cycle).

```mermaid
flowchart LR
  T["triggers<br/>crossing ±(30/60) W for 5 s<br/>or 15 s heartbeat<br/>or HA start"] --> C{"enabled?<br/>mode not STARTING/DTU_BLIND?"}
  C -- no --> X1["no run"]
  C -- yes --> S1["snapshot<br/>target_pct"]
  S1 --> L["learning branches<br/>(FULL or NIGHT)"]
  L --> N{"mode == NIGHT?"}
  N -- yes --> X2["stop: no write"]
  N -- no --> G{"write gate<br/>automatic off / refresh 180 s /<br/>changed + settled"}
  G -- no --> X3["no write<br/>(hysteresis)"]
  G -- yes --> W["script.ems_apply<br/>heartbeat + 3 parallel writes"]
  W --> I["inverters"]
```

---

## 5. Charge acceptance learning

State machine and pseudocode: [SDD §4.10](Software-Design-Document#410-charge-acceptance-learning-in-the-loop).

```mermaid
flowchart TD
  Start["allowance = EMS max charge power"] --> Exp{"export &gt; tolerance?"}
  Exp -- no --> Quiet{"quiet &gt; EMS charge re-probe<br/>AND allowance &lt; max?"}
  Quiet -- yes --> Probe["probe: allowance x1.5<br/>(capped)"]
  Probe --> Exp
  Quiet -- no --> Dis{"battery discharging?"}
  Dis -- yes --> Reset["reset: allowance = EMS max charge power"]
  Reset --> Exp
  Dis -- no --> Exp
  Exp -- "yes, and battery takes &lt; offer,<br/>and ticks &gt;= grace" --> Trim["trim: allowance =<br/>min(offer, max(battery, offer/2))"]
  Trim --> Exp
  Exp -- "yes, deadline not reached" --> Tick["ticks + 1"]
  Tick --> Exp
```

---

## 6. Startup and restart

```mermaid
sequenceDiagram
  autonumber
  participant HA as Home Assistant
  participant B as automation.opendtu_ems_boot
  participant K as input_datetime.ems_started_at
  participant M as sensor.ems_mode
  participant L as automation.opendtu_ems_loop
  participant W as automation.opendtu_ems_watchdog

  HA->>B: homeassistant.start
  B->>K: timestamp = now
  B->>B: log "STARTUP: waiting EMS start grace"
  HA->>M: evaluate sensor chain
  M-->>L: STARTING (for EMS start grace seconds)
  Note over L: conditions block every run - nothing is written
  M-->>W: STARTING
  Note over W: the stale check stays quiet (mode filter + mode stability)
  Note over M: grace elapsed -> FULL
  L->>L: first write within 15 s (refresh gate, idle > 180 s)
```

---

## 7. Fault handling and supervision

```mermaid
flowchart TD
  W["watchdog every 2 min"] --> S{"loop wrote in the last 300 s?<br/>(and mode stable,<br/>not STARTING/NIGHT/DTU_BLIND)"}
  S -- no --> F1["log warning + notification<br/>fail-safe limit written"]
  S -- yes --> C1{"active &lt; 3 AND rest at 100 %<br/>AND grid &gt; 200 W AND solar &gt; 200 W?"}
  C1 -- yes --> F2["notification: PV capacity short"]
  C1 -- no --> D1{"mode == DTU_BLIND?"}
  D1 -- yes --> F3["notification: no inverter reachable"]
  D1 -- no --> P1{"delivery &lt; 70 % AND gap &gt; 800 W<br/>AND expected &gt; 500 W AND solar &gt; 200 W<br/>AND grid &gt; 0 W?"}
  P1 -- yes --> P2["ems_delivery_short + 1<br/>at exactly 3: notification"]
  P1 -- no --> P3["counter reset to 0"]
```

*Related:* the [control law 1.4.x (archived)](Archive-1.4-Control-Law) documents why this
supervision exists in this shape — the 1.4 line could hold a correct-looking state while
starving the battery, and the checks above are what make such a state visible.

---

## 8. Deployment (install, upgrade, rollback)

```mermaid
flowchart LR
  A["copy packages/opendtu_ems.yaml<br/>to &lt;config&gt;/packages/"] --> B["enable packages:<br/>(!include_dir_named packages<br/>or an explicit name)"]
  B --> C["Developer tools: Check configuration"]
  C -- errors --> A
  C -- ok --> D["restart Home Assistant"]
  D --> E["verify the ems_* entities<br/>+ script + 3 automations"]
  E --> F["disable the old automation"]
  F --> G["set a LOW PERSISTENT limit<br/>in OpenDTU (hardware backstop)"]
  G --> H["run the fail-safe tests<br/>(INSTALL section 7)"]
  H --> I["steady state: grid ≈ +20 W"]
  I --> J["upgrade later: replace the file,<br/>delete obsolete helpers, restart"]
```

Upgrade specifics for the 1.4 → 1.5 step (two helpers to delete):
see [Archive-1.4-Control-Law §6](Archive-1.4-Control-Law#6-migrating-to-15x).
