# AMP Calculus I — Double Pace Tracker

Progress tracker for doing **AMP Calculus I Course A and Course B in one semester**
instead of two, by running Course A at double the normal pace.

- **Semester:** Sep 8, 2026 → Jan 13, 2027
- **Course A:** Sep 8 → Nov 2 — 61 syllabus items
- **Course B:** Nov 30 → Jan 13 — 33 syllabus items
- **Pace:** Course A ran 2 items per weekday (1 on Friday, Sunday off), with quizzes and
  tests on their own day. On Dec 3 all of Course B that was still open was redistributed
  to **one task per day**. There are only 24 school days from Dec 3 to Jan 13 for 30
  tasks, so 6 buffer days are borrowed from winter break (Dec 21–23 and Dec 28–30).
  Christmas Eve/Day, New Year's Eve/Day and every Sunday stay off.

The redistribution is set by `REFLOW` and `HOLIDAYS` in `index.html`. Buffer days are
borrowed in order: break weekdays, then break Saturdays, then Sundays, and only as many
as needed.

Progress keys are `<unitIndex>-<itemIndex>`. Course A is units 0–6 and Course B is
units 7–12; Course A's positions must not move or saved checks will point at the
wrong items.

## School calendar

The `BREAKS` array in `index.html` lists date ranges where nothing is scheduled.
It currently assumes Thanksgiving (Nov 25–27, 2026) and winter break (Dec 21, 2026 –
Jan 3, 2027) — **check these against the real school calendar**, since both land in
the Course B half and will shift its schedule.

## Views

- **By Week** (default) — the 9 weeks of Course A. Tapping a week expands it into each
  individual day of that week, with that day's assigned work and its own done count.
- **By Unit** — the syllabus as written, grouped into Units 1–6 with the assigned practice problems.
- **By Day** — one card per calendar day, today highlighted.

The current week and today are expanded automatically, and the chosen view is remembered.

## Progress sync

Checkbox state is stored in Firebase Firestore (`trackers/amp_calc_a_state`), so progress
follows you across phone, laptop, and tablet. `localStorage` mirrors it so the page still
renders and records checks while offline.

## Editing the syllabus

Course units live in the `unitsA` and `unitsB` arrays in `index.html`. Each entry looks like:

```js
{
  label: "UNIT 7", title: "…",
  tip: "…",
  items: [
    { type: "lesson", name: "…", work: "Pg. … #…" },
    { type: "quiz",   name: "Quiz on …", work: "" },
  ]
}
```

`type` is one of `lesson`, `quiz`, `test`, or `review`. The day schedule rebuilds itself.
