# The charge-allowance learning

The control law is *feed forward*: it never cuts the array because of a momentary export. The only
open question it has to answer is **how much charge power can the battery really take right now?**

* `EMS max charge power` is your configured ceiling (`min(DVCC max charge current, BMS CCL) × pack
  voltage`) — a setting, not a measurement.
* The BMS charge current limit (CCL), the CV phase near full, a cold pack or an ESS that has not
  finished ramping make the *real* acceptance smaller — and none of them is visible to Home
  Assistant.

So the loop measures it. `input_number.ems_charge_allowance` is the learned value; the offer the
array is asked to serve is

```
offer = min(EMS max charge power, EMS charge allowance)
```

---

## The three rules

| # | Rule | Trigger | Effect |
| :--- | :--- | :--- | :--- |
| 1 | **Trim** | the grid exports more than `EMS export tolerance` for longer than `EMS export grace` **and** the battery takes measurably less than it is offered (more than the tolerance) **and** the charge power has **stopped rising** | allowance := `max(bat, allowance / 2)` — at most a 50 % cut per step, and never below what the battery is measurably taking |
| 2 | **Reset** | the battery **discharges** more than the tolerance (and the grid is not exporting, and the allowance is below the ceiling) | allowance := `EMS max charge power` — a discharge means a new charge cycle is coming and the old estimate was measured under other conditions |
| 3 | **Probe upwards** | no export for `EMS charge re-probe` seconds, the battery is not discharging and the allowance is below the ceiling | allowance := `min(ceiling, max(allowance × 1.5, allowance + 100))` — a battery that freed up (BMS released the CCL, pack warmed up, CV phase over) is charged at full power again by itself |

Rule 1 repeats: the export ends, the counter restarts, and if the grid exports again the allowance
is trimmed again — until the array no longer exports at that level.

## The ramp guard (1.9.0) — the reason this page exists

Rule 1 requires that the charge power has **stopped rising**:

```
lrn_rising = bat > ems_bat_prev + 50      # ems_bat_prev = the baseline of this episode
```

`input_number.ems_bat_prev` follows the battery up whenever the battery takes measurably more.
While the charge power is still climbing, an export is *the ESS catching up*, not a refusal — the
export counter is reset and the grace restarts.

**Without it** (1.4.x … 1.8.x) a Victron that takes seconds to minutes to reach its charge current
was read as *"the battery refuses the offer"*: the allowance was trimmed to a value measured during
the ramp, it stayed latched there, and the array was held **below** what the battery could take —

> *"the solar power is set down even if the battery is not charging to the limit"*

`tests/simulate_day.py` reproduces the old behaviour and shows the fix at 10 s resolution.

## What you are trading

Every upward probe (rule 3) offers slightly more than the battery takes, so a refused probe exports
up to the probe step for up to `EMS export grace` seconds until the allowance is trimmed again.
With the defaults (×1.5, 60 s, every 15 min) that is a few Wh per 15 minutes while the battery is
in its CV/current-limited phase — the price for never starving the battery.

Raise `EMS charge re-probe` to 3600 s for an absolutely quiet grid, at the cost of a slower
recovery. Lower `EMS export grace` to 30 s for a quicker trim, at the cost of more patience lost
for a slow ESS ramp.

## If the allowance sits permanently far below the ceiling

That is the battery, not the EMS: the BMS CCL, the pack temperature or cell imbalance is the
bottleneck. Check the CCL and the charge voltage in the BMS, and set `EMS max charge power` to
`min(50 A, CCL) × pack voltage`.

## Watch it live

| Entity | Meaning |
| :--- | :--- |
| `input_number.ems_charge_allowance` | the learned acceptance (W) |
| `input_number.ems_export_ticks` | 0 = quiet; 4+ = a lasting export is being counted (the loop's 15 s ticks) |
| `input_number.ems_bat_prev` | the baseline of the current export episode (the ramp guard's memory) |
| `sensor.ems_limit_target` → `allowance` | the offer in force (min of ceiling and learned value) |
| `sensor.ems_limit_target` → `charge_push` | what is still being asked from the array for charging |
| `binary_sensor.grid_export_throttling_required` | *"the grid exports more than the allowance of the moment"* — the visible version of the condition rule 1 acts on. Informational: the control law does not read it. |

## Tuning for "charge as much as possible"

| Helper | Value |
| :--- | :--- |
| `EMS max charge power` | `DVCC max charge current × pack voltage` |
| `EMS max charge current` | `min(DVCC, BMS CCL)` — makes the ceiling follow the pack voltage |
| `EMS SoC stop charging` | 100 (never stop the offer before the battery is full) |
| `EMS export tolerance` | 100…200 W (meter noise — do not set it to 0) |
| `EMS export grace` | 60…120 s (longer = more patience for the Victron ramp) |
| `EMS charge re-probe` | 900 s (default) or 3600 s for a quieter grid |
| `EMS open until solar` | 3500 W for the reference array; 0 disables the day-start phase |
