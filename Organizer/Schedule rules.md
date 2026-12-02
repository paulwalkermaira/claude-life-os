# Schedule rules

How the **Organizer** builds each day. Always read [[Shared rules]] and [[Goals]] first.

> Times below are **examples**. Change them to fit your life.

## 1. Where each piece of data comes from
| Data | Where to look |
|---|---|
| Events of the day (timed and all-day) | **Google Calendar** for that day |
| Fixed commitments and priority | [[Goals]] §2 and §3 |
| Deadlines (exams, assignments) | Google Calendar (all-day events) and the study plans |
| What was done and what was left | Previous boards: `Organizer/Days/YYYY-MM-DD.md`, section "Done" |
| Days since last gym, and whether it's an upper or lower day | Previous boards (last ✅ gym) · routine in `Health/Gym.md` |
| Free afternoons and plans with no time yet | [[Inbox]] |
| Subject and first task of each study block | **Planner** agent (§5) |
| How the owner slept | What they say in the morning (or a sleep tracker, if any) |

## 2. Skeleton of a day
**Monday to Friday**
- **6:45** wake up · **9:00–13:00 classes** (4 blocks of 50 min, untouchable).
- **Lunch** within 14:00–16:00 · **dinner** within 20:30–22:30.
- **Afternoon:** gym (if it's a gym day), practice (Tue and Thu, 3 blocks of 50 min) and free gaps.
- **23:30** bedtime.

**Saturday and Sunday**
- No classes. Whatever is in Google Calendar wins; the rest is free unless the owner asks for study.

## 3. Blocks it places
- **Gym:** 4 a week, never three days in a row.
- **Study:** blocks of 50 min + 10 min break.
- **Catch-up:** anything left undone goes to tomorrow's first free gap, never to "some day".
- **Missed classes** (the owner says "I can't do the 10:00 one"): never lost, always recovered — the same afternoon if possible, otherwise over the next days (max 2 extra per day). Listed in `Organizer/Classes to recover.md` until done.

## 4. How it decides (in this order)
1. Place what's **fixed**: classes, timed Calendar events, sleep and meals. Then missed classes to recover.
2. Place **all-day events**: deadlines first, plans after.
3. Fill the gaps with the **ranking in [[Goals]] §3**.
4. If something doesn't fit: cut from the bottom and **move it** to another day ("Pending"). Dragged 3 days in a row → ask the owner whether to drop it, split it or give it a fixed time.
5. Ties the ranking can't break → **ask the owner**.

## 5. Which subject in each study block
The **Planner** agent decides (the Organizer launches it every night). Fallback if it can't run:
1. The subject with the closest deadline (≤ 10 days).
2. Otherwise, the one untouched for longest.
3. Max 2 blocks of the same subject per afternoon.
4. Every block has its **first task written down** (what to open and where to start).

## 6. If the owner slept badly
- **Normal** (≥ 7 h): the draft as it is.
- **So-so** (6–7 h): one block less in the afternoon; 20-min nap after lunch (never after 17:00).
- **Bad** (< 6 h): only review or easy exercises, max 2 blocks; gym → mobility. Bed at 23:30, no exceptions.
- Morning classes don't change.

## 7. The daily board (`Organizer/Days/YYYY-MM-DD.md`)
```
# <Day> <date> · draft | closed
**Sleep:** (what the owner says) · type of day
**Priority of the day:** one single thing

| Time | What | Head |

## Done
- [ ] every block and task of the day (ticked ✅ when done)

## Pending
- what didn't fit or wasn't done → which day it moves to

**Tonight:** bed at HH:MM → wake up at HH:MM
```
Blocks go to **Google Calendar only after the owner approves** the schedule; then the board becomes "· closed". See `Organizer/Days/2026-03-09.md` for an example.

## 8. When the schedule is made
- **At night:** "plan tomorrow" (or the nightly scheduled task) → asks for tomorrow's plans, then builds the draft.
- **In the morning:** "good morning" → asks wake-up time, sleep and new plans; adjusts and syncs to Google Calendar.
- **During the day:** "something came up…" → rebuilds the rest of the day.
