# My tasks

A personal task app that saves tasks to a Google Sheet and shows Google Calendar events for the week. It installs on an iPhone Home Screen as a standalone app.

## Files

- `index.html`: the whole app
- `config.js`: the Google OAuth client ID and the ID of the sheet that holds the tasks
- `manifest.webmanifest`, `sw.js`, icons: what makes it installable and work offline

## Google sign-in setup (one time)

1. Go to https://console.cloud.google.com and create a project called "My tasks".
2. Under **APIs & Services > Library**, enable **Google Sheets API** and **Google Calendar API**.
3. Under **APIs & Services > OAuth consent screen** (Google Auth Platform), choose **External**, fill in the app name and your email, and add yourself under **Test users** (Audience).
4. Under **Clients** (or Credentials > Create credentials > OAuth client ID), choose **Web application**. Under **Authorized JavaScript origins**, add the site address, for example `https://USERNAME.github.io`.
5. Copy the client ID (it ends in `.apps.googleusercontent.com`) into `config.js`.

The app asks only for access to your spreadsheets and your calendar events. While the app is in testing mode, Google shows an "unverified app" warning on first sign-in; that is expected for a personal app.

## Data

Sheet tab `Tasks`, columns: id, title, list, due (YYYY-MM-DD), time (HH:MM), priority, status (todo, done, deleted), repeat, notes, created, done_at, event_id. Rows are never removed, so row numbers stay stable.

Sheet tab `Trackers` (daily check-ins), columns: id, name, kind (checklist, check, weekly, number), items (separated by |), target, unit, active (yes/no), order, color.

Sheet tab `Log`: one row per day. Column A is the date; every other column is a tracker id. Checklists store the items done (separated by |), yes/no trackers store 1, amounts store the number.
