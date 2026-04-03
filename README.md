# Diet Plan Tracker

A single-page web app that adjusts your 1700 kcal diet plan food quantities to hit any calorie and macro target using smart per-macro scaling.

## Usage

1. Open `index.html` in any browser — no server or install needed.
2. Enter your target **Calories, Protein, Carbs, and Fat** in the inputs at the top.
3. Click **Optimize Plan** — food quantities adjust automatically.
4. The **Macro Summary** bar shows current vs target for each macro.
5. Each meal section shows food in grams alongside its calories and macros.
   - Quantities that changed from baseline are shown with the original in grey.
6. Previous plans are saved automatically under **Plan History**.
   - Click **Restore** on any history entry to reload that plan.
7. Click **Reset to Base** to return to the original 1700 kcal baseline.

## How Scaling Works

Each food is scaled using a **weighted blend** of per-macro scale factors:

- `scale_factor = p_fraction × (target_P / current_P) + c_fraction × (target_C / current_C) + f_fraction × (target_F / current_F)`
- Protein-dominant foods (chicken breast, protein powder) scale primarily with the protein target.
- Carb-dominant foods (rice, oats, dosa) scale primarily with the carb target.
- Fat-dominant foods (oil, ghee, almonds) scale primarily with the fat target.
- A minimum of 5g (or 1ml) is enforced so no food disappears entirely.

## Baseline Plan

| Total | Value |
|---|---|
| Calories | 1670 kcal |
| Protein | 135 g |
| Carbs | 122 g |
| Fat | 68 g |

See [DIET_DATA.md](DIET_DATA.md) for full food data and per-gram macro values.

## Files

| File | Description |
|---|---|
| `index.html` | The full application — open this in a browser |
| `1700 KCAL DIET PLAN.xlsx` | Original Excel source data |
| `README.md` | This file |
| `DIET_DATA.md` | Per-food macro reference table |

## Data Persistence

Plan history is stored in the browser's `localStorage` under key `dietPlanHistory_v1`. Up to 30 entries are kept. History persists across page reloads but is tied to the browser/device.
