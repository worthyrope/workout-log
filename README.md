# Workout & Diet Log

A simple workout and diet logger for iPhone. It runs as a web app that you add to your home screen. Everything is in one HTML file, with no account, no server and no paywall. Data stays on the device.

**Version:** 0.0.2

## What it does

### Workout side
- **Log**: tap **+** to start an entry. The first choice is **Workout**, which opens the full workout form: exercises, sets, reps and weight, Iso/Together, Free weight / Machine / Cable, and notes. The other choices are activities such as running, pickleball or archery. An activity entry records duration, distance (when the activity has one) and intensity.
- **History and calendar**: the log home page and the calendar show every logged workout and activity. The filter button picks which types are shown in both.
- **Exercise notes**: last time's note for an exercise appears faded, matched by Iso/Together and equipment type. Tap ✓ to keep it or ✏️ to edit it. If you do neither, nothing is added.
- **Times**: wheel pickers that wrap around. Setting an End Time on an unfinished workout finishes it.
- **Routines**: default **Workouts** and **Activities** folders. Routines can be workout templates or activity entries.
- **Statistics**: a **Weight** tab (weigh-ins and trend, the default) and a **Muscles** tab (muscle heat map, single-color or multicolor). Muscles that aren't on the body map show as colored boxes beside it. Per-exercise stats switch between Free weight, Machine and Cable.
- **Profile**: workout settings and diet goals on one page.
- **Bodyweight**: workouts use your latest weigh-in, so you don't enter it in the workout.

### Diet side
- **Today**: log foods into meals. Presets stay grouped, and you can add or remove ingredients with swipe gestures, the same way you add and remove sets.
- **Foods**: your own foods, plus search of the USDA FoodData Central database.
- **Recipes and presets**: every recipe automatically gets a 1-portion preset.
- **Prep**: a calendar of this week and next week for planning meals, plus repeating meals with Sun–Sat toggles. Planned meals appear faded in Today, with ✓ to log one or ✕ to skip it.
- **Calorie target**: calculated, not fixed. It is updated as you log:
  - BMR (Mifflin–St Jeor) × 1.2
  - plus the 7-day average of calories burned in logged workouts and activities: (MET − 1) × kg × hours
  - plus or minus the phase adjustment (cut, maintain or bulk rate)
  - A weekly check-in (14 days, at least 11 logged) corrects the target by up to ±150 kcal based on your actual weight trend.
  - Macros: protein in g/kg, fat at max(0.8 g/kg, 20% of kcal), carbs make up the rest, and fiber is 14 g per 1000 kcal.
- **MET values**: the activity editor has an info button that explains MET and links to the [Compendium of Physical Activities](https://pacompendium.com).

## Install on iPhone
1. Open the GitHub Pages URL for this repo in **Safari**.
2. Tap **Share** → **Add to Home Screen**.
3. Open it from the home screen. After the first load it works offline.

**Updating:** after a new version is pushed, open the app, close it fully, and open it again. If the update hasn't shown up, do this once more.

## Data and backups
- All data is stored in the browser's `localStorage` on the device:
  - Workout data: `workoutlog-repcount-v1`
  - Diet data: keys starting with `dl:` (profile, foods, meals, weights, plan, and one `dl:day-YYYY-MM-DD` per day)
- Nothing is synced. Deleting the app or clearing Safari website data erases it.
- Use **Back up workout data** and **Back up diet data** in the app regularly, and use restore on a new device. The "Data is saved on this device only" notice shows when there has been no diet backup in the last 7 days.

## How it's built
| File | Purpose |
|---|---|
| `index.html` | The whole app: HTML, CSS and JavaScript in one file, with no build step and no dependencies |
| `sw.js` | Service worker. It caches the app's own files for offline use. It ignores other sites (such as the USDA API), so searches are always live. |
| `manifest.webmanifest` | Home-screen name, colors and icons |
| `icon-*.png` | App icons |

**Inside `index.html`:**
- **Workout app**: plain JavaScript. All state is in one object, `S`, saved to `localStorage`. The UI is redrawn by `render()`. Buttons carry `data-a="action"` attributes that call functions in an `A` action table. Pop-up sheets use `renderSheet()`.
- **Diet app**: a self-contained module (`window.DietApp`) that renders inside a Shadow DOM host (`#dietHost`), so its styles don't clash with the workout side. It has its own state, actions (`data-act`) and storage layer.
- **Bridge**: `window.WL` exposes the workout data to the diet side. The diet side uses it for activity calories and to open workout screens. The diet side exposes its latest weigh-in, which the workouts use as bodyweight.
- **USDA search**: calls `api.nal.usda.gov/fdc/v1` directly from the browser.

## Development
- Edit `index.html` directly. No build is needed.
- Test locally by serving the folder (for example `python3 -m http.server`) and opening it in a phone-sized browser window.
- When you change cached files, bump `CACHE` in `sw.js` (for example `workoutlog-v0.0.3`) so installed apps download the new version.
