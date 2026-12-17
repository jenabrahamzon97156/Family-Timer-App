# Family Timers & Chores

A single-page app (just `index.html`, no build step) for the family iPad.

- Hosted on Vercel (Framework preset: **Other**, no build command).
- To update: replace `index.html` with the new version from Claude, commit and push in GitHub Desktop. Vercel redeploys automatically.
- Kids' names are not stored in this file. They are typed on the iPad and saved only on that iPad.
- Shared use: anyone can open this same address on their own device. Each device keeps its own settings (names, chores, alarms, PIN), so families don't see or change each other's.
- Keep `savedAt` at 0 in the settings block inside index.html, so settings saved on each device always win over the built-in starting settings after an update.
