# claude-life-os

**Run your life like a small company of AI agents — inside a plain Markdown vault, with [Claude Code](https://claude.com/claude-code).**

You talk. The agents plan your day, prepare your study sessions, track your gym and money, remind you of birthdays and review your week every Sunday. Everything they know lives in short Markdown notes you can open in any editor (it works great with Obsidian).

```mermaid
flowchart TD
    You((You)) --> FD[Front desk<br/>/front-desk]
    FD --> ORG[Organizer<br/>/organizer]
    FD --> ST[Study] & CA[Career] & MO[Money] & HE[Health] & FT[Free time]
    ST --> T[Teacher] & C[Coach] & P[Progress] & PL[Planner]
    CA --> AD[Advisor] & PR[Profile] & OP[Opportunities]
    MO --> AC[Accounts] & IN[Investments] & SI[Side income]
    HE --> GY[Gym] & WB[Wellbeing]
    FT --> PS[Plans] & PA[Partner] & RE[Reminders]
    ORG -->|daily board| D[(Organizer/Days)]
    REV[Reviewer<br/>Sundays] --> D
    MAINT[Maintenance<br/>monthly] -.-> FD
```

## Why
Most productivity systems fail for the same reason: you have to keep them up to date. Here you don't. You just say things like *"good morning, slept 6 h"*, *"something came up on Friday"* or *"gym done"*, and the right agent updates the right note.

## How it's organised
| Piece | Role |
|---|---|
| **Board** (`Company/Goals.md`) | Your goals and the priority when two things clash. Only you change it. |
| **Front desk** | Single entry point: routes whatever you say to the right head. |
| **Organizer** | Builds tomorrow's schedule every night, adjusts it in the morning, syncs it to Google Calendar after you approve. Missed classes are recovered, never lost. |
| **Reviewer** | Every Sunday: plan vs. reality, max 3 patterns and 3 concrete corrections for next week. |
| **Maintenance** | Monthly check that rules, agents and paths still fit together. |
| **5 heads** | Study · Career · Money · Health · Free time — each one is a slash command that delegates to its agents. |
| **17 agents** | The employees (`.claude/agents/`). Heads either run them in the background or play their role in the chat. |

### A day in the system
1. **21:00** — the Organizer asks *"Any plans tomorrow?"*, launches the Planner and Progress in the background, and the Teacher and Coach prepare tomorrow's classes and exercises.
2. **9:00** — *"good morning, woke up at 7:10, slept OK"* → the day is adjusted, unread email is summarised, and after your *"yes"* every block lands in Google Calendar.
3. **During the day** — the Teacher teaches in small chunks (theory → one short exercise → next chunk); the Coach corrects your answers and schedules every mistake for review after 1, 3 and 7 days.
4. **Sunday** — the Reviewer writes the weekly summary and hands corrections to the Organizer.

See an example board in [`Organizer/Days/2026-03-09.md`](Organizer/Days/2026-03-09.md).

## Design principles
- **Agents start with no memory.** If it isn't written in the vault, they don't know it — so everything important is written down.
- **One thing per note.** Agents read less, spend fewer tokens and make fewer mistakes.
- **One shared desk.** The daily board is where agents hand work to each other, not the chat.
- **Clear authority.** What you say > Google Calendar > today's board > Goals > templates.
- **Safe by default.** Agents ask before sending, buying or deleting; they never move money or give investment advice.

## Getting started
1. Install [Claude Code](https://claude.com/claude-code).
2. Clone this repo and open the folder with Claude Code:
   ```bash
   git clone <this-repo-url>
   cd claude-life-os
   claude
   ```
3. Edit `Company/Goals.md` and `Organizer/Schedule rules.md` with your own goals and times (everything marked *example*).
4. Optional: connect Google Calendar and Gmail to Claude Code so the Organizer can read and write events.
5. Say `/organizer` → *"plan tomorrow"*.
6. Once you use it for real, uncomment the lines in `.gitignore` so your personal boards are never pushed.

### Optional: scheduled tasks
| Task | When | Prompt |
|---|---|---|
| Organizer | every night, 21:00 | `/organizer plan tomorrow` |
| Reviewer | Sundays, 18:00 | `/reviewer` |
| Maintenance | 1st of each month | `/maintenance` |

## Commands
`/front-desk` · `/organizer` · `/reviewer` · `/maintenance` · `/study` · `/career` · `/money` · `/health` · `/free-time`

## Customising
- **Add a department:** a new folder, a `SKILL.md` in `.claude/skills/<name>/` that routes to its agents, and a row in `Company/Shared rules.md`.
- **Add an agent:** a Markdown file in `.claude/agents/` with `name` and `description` in the front matter, and a line in its head's table.
- **Change priorities:** edit the ranking in `Company/Goals.md` §3.

## License
MIT
