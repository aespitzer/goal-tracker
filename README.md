# Stitch

A small goal tracker. Check in once a day, watch the cloth fill in, review once a week.

Open it at **https://aespitzer.github.io/goal-tracker/**

## How it works

- **Today**: one row per goal. Tap +15 / +30 / +60 (or +1, or "Mark done") to log effort. Add a note if something's worth remembering.
- **Progress**: the cloth (one square per day, darker when more goals got attention), running totals per goal, and counts of bets that worked and dead ends.
- **Goals**: each goal has one current bet, the single thing you're trying next. When it's finished, mark it "It worked" or "Dead end" and set the next one. Dead ends are kept with what you learned. Milestones (outcomes) go here too.
- **Broad goals and links**: a goal can have no daily check-in ("Improve how I look"). Link narrower goals to it as "part of" (a goal can be part of several), and its progress becomes the activity of everything linked under it. "Supports each other" links two goals that feed each other, so activity counts toward both. "Related to" links connect goals without rolling up. The Goals page map shows each goal once, under its closest parent. Links that other links already imply (A → B → C makes A → C redundant) are listed for removal; dropping them changes no counts.
- **One-time goals**: tracked as "One time" and marked complete once, on Today or from the goal's page with any past date. Completing one logs that day, so broader goals it's part of get credit. Any goal can be marked complete; finished goals move to a Completed section.
- **Colors**: on Automatic (the default), a goal takes the color of the goal it's part of, so clusters share a color. Pick a swatch to override.
- **Link suggestions (Jev)**: optional. When you add a goal, a GitHub Action in the data repo asks Jev how it relates to your other goals and writes `suggestions.json`; Stitch lists them on the Goals page to add or dismiss. Setup steps are in Settings. The Jev key lives only in the data repo's Actions secrets.
- **Review**: three questions each week, plus a parking lot for ideas about this app. One idea gets built per month, once you've checked in on 20 of the last 30 days.

Empty days show as unfilled stitching, never red. After a long gap, the app asks for a review first and doesn't ask you to fill in the missed days.

## Syncing between devices

Data lives in a private repo (`aespitzer/goal-tracker-data`) as `data.json`. This repo only holds the app, so nothing personal is public.

On each device, open Settings (gear icon) and paste a GitHub fine-grained token:

1. GitHub → Settings → Developer settings → Fine-grained tokens → [Generate new token](https://github.com/settings/personal-access-tokens/new)
2. Repository access: **Only select repositories** → `goal-tracker-data`
3. Permissions → Repository permissions → **Contents: Read and write**
4. Generate, copy, paste into Stitch. Username `aespitzer`, data repo `goal-tracker-data`.

The token is stored only in that browser. Changes save on the device first and sync a few seconds later. Edits from two devices merge record by record, newest wins.

To add it to your phone's home screen: open the link in Safari or Chrome, then Share → Add to Home Screen.

## Files

Everything is in `index.html` (no build step). `manifest.webmanifest` and the icons are for the home-screen install.

# Tend

A second, separate experiment at **https://aespitzer.github.io/goal-tracker/tend/**: instead of a checklist you open, Tend sends a few notifications a day and asks one question at a time.

- **Habits** get "When did you last do this?" (fixed day ranges), plus "How do you feel about how often you're doing it?" when the answer is off target, and now and then "Do you do this without having to remember to?". Steady answers stretch the gap to the next check-in (up to six weeks); slipping shrinks it. Each answer is treated as an interval-censored observation of the gap since your last session, which gives a per-habit rate estimate and a "needs the most help" ranking.
- **One-tap checks**: the circle on each habit in the list counts as answering "Today". Before Tend has asked, a tap is logged but leaves the spacing alone, and counts half in the estimate, since days you log yourself are the days you did it. On a due reminder, the circle marks it done. Every tap can be undone.
- **Calendar**: each habit's page shows the last six weeks (or eighteen), with the days you did it, "some day in here" windows from answers like "2–3 days ago", and, for aims less often than daily, the day it's due again. Tap a past day to log it (counts like an early tick); tap a filled day to take it back. The list shows how long ago you last did each habit.
- **Reminders** get a slider: a few hours, within a day, days, a week, weeks, a month, months, a year, five years. Or Done / Remove.
- **Projects** are folders with one reminder of their own. Reminders filed in a project become its tasks and come back together in a single check-in (tick off what's done, add the next step, pick when the project returns), instead of one at a time in a mixed pile. Projects nest; each subproject has its own check-ins. Habits can be filed in a project for organizing and keep their own schedule. Finishing or removing a project closes the tasks inside it (undoable).
- **Rank** asks "Which matters more to you?" about two items at a time: habits, reminders, tasks or projects. Answer as many as you like in the Rank tab; a ranking question also arrives as its own notification every couple of days (Settings). Answers are fitted with a Bradley–Terry model, so the ranking firms up as you go, and when you answer a pair differently later the newer answer wins. Insights lists the ranking next to how much action each item gets (habits: rate against aim; reminders and tasks: how often they're put off; projects: share of check-ins that finished something) and calls out the gaps: ranked high with little action, or ranked low with a lot.
- **Timing** is learned: each day it picks send times by Thompson sampling over how quickly you've answered at each hour, tries grouped vs one-at-a-time, and adds an extra ping about one day in five. Answering those quickly raises the daily number; ignoring pings lowers it.

Notifications come from a scheduled GitHub Action in the private data repo (`.github/workflows/tend.yml`), which runs `tend/action/run.mjs` from this repo. Data lives in `tend.json` (written by the app) and `tend-sent.json` (written by the sender). On iPhone, notifications only work after Add to Home Screen.
