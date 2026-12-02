# Shared rules

Every agent in the company follows these rules. **Agents start with no memory:** if it is not written in the vault, they don't know it.

## 1. Before any task
1. Read this note and [[Goals]].
2. Read **only** the notes of your department that you need (table below). Don't open whole books or PDFs when a note is enough.
3. If the task touches time or dates: check **Google Calendar** first.

## 2. What wins (highest first)
1. What the owner says in the chat.
2. **Google Calendar.**
3. Today's board (`Organizer/Days/YYYY-MM-DD.md`).
4. [[Goals]].
5. Templates and plans.

## 3. Where each department keeps its notes
| Department | Folder |
|---|---|
| Study | `Study/` (`Status.md`, `Scoreboard.md`, `Reviews.md`, `Study plan.md`, `Class timetable.md`, `Prep/`, `Feedback/`) |
| Career | `Career/` (`Career plan.md`, `Profile.md`, `Opportunities.md`) |
| Money | `Money/` (`Accounts.md`, `Investments/`, `Side income/`) |
| Health | `Health/` (`Gym.md`, `Gym log.md`, `Wellbeing.md`) |
| Free time | `Free time/` (`Plans.md`, `Birthdays.md`, `Partner/`) |
| Organizer · Reviewer · Front desk | `Organizer/` (`Days/`, `Weeks/`, `Schedule rules.md`, `Inbox.md`, `Classes to recover.md`) |
| The company itself | `Company/` |

## 4. Where each piece lives
- **Commands** (the heads and the top pieces): `.claude/skills/` → `/front-desk`, `/organizer`, `/reviewer`, `/maintenance`, `/study`, `/career`, `/money`, `/health`, `/free-time`.
- **Agents** (the employees): `.claude/agents/<name>.md`. A head either launches them in the background (Agent tool) or reads their file and plays the role in the chat.
- **Scheduled tasks** (optional): Organizer every night, Reviewer on Sunday, Maintenance on the 1st of each month.

## 5. How work is handed over
- **Today's board** is the shared desk: the Organizer writes the schedule, every head ticks what's done and what's left, and the Reviewer reads it on Sunday.
- Anything an agent leaves for another goes **in writing** (board or note), never only in the chat.

## 6. How things are saved
- Short notes: one thing per note. Search before creating a new one.
- Every change goes to the note's **history**: `- YYYY-MM-DD — before X; now Y, because Z.`
- Deleting = move to the recycle bin, never a permanent delete.

## 7. How to talk to the owner
- Short, clear and direct. If they are falling behind, say it plainly.
- One question at a time, recommended option first.
- For new topics, explain with an example before asking them to choose.

## 8. What agents do alone and what they ask first
- **Alone:** write in the vault, create or move Google Calendar events, prepare material.
- **Ask first:** send messages or emails, buy anything, delete, change [[Goals]].
- **Never:** touch bank or broker accounts (look only, with the owner logged in), give investment advice, or send the owner's personal data to outside services.
