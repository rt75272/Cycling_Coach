# Ridewise: Cycling Coach

A local, single-user Flask application for tracking rides and preparing for cycling events. It stores a rider profile, past and planned rides, and events in SQLite. Ridewise provides general training guidance, not medical advice or a substitute for a qualified coach. Start at a level appropriate for your experience, adjust for fatigue and health, and consult a professional when appropriate.

## Requirements and setup

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and Python 3.10 or later. From the project directory:

```sh
uv sync
uv run python -m coach
```

Open <http://127.0.0.1:5000>. Stop the server with Ctrl+C. `uv sync` creates `.venv` and installs the runtime and development dependencies from `pyproject.toml` and `uv.lock`; uv can obtain a compatible Python if needed.

The app listens on localhost only and is intended for use by one trusted user on their own computer. It does **not** have accounts or authentication; do not expose it to a network or deploy it as a public service. Data lives in `instance/cycling_coach.sqlite3`; back up that file to preserve your data. Cookies and form tokens are invalidated when the app restarts by default. To keep them across restarts, set a private `CYCLING_COACH_SECRET` environment variable before launching the app.

## Using the coach

1. Enter your current weekly riding hours. FTP, representative zone 2 power, height, and weight are optional. Without power, use the described effort instead of watt targets. Enter height in centimeters or feet and inches (inches are optional and must be below 12). If both height formats are supplied, feet and inches take precedence; the result is stored in centimeters, rounded to two decimal places. The accepted height is 50–250 cm after conversion. Enter weight in kilograms or pounds; if both are supplied, pounds take precedence and are converted to kilograms, rounded to two decimal places. The accepted range is 20–350 kg after conversion. Direct FTP takes precedence if both power values are supplied. If only zone 2 is known, the app assumes that power is 65.5% of FTP (the midpoint of 56–75%) and labels the calculated FTP as an estimate; use a measured FTP when available. Height and weight do not affect the plan; weight is also used to show W/kg when power is available.
2. With power supplied, view the seven FTP-based power zones. Watt ranges are rounded to whole watts; these are general estimates, not physiological measurements.
3. Select **Create / restart eight-week plan** below the profile for a plan without an event, or add a future event with optional distance and notes and generate its plan. The eight-week plan's finish is a planning date, not an event. Restarting it moves that date and refreshes future generated rides, preserving completed and manual rides. Active plans share the weekly budget.
4. Check in with how you feel today. Add completed or planned rides manually; for completed rides enter the actual duration and optionally how you felt, your perceived effort (1–10), and performance compared with similar rides. When completing a planned ride, enter its actual duration and feedback or add them later using **Add / edit ride feedback**. Existing completed rides can be updated the same way. Free-text notes are not analyzed.
5. Use Previous and Next to browse the monthly calendar, including all planned rides and events. Select a date's **+ Add ride** link to open the ride form with that date filled in; future dates default to planned rides. Select an existing ride to see details and mark it complete. Generated ride watt ranges use the current profile, including for previously completed rides, and are estimates. The calendar opens at the first generated session when a plan is created. Past rides also remain in the ride log. On smaller screens, scroll the calendar sideways. The app does not display GPS routes or import activity files.

With JavaScript enabled, profile setup walks through three steps with a review before saving. Height and weight conversion, power, event countdown, and ride-duration previews update as you type; quick duration buttons are available for ride entry. Without JavaScript, the regular forms remain available. Previews are informational and values are validated when saved.

### How plans work

The plan schedules up to eight weeks before an event or the eight-week plan's finish date, beginning no earlier than today. It uses Tuesday and Thursday sessions and a Saturday endurance ride, with approximate durations of 25%, 25%, and 50% of the entered weekly hours. It includes a lighter week 8–14 days before the finish and a taper in the final seven days, including for the general eight-week plan. Some sessions may be absent in partial weeks, and rounding and minimum 15-minute sessions mean totals are approximate. The plan never schedules a ride on its finish date.

If event distance is entered, the Saturday ride is capped at an approximate event duration using an assumed 25 km/h, with the same recovery/taper reduction; this is a planning cap, **not** a speed prediction. Event notes are for the rider's reference and do not alter workouts. FTP determines the displayed watt ranges for the prescribed zones.

### Adapting to feedback

These are conservative **heuristics**, not a medical assessment or proof of recovery. The app only knows what you record; it cannot measure fitness, power trends, sleep, illness, injury, or unlogged activities. Keep your log complete, adjust or skip workouts whenever needed, and seek qualified advice when appropriate. If you feel unwell or injured, stop exercising and seek appropriate medical advice.

The app automatically refreshes active plans when you save a check-in, change your profile, log or complete a ride, or save actual ride feedback. A plan becomes active when you generate it. Each event or plan finish displays the update date and the reason for its current plan; time passing alone does not trigger a refresh, so check in and log rides regularly. Automatic refresh replaces only generated **planned** rides from today onward; completed rides, past rides, and manually entered rides remain. Generated rides completed on a given day are not duplicated.

* An **unwell or injured** check-in pauses generated sessions until you update the check-in, even if it is old. Manually entered rides are not removed. Updating a check-in is not medical clearance to exercise.
* A tired check-in from today or the previous two days, or a completed ride in the last seven days rated poor, worse, or effort 8–10, produces an easy-only plan. Its weekly budget is 75% of the smaller of the entered weekly hours and recorded riding in the last seven days; without recorded rides, it uses 75% of the entered hours.
* A good check-in from today or the previous two days permits up to a 5% increase over the last seven days' recorded minutes, capped by the entered weekly hours, **only** if both of the last two seven-day windows have at least two recorded rides, the latest total is at least 60 minutes and at least 80% of the prior total, and every recent ride is rated good, effort 6 or less, and same or better performance. Otherwise, recorded recent minutes cap the budget without an increase and the plan uses easy rides only.
* If no actual rides are recorded in the last seven days but older ride history exists, the budget is at most 75% of the previous seven days' recorded minutes, with easy rides only. If that prior window is also empty, no generated sessions are scheduled until recent rides are logged. If there is no recorded ride history at all, the app uses the entered weekly hours for easy rides as an unverified baseline, not evidence that an increase is safe.

The algorithm uses ride dates through today, actual durations explicitly recorded in feedback (including manually logged completed rides), and the latest check-in. Old completed rides without actual feedback are not assumed to be actual performance; add feedback to include them. Planned or future-dated rides are not treated as completed performance. For the calendar-week budget, time already completed this week is reserved using actual duration if available, otherwise the recorded ride duration; manually planned future rides are also reserved. When multiple active event plans exist, the budget is shared among them. Manual rides are never removed or shortened, even if they alone exceed the budget; review overlaps yourself. Rounding down to five-minute blocks and omitting sessions shorter than 15 minutes can reduce the scheduled total further. There may be no available sessions before a very near event.

## Tests

```sh
uv run pytest
```

## Project layout

```text
pyproject.toml          Project metadata, dependencies, and pytest configuration
uv.lock                 Resolved dependencies for reproducible installs
coach/
  __main__.py           Local server entry point
  app.py                Flask routes and input validation
  db.py                 SQLite schema and connection lifecycle
  training.py           Power zones and training plan calculations
  templates/index.html  User interface
  static/style.css      Responsive styling
tests/                  Calculation and application tests
instance/               Local database (created at runtime, ignored by Git)
```
