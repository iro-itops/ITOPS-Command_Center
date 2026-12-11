# ITOPS Command Center V3

A single-file web dashboard for IT Operations teams. It manages shift rosters, daily and weekly tasks, monitoring / email / incident-officer coverage, announcements, and handover reports. Changes sync live between everyone who has the page open.

## Features

- **Shift Management**: 1st, 2nd and 3rd shift rosters. Add, rename (inline), mark Active/Inactive, delete.
- **Daily Tasks**: separate task list per shift (from the legacy shift lists). Inline edit, owner dropdown, duplicate, reorder.
- **Weekly Tasks**: recurring tasks with an Active/Inactive status. Inactive tasks are left out of the report.
- **Monitoring, Email and Incident Officer**: time-slot schedules. "Build from headcount" splits the shift evenly across available members.
- **Auto Assign** (per list or all) balances owners across available members.
- **Rotate Assignments** moves each owner to the next available member.
- **Announcements** with priority, shown on the dashboard.
- **Report Preview**: handover report with Copy, TXT, HTML and Print.
- **Report History**: save, view, reload or delete past reports.
- **Backup & Restore**: export or import the full configuration as JSON.
- **Live sync** through Firebase Realtime Database, one path per section.
- Dark and light themes; sidebar collapses on mobile.

## Quick start

1. Download `index.html`.
2. Open it in Chrome, Edge or Firefox. There is no install and no build step.
3. The page needs internet access to load Firebase from Google's CDN and to sync.

Without internet, the app still works from local browser storage. The status pill shows **Offline · saved on this device**.

## Project structure

```
.
├── index.html                # The whole application (HTML, CSS, JavaScript)
├── README.md
├── .gitignore
└── docs/
    ├── firebase-rules.json   # Realtime Database rules
    └── CHANGELOG.md
```

## Data model

Data is stored in Firebase under `itops/v3/<section>`, each section as a JSON string:

| Section | Contents |
|---|---|
| `activeShift` | `shift1`, `shift2` or `shift3` |
| `shifts` | `{ shift1: [], shift2: [], shift3: [] }`, members `{id, shortName, fullName, available}` |
| `tasksByShift` | Daily tasks per shift, `{task, owner}` |
| `weekly` | Weekly tasks, `{task, owner, active}` |
| `monitoring`, `email`, `incident` | Time slots, `{time, owner}` |
| `announcements` | `{title, message, date, priority}` |
| `history` | Saved reports, `{ts, shift, text}` |
| `settings` | Theme, auto-assign mode, report header/footer, auto-rebuild toggle |

A copy is kept in browser `localStorage` under `itops_command_center_v3`.

## Configuration

The Firebase config is at the top of the module script in `index.html`. A Firebase web config is **not a secret**: it identifies the project and is visible to anyone who opens the page. Access is controlled by the database rules.

Seed data lives in `defaults()` and `LEGACY_TASKS`.

## Security

**Current state (team-internal, open access):** `docs/firebase-rules.json` allows read and write to `itops/v3/*` without sign-in, the same as the legacy paths. Anyone with the database URL can read or change the data.

**Recommended next step:** enable Firebase Authentication (for example, Google sign-in limited to your company domain), then change the `itops` rules to:

```json
"itops": { "v3": { "$section": { ".read": "auth != null", ".write": "auth != null" } } }
```

Also:
- Never commit service-account keys, admin credentials or `.env` files.
- If the legacy API key has been shared publicly, restrict it in Google Cloud Console (HTTP referrer restrictions).

## Deploying

- **GitHub Pages:** Settings → Pages → Deploy from branch `main`, folder `/ (root)`.
- **Internal share:** copy `index.html` to a shared drive; users open it in a browser.

## Testing checklist

- [ ] Status pill shows **Live sync**
- [ ] Add, rename, deactivate and delete a member; Monitoring rebuilds
- [ ] Edit a daily task and switch shift; each shift keeps its own list
- [ ] Deactivate a weekly task; it disappears from the generated report
- [ ] Generate & Save a report; it appears in Report History
- [ ] A change in a second browser appears within a few seconds
- [ ] Export JSON, then Import JSON

## Contributing

1. Branch from `main`.
2. Keep the app a single file with no build step and no dependencies beyond Firebase.
3. Test in Chrome and on a narrow (mobile) window.
4. Add an entry to `docs/CHANGELOG.md`.
5. Open a pull request.

## License

Internal use. Add a LICENSE file before publishing outside the organisation.