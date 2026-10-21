# Related Work: Open-Source Landscape

> Part of the [[Related Work survey|Related-Work]] ([issue #3](https://github.com/Ghostflamez/ScriptMyself/issues/3)). Desk research compiled on 2026-10-21 with AI research agents; **pending maintainer review**. Citation keys `[O/C/S…]` are unique across the survey, so they can be referenced from other pages.
>
> Verification notes are kept inline: entries marked *abstract-level*, *from memory*, *not verified* or *preprint* must be checked before formal citation.


*Desk research for "script myself", requirements-engineering phase. Research date: 2026-10-21. Star counts come from the GitHub pages as fetched on that date and are approximate. If a fact could not be verified, the text says so.*

## Landscape overview

The surveyed tools fall into five groups:

1. **Habit trackers** (Loop [O1], Beaver Habit Tracker [O2], Habitica [O3], harsh [O4], dijo [O5], org-mode habits [O6]). They record *whether* you did something, as a yes/no or a number per day, and show streaks, scores or consistency graphs. None of them models *how* you do it as an ordered sequence of steps. They track outcomes; they do not help with starting.
2. **Plain-text and CLI task managers** (todo.txt [O7], Simpletask [O8], Taskwarrior [O9], Timewarrior [O10], dstask [O11], ultralist [O12]). These have mature, scriptable data formats, recurrence models and hook systems. They work on *tasks* (flat lists with metadata), not *procedures*. Recurrence is a known source of confusion [O9][S3].
3. **Focus, timer and timeboxing tools** (Super Productivity [O13], Pomotroid [O14], interval-timer apps such as StopTimer [O24]). StopTimer-style sequential interval timers are the closest open-source match to "run step 1, then step 2", but their steps are unnamed time blocks with no checklist semantics.
4. **ADHD- and neurodivergent-oriented apps** (Mindwtr [O15], ilseon [O16], Flow [O17], Leantime [O18], Pictostick [O19]; commercial Routinery [C1], Tiimo [C2], Brili [C3], Llama Life [C4], Goblin Tools [C5]). The *routine player* concept (an ordered list of steps, each with an optional timer, played one step at a time) is well established, but almost only in **closed-source mobile apps** (Routinery, Brili, Tiimo). The open-source ADHD tools are mostly GTD or task managers, and the GitHub `adhd` / `executive-function` / `neurodivergent` topics are now dominated by AI-agent "skills" and output-formatting prompts rather than routine tools [O25].
5. **"Checklist/runbook as code"** (just [O20], Runme [O21], cli-kneeboard [O22], do-nothing scripting [O23]). These come from DevOps. They show that a plain-text procedure can be executed step by step and automated gradually, but they target shell commands and engineers, not daily-life behavior or executive function.

**The gap.** We found **no open-source project that combines (a) a human-readable plain-text DSL for daily routines with sequence, branching and parallel steps, (b) an interactive step-through player built around *starting*, and (c) habit and completion tracking.** The nearest neighbours each cover one piece: Routinery and Brili (the player, closed source), harsh and todo.txt (plain text, tracking only), and do-nothing scripts and Runme (step-through execution, built for engineers).

The gap is real but **narrow**. Each part has been done before, so script myself's value would come from combining them and from its ADHD-specific interaction design, not from new technology. A further risk is that the target users (people with ADHD) are not mostly CLI or plain-text users. A text-first tool may serve a technical ADHD niche well and reach few others. The plain-text format therefore matters most as a *portable source of truth* that friendlier frontends and AI drafting can produce.

## Project profiles

### Comparison table

| Key | Name | Category | License | Data format | Interface | Relevance |
|---|---|---|---|---|---|---|
| O1 | Loop Habit Tracker | Habit tracker | GPL-3.0 | SQLite DB; CSV/SQLite export | Android | Medium: habit-score model, forgiving streaks |
| O2 | Beaver Habit Tracker | Habit tracker (self-hosted) | BSD-3-Clause | JSON file or SQLite | Web (NiceGUI), API | Medium: simple, self-hosted, API integrations |
| O3 | Habitica | Gamified habits/dailies/to-dos | GPL-3.0 (code); CC-BY-SA / CC-BY-NC-SA (assets) | MongoDB; REST API | Web, mobile | Low–medium: cautionary example on gamification and punishment |
| O4 | harsh | CLI habit tracker | MIT | Plain-text `habits` and `log` files | CLI | **High**: plain-text precedent, `ask` prompt flow |
| O5 | dijo | TUI habit tracker | MIT | Not documented on README | Curses TUI, vim keys | Medium: auto-tracking via external commands |
| O6 | org-mode habits | Plain-text habits in Emacs | GPL (Emacs) | Org plain text with properties | Emacs agenda | **High**: plain-text repeater syntax, consistency graph |
| O7 | todo.txt | Plain-text task format | GPL-3.0 (spec/CLI) | One task per line, `+project @context key:value` | CLI plus many clients | **High**: interoperability target, extension model |
| O8 | Simpletask | todo.txt Android client | GPL-3.0 (archived 2024) | todo.txt | Android | Low–medium: shows the todo.txt client ecosystem; abandonment risk |
| O9 | Taskwarrior | CLI task manager | MIT | SQLite (v3, TaskChampion); JSON export | CLI | **High**: hooks, recurrence model, JSON interchange |
| O10 | Timewarrior | CLI time tracker | MIT | Not documented on README | CLI | Medium: start/stop tracking via hook integration |
| O11 | dstask | CLI task manager | MIT | Files in a git repo | CLI | Medium: git-as-sync, markdown notes with checklists |
| O12 | ultralist | CLI GTD task manager | MIT | `.todos.json` | CLI | Low–medium: recurrence in a simple CLI |
| O13 | Super Productivity | Timeboxing and focus app | MIT | Local; sync via WebDAV/Dropbox/self-host | Desktop, web, mobile | Medium: focus modes, privacy-first |
| O14 | Pomotroid | Pomodoro timer | MIT | Local; JSON themes; WebSocket | Desktop | Low–medium: timer UX, local integration socket |
| O15 | Mindwtr | GTD app (topic `adhd`) | AGPL-3.0 | Local, export backup; MCP/local API | Desktop and mobile | Medium: deliberately no streaks or scores |
| O16 | ilseon | ADHD task assistant | MIT | Room (SQLite) | Android, Wear OS | **High**: "show only the next step", low-sensory design |
| O17 | Flow (Takn-Oghte) | Focus and habit app | No license found | SQLite; JSON export | Mobile (Flutter) | Medium: "after X, do Y" habits, recovery rate instead of streaks |
| O18 | Leantime | Project management, ND-aware | AGPL-3.0 | Server DB; JSON-RPC API | Web | Low: ADHD-aware claims, but team PM |
| O19 | Pictostick | Visual pictogram schedule device | CC0-1.0 (code) | Weekly schedule edited via web UI | ESP32 wearable | Medium: visual-schedule / autism precedent, caregiver editing |
| O20 | just | Command runner | CC0-1.0 | `justfile` plain text | CLI | Medium: DSL ergonomics precedent |
| O21 | Runme | Executable markdown runbooks | Apache-2.0 | Markdown with fenced code blocks | CLI (plus other clients) | **High**: "the document is the program" |
| O22 | cli-kneeboard | Markdown checklist runner | MIT | Markdown checklist; TOML progress | CLI | **High** in concept (tiny project): resumable step-through |
| O23 | Do-nothing scripting | Pattern (blog post) | n/a | Code (Python) | CLI | **High**: step-through and gradual automation concept |
| O24 | StopTimer | Sequential interval timer | Public source (license not verified) | n/a | Android | Medium: chained timed steps |
| O25 | awesome-adhd lists | Curated lists | n/a | n/a | n/a | Discovery source only |
| C1 | Routinery | Routine player (commercial) | Proprietary | n/a | Mobile, watch | **High**: feature benchmark |
| C2 | Tiimo | Visual planner (commercial) | Proprietary | n/a | Mobile | **High**: AI breakdown, visual timeline |
| C3 | Brili | Routine player (commercial) | Proprietary | n/a | Mobile | **High**: dynamic, time-aware routines |
| C4 | Llama Life | Timeboxed list (commercial) | Proprietary | n/a | Web, mobile | Medium: countdown per task |
| C5 | Goblin Tools | AI task breakdown (commercial/free) | Not stated | n/a | Web, mobile | **High**: benchmark for AI drafting |

### Short profiles

**[O1] Loop Habit Tracker.** Android, GPL-3.0, about 10.3k stars, actively maintained (issues closed in Oct 2026).
- **Concept:** Habits with flexible schedules (for example 3 times per week), reminders and widgets. It is offline, has no account and no ads.
- **Strengths:** The *habit score* formula is its signature: a few missed days do not wipe out accumulated strength. Exports CSV and SQLite.
- **Complaints and requests:** The most-requested features are multiplatform/iOS, sync across devices, grouping/categories, and scheduled auto-export for external tools (#2346). One complaint is that notifications ask again after data was already entered (#1573). Another request asks that break days on non-daily habits not reduce strength (#463).
- **Relevance:** A model for *forgiving* progress metrics. It also shows that users want tracking data portable and synced.

**[O2] Beaver Habit Tracker.** Self-hosted web app, BSD-3-Clause, about 1.8k stars.
- **Concept:** "A self-hosted habit tracking app without 'Goals'", inspired by Loop.
- **Format:** Data is stored in a JSON file (`USER_DISK`) or a SQLite file (`habits.db`).
- **Integrations:** Has an API and third-party integrations (Stream Deck, Home Assistant, CalDAV bridge).
- **Relevance:** Shows that a deliberately minimal scope ("no goals") can attract users, and that an HTTP API lets the community build physical-button and smart-home check-ins. That suits low-friction logging.

**[O3] Habitica.** GPL-3.0 code; assets under CC-BY-SA 3.0 and CC-BY-NC-SA 3.0. About 14.2k stars. Node/Vue/MongoDB.
- **Concept:** An RPG built around Habits, Dailies and To-Dos. You earn XP and gold for completion and lose HP for missed Dailies and negative habits.
- **Governance:** As of 2026-08-04 the repo no longer accepts code contributions and prohibits AI-generated code. This is a contribution-model data point.
- **Complaints:** Reviews and community commentary report anxiety from consequence mechanics; some users disable negative habits. Evidence is anecdotal [S1].
- **Relevance:** Shows that gamification works for some people and harms others. Any reward or penalty mechanic must be opt-in.

**[O4] harsh.** CLI, MIT, about 245 stars.
- **Format:** Habits live in a plain-text `habits` file, one `Name: frequency` per line, with `#` comments, `!` headings and an optional end date. The log is a plain-text file with lines of the form `date : habit : result : comment : amount`.
- **Frequency syntax:** `1` = daily, `1w` = weekly, `3/7` = 3 times in a rolling 7-day window, `0` = track only.
- **Commands:** `ask` interactively prompts for unrecorded habits (y/n/skip), `log` shows a consistency graph (`--json` available), and `todo` lists what is still due.
- **Relevance:** The closest open-source precedent for a *plain-text, hand-editable, CLI-first* behavior tool. The `3/7` rolling-window syntax and the y/n/skip prompt are directly reusable ideas. It tracks outcomes only; it has no steps.

**[O5] dijo.** Rust TUI, MIT, about 2.9k stars.
- **Concept:** A "scriptable, curses-based, digital habit tracker" with vim-like modes and commands.
- **Notable:** Habits can be tracked automatically by hooking up external programs (example: git commits).
- **Relevance:** The *auto-habits* idea, where a step is marked done by an observable event, maps to future "automatable steps" in script myself.

**[O6] org-mode habits (Emacs).**
- **Concept:** A habit is a TODO with `STYLE: habit` and a `SCHEDULED` date with a repeater: `.+` (reschedule from completion), `++` (keep to the same weekday), `+` (allow a backlog). An optional range such as `.+2d/4d` gives a minimum and a maximum interval.
- **Strengths:** A consistency graph in the agenda colors each day not-yet-due, could-do, due-tomorrow or overdue. Org checklists can sit inside the heading.
- **Weaknesses:** Requires Emacs and DONE-state logging. Steep learning curve.
- **Relevance:** A mature, *plain-text* answer to "how often, measured from when?" that script myself's scheduling layer can borrow. The min/max range fits ADHD better than a hard deadline.

**[O7] todo.txt.** Format spec plus CLI, GPL-3.0, about 3.4k stars.
- **Format:** One task per line, with `(A)` priority, `YYYY-MM-DD` dates, `+project`, `@context`, `x` for done, and open `key:value` extensions such as `due:`.
- **Ecosystem:** The extension model let many clients grow around the format.
- **Gaps:** No native recurrence, so clients invent their own keys. No ordering or step semantics.
- **Strengths:** Comparisons praise its simplicity over Taskwarrior [S2].
- **Relevance:** The best-known example of a successful minimal plain-text format: one line = one item, readable without tools, extensible by convention. A natural **export target** (for example, "today's routine steps as todo.txt items").

**[O8] Simpletask.** Popular Android todo.txt client, GPL-3.0, about 562 stars. **Archived on 2024-02-13.**
- **Relevance:** Shows that client ecosystems around a format can lose key maintainers. A format outlives its apps, which argues for a well-specified file format over app-locked data.

**[O9] Taskwarrior.** CLI, MIT, about 6.1k stars.
- **Storage:** Version 3 stores data in `taskchampion.sqlite3` and rewrote sync (no more `taskd`).
- **Hooks:** `on-launch`, `on-add`, `on-modify` and `on-exit` hooks receive tasks as JSON lines, in the same format as `task export`.
- **Recurrence:** Uses hidden *template* tasks with a `mask`. Instances are generated ahead of time (`recurrence.limit`), not on completion.
- **Complaints:** A steep learning curve and complex configuration [S2]. Recurrence cannot be completion-relative (monthly tasks drift; the workaround is pinning `due:17th`) [S3].
- **Relevance:** The JSON-lines hook protocol is a good model for extensibility. The recurrence design is a model of what *not* to expose to users.

**[O10] Timewarrior.** CLI time tracker, MIT, about 1.7k stars. Stopwatch-style and backfilled intervals with tags.
- **Integration:** Works with Taskwarrior through the `on-modify.timewarrior` hook: starting a task starts tracking, and completing it stops tracking.
- **Relevance:** Combining a task tool and a time tracker through hooks is a clean pattern. Script myself could log "step started/finished" timestamps and optionally hand them to time trackers.

**[O11] dstask.** Go CLI, MIT, about 1.2k stars. A single binary.
- **Storage:** Tasks live in a git repo (`~/.dstask`), which gives sync, undo and merge-conflict handling.
- **Features:** Markdown notes per task with checklists, contexts, and import from Taskwarrior and GitHub issues. Collaboration is explicitly not a goal.
- **Relevance:** A precedent for "plain files + git = sync and history", with no server to run.

**[O12] ultralist.** Go CLI, MIT, about 950 stars. GTD-style tasks with due dates, projects/contexts, statuses and recurrence, stored in `.todos.json`. Recent activity was not verified. Relevance: low; it confirms that recurrence is a core expectation even in small CLIs.

**[O13] Super Productivity.** MIT, about 23k stars.
- **Concept:** Tasks plus time tracking plus timeboxing. Focus mode offers Pomodoro, Flowtime and countdown sessions, with break reminders.
- **Integrations:** Many issue trackers, and sync via WebDAV, Dropbox or a self-hostable end-to-end encrypted SuperSync. No account needed.
- **Relevance:** It appears in ADHD resource lists [O25] even though it is not ADHD-branded. Its privacy-first, user-chosen-storage stance is a good model.

**[O14] Pomotroid.** MIT, about 5.6k stars, not archived.
- **Features:** Configurable Pomodoro rounds, statistics with a 52-week heatmap, JSON themes, global shortcuts, notifications, and an opt-in local WebSocket server for external tools.
- **Relevance:** The polish expected of a timer, plus a local integration socket that a script-myself player could emulate (for example, for stream-overlay or desk-display use).

**[O15] Mindwtr.** AGPL-3.0, about 2.3k stars, tagged `adhd`.
- **Concept:** Offline GTD (capture, next actions, Focus view, weekly review) with recurring tasks.
- **Design choice:** Explicitly has **no streaks or productivity scores** and starts as a simple list.
- **Integrations:** Imports from Todoist, TickTick and OmniFocus. Exposes a local API and an MCP server.
- **Relevance:** A current, popular ADHD-adjacent open-source project that offers *import from incumbents* and *AI/agent access via MCP*. Both matter for script myself's AI-drafting goal.

**[O16] ilseon.** Kotlin/Android, MIT, about 18 stars (small but well-reasoned).
- **Design:** Shows one context at a time and a single-priority view. **Sequential sub-tasks hide the parent and show only the next step.** Gentle vibration reminders, low-sensory dark theme, capture in under 2 seconds, Wear OS complication.
- **Relevance:** The closest open-source match to script myself's *interaction* philosophy. Its "show only the next step" choice is exactly what a step-through player needs.

**[O17] Flow (Takn-Oghte).** Flutter, offline, SQLite with JSON export. No license file found, so it is *not* clearly open source.
- **Concepts:** One daily "Boulder" task with a predicted completion probability. Evening review without self-blame. Habits phrased as "after [X], [small behavior]" (habit stacking, the same shape as `a -> b`). **Recovery rate instead of streaks.** The focus timer survives app restarts.
- **Relevance:** Strong design ideas for forgiving metrics and cue-based chaining.

**[O18] Leantime.** AGPL-3.0, about 11.9k stars. Project management "built with ADHD, dyslexia and autism in mind". The README does not detail the specific design choices. Relevance: low, as it is team PM. It shows that ND-aware positioning resonates.

**[O19] Pictostick.** CC0 code, Material icons under Apache-2.0.
- **Concept:** A portable ESP32 device (M5StickC Plus2) that shows a scrollable sequence of pictograms. The user checks off activities, and a caretaker edits the weekly schedule via a web UI.
- **Relevance:** The open-source *visual schedule* precedent from autism support. It shows that the same sequence data can drive very different frontends (wearable, icons) and that caregiver/co-author editing is a real use case.

**[O20] just.** CC0-1.0, about 36k stars. "Just a command runner": `justfile` recipes with dependencies and parameters. Relevance: an example of a small, friendly plain-text DSL that won wide adoption by being simpler than `make`. Its syntax ergonomics (named recipes, parameters, readable errors) are worth studying. It runs commands, not humans.

**[O21] Runme.** Apache-2.0, about 2.2k stars. Runs the fenced code blocks of Markdown files so that READMEs and runbooks become executable. Environment persists across steps, and you can check intermediate results. Relevance: proves the "document is the program" model. Script myself could similarly let a Markdown note *contain* a runnable script block.

**[O22] cli-kneeboard.** Rust, MIT, 3 stars (a tiny project). Steps through a Markdown checklist and **saves progress as TOML** so a run can be resumed. The exit code equals the number of unresolved items, so it can serve as a git hook. Relevance: conceptually very close to script myself's player, with resumable progress and machine-readable results. Its tiny adoption suggests the developer-checklist niche alone does not draw users.

**[O23] Do-nothing scripting (Dan Slimmon, 2019).** A pattern rather than a product. A script prints each step of a manual procedure and waits for Enter, or asks for a value stored in a shared context. It automates nothing at first, but each step can later be swapped for code.
- **Claimed benefits:** Less chance of losing your place, lower activation energy for automation, and a growing library of steps. Widely discussed on HN and in follow-up tools.
- **Relevance:** **The conceptual ancestor of script myself.** `wake_up -> brush_teeth` is a do-nothing script for life. Its "gradual automation" path (a step can later trigger a timer, a URL or a command) is a natural extension.

**[O24] StopTimer (and similar interval timers).** An Android app with public source (license not verified). Several intervals per timer run in sequence, each with its own duration and sound, and the sequence can repeat. Relevance: the timing half of a routine player, without names or checklists.

**[O25] awesome-adhd lists and GitHub topics.** XargsUK/awesome-adhd has about 466 stars; the `adhd` topic has about 836 repos. Useful for discovery. Observation: in 2026 the highest-starred `adhd` / `neurodivergent` / `executive-function` repositories are mostly AI-agent skills (Claude Code/MCP output formatting, "chief of staff" setups). There are very few routine runners, which confirms the gap and shows the community's current interest in AI-mediated executive-function support.

**[C1] Routinery (commercial).**
- **Concept:** "Stack your habits, follow the order." Routines are ordered steps with per-step timers, on phone, tablet and watch.
- **Player:** Users describe a guided mode that reads tasks aloud, announces the next step, and allows skipping.
- **Business:** Template library (Atomic Habits, 75 Hard and others). Lifetime-plan pricing.
- **Relevance:** **The primary functional benchmark for the step-through player.**

**[C2] Tiimo (commercial).** A visual timeline with icons and colors, routine builder, mood check-ins, a countdown focus timer and widgets. Built for ADHD/autism using executive-functioning research. Pro tier: **AI turns typed or spoken tasks into steps with time estimates and schedules them.** Relevance: the benchmark for AI drafting and for visual presentation.

**[C3] Brili (commercial).** Dynamic routines for adults and families/kids. You "know where you are, what you have next, when to start", with reminders during tasks and adaptation as the day shifts. Relevance: time-aware routines that adjust to delays, a hard but valuable feature.

**[C4] Llama Life (commercial).** An ADHD-positioned task list where each item gets a time window and a countdown. Also has routines/checklists. Details could not be verified beyond the landing page. Relevance: the "countdown per item" pattern.

**[C5] Goblin Tools (free web, low-cost apps).** Small single-purpose AI tools for neurodivergent users. "Magic ToDo" breaks a task into smaller steps; other tools include Estimator and Compiler. The site warns that outputs are guesses. No source code or license is published. Relevance: **the de-facto benchmark for "AI drafts the steps"**, and a model for honest framing of AI output.

## Patterns worth adopting

1. **Plain text that people can edit, one item per line** ([O4], [O6], [O7]). The data stays readable without the tool, survives app abandonment ([O8]) and works with git ([O11]).
2. **Convention-based extension** (`key:value` in [O7], properties in [O6]). A small core plus open metadata lets the ecosystem grow without breaking parsers.
3. **Forgiving progress metrics** ([O1] habit score, [O17] recovery rate, [O15] no streaks, [O6] min/max interval). These replace binary streaks.
4. **Show only the next step** ([O16], [C1], [O23]). Hide the full list while a routine is running; reveal it on demand.
5. **Step = prompt + wait for confirmation, with skip** ([O23], [O4] `y/n/s`, [C1] skip). Skipping is a first-class, judgment-free outcome.
6. **Resumable runs** ([O22] TOML progress, [O17] timer survives restart). An interrupted routine continues where it stopped.
7. **Per-step optional timer with gentle cues** ([C1], [C4], [O24], [O16] vibration rather than loud alarms).
8. **Gradual automation** ([O23], [O5] auto-habits, [O21]). A step can later become an action (open a URL or app, run a command, start a timer) or be auto-checked by an event.
9. **Hooks with JSON-lines I/O** ([O9], [O10]). A simple, language-agnostic integration contract.
10. **Local-first, no account, user-chosen sync** ([O1], [O13], [O15], [O11] git).
11. **Import from incumbents and an agent API** ([O15] imports Todoist and others and exposes MCP; [O2] HTTP API used by Stream Deck and Home Assistant).
12. **Templates/starter library** ([C1]). It lowers the blank-page barrier, which is itself a task-initiation problem.
13. **Cue-based chaining phrased as "after X, do Y"** ([O17]). It matches script myself's `a -> b` syntax and the habit-stacking literature.
14. **The same script driving several frontends** ([O19] wearable pictograms, [O5] TUI, [C2] visual timeline).

## Anti-patterns / common complaints

1. **Streak resets and punishment mechanics** cause shame and abandonment for many ADHD users. This is reported anecdotally, and some users do like streaks [S1][O3]. Make it opt-in.
2. **Feature and configuration overload**: Taskwarrior is described as having a steep learning curve [S2]; org-mode requires Emacs [O6]. Every extra concept is a barrier for the target users.
3. **Confusing recurrence semantics**: hidden template tasks, look-ahead generation, and drift between "from due date" and "from completion" ([O9][S3]). Org solves it with explicit repeaters, but the syntax is cryptic.
4. **Nagging or redundant notifications** ([O1] #1573 asks again after data was entered; [O1] #172 notifications lost on reboot).
5. **Data silos and no sync**: the most-requested Loop features are sync, multiplatform and auto-export ([O1] #702, #486, #2346).
6. **Abandoned clients**: Simpletask was archived [O8]; Habitica closed code contributions [O3]. Users who depend on one app lose their workflow.
7. **Closed-source routine players** ([C1]-[C4]): subscriptions, lifetime-plan upsells, no export of routines in an open format, and no scripting.
8. **AI output presented as truth**: Goblin Tools explicitly disclaims this [C5]. AI-drafted steps need user review.
9. **Developer-only framing** ([O21], [O22], [O20]): powerful step-through tools whose UX and vocabulary assume engineers, with tiny uptake outside that group.
10. **Unclear licensing** (Flow [O17] has no license file; StopTimer's license is not verified). This blocks reuse and contributions.

## Implications for requirements

Labels: **F** = Functional, **NF** = Non-functional, **C** = Constraint, **R** = Risk.

**DSL and data format**
- **R1 (C)** Script files are UTF-8 plain text, fully readable and editable by hand without the tool. The tool must never require a database to be the source of truth for scripts. [O4][O6][O7][O8]
- **R2 (F)** The DSL supports a sequence (`->`), named blocks (`[study_session]`), per-step durations (`start_exercise(5min)`), optional steps, and comments. Branching and parallel steps can be layered on later without breaking v1 files. [O7 extension model][O20]
- **R3 (F)** Steps accept open `key:value` metadata (for example `note:`, `url:`, `icon:`, `cue:`) that unknown tools ignore. [O7][O6]
- **R4 (NF)** The grammar is specified formally (EBNF plus a conformance test corpus), so that third-party frontends and AI tools can produce valid scripts. [O7][O8 lesson]
- **R5 (F)** Parse errors are friendly and point to the line, in the spirit of `just`. Lenient mode: skip a bad line and continue rather than refusing to run. [O20]
- **R6 (F)** Scheduling and recurrence are explicit and human-readable (for example `every 1d from done`, `3/7`, `weekdays`, plus an optional "earliest/latest" window). Avoid hidden template objects. [O4][O6][O9][S3]

**Interactive player (CLI first)**
- **R7 (F)** The run mode shows one step at a time (current step plus, optionally, "next: …"). The full list is shown only on request. [O16][C1][O23]
- **R8 (F)** Every step offers *done / skip / snooze / quit*. Skipping is recorded neutrally, never as a failure. [O4][O23][C1]
- **R9 (F)** Optional per-step countdown with gentle cues (terminal bell, desktop notification, optional TTS). The timer is never required to advance. [C1][C4][O24][O16]
- **R10 (F)** Runs are resumable after interruption or a crash: progress is persisted after every step. [O22][O17]
- **R11 (F)** A "just start" mode: running with no arguments offers the routine that fits the current time or context, so the user does not have to choose. [C2][C3][O16]
- **R12 (NF)** The player is usable with a minimal number of keystrokes (single key per action) and starts in under about 1 second, because friction at start-up defeats the purpose. [O16 capture under 2 s]
- **R13 (NF)** Low-sensory defaults: no flashing, muted colors, no alarm sounds by default, and a `NO_COLOR`-style switch. [O16]

**Tracking and reminders**
- **R14 (F)** Each run is appended to a plain-text, line-oriented log (timestamp, script, step, outcome, optional duration/comment). Hand-editable, like harsh's log. [O4][O10]
- **R15 (F)** Progress views use *forgiving* metrics (habit strength, recovery rate, completion ratio over a rolling window). Streaks, if offered at all, are opt-in and off by default. [O1][O17][O15][S1][O3]
- **R16 (F)** Reminders are configurable per script. They are deduplicated: no reminder for an already-started or completed run. They survive reboot where the platform allows. [O1 #1573, #172]
- **R17 (R)** Gamification and penalty mechanics can harm the target users. If they are ever added, they must be opt-in and reversible. [O3][S1]

**Extensibility and automation**
- **R18 (F)** Hooks (`on-run-start`, `on-step-done`, `on-run-end`) pass JSON lines on stdin, modeled on Taskwarrior. This enables integration with time trackers such as Timewarrior. [O9][O10]
- **R19 (F)** Gradual automation: a step may carry an action (open URL or app, run a shell command, start a timer), which runs only with explicit user consent per script. [O23][O21][O5]
- **R20 (F)** Event-based auto-completion (for example "mark `open_laptop` done when …") as a later extension. [O5]
- **R21 (NF/R)** Security: executable steps are a code-execution surface. Require explicit trust per script file, especially for AI-generated or shared scripts. [O21][O23]

**Interoperability (import/export)**
- **R22 (F)** Export a script or today's plan to **todo.txt** lines (`+script_name`, `due:`, custom `step:` keys). [O7]
- **R23 (F)** Export the run log to **CSV and JSON**, and support scheduled auto-export, a top request in Loop. [O1 #2346][O2]
- **R24 (F)** Export or bridge recurring items to **iCalendar (.ics) / CalDAV** so that reminders appear in existing calendars. [O2 CalDAV bridge][C2]
- **R25 (F)** Import or convert from **Markdown checklists** (`- [ ] step`) and Org checklists, and export a script as a Markdown checklist, so scripts can live in notes apps (Obsidian, Logseq, Joplin). [O22][O21][O6]
- **R26 (F, later)** Import habit lists from Loop CSV, harsh `habits` files and Taskwarrior JSON export as starting points. [O1][O4][O9]
- **R27 (F, later)** Expose scripts and logs to AI agents through an MCP server or local API, and accept AI-drafted scripts. [O15][O25]

**AI drafting**
- **R28 (F)** AI drafting turns a free-text goal ("get out of the house in the morning") into a *valid DSL script* that the user previews and edits before saving. It never runs automatically. [C5][C2]
- **R29 (NF)** AI output is labeled as a suggestion. The AI feature is optional, pluggable (local or remote model) and not needed for core functions. [C5][O15]
- **R30 (F)** A curated starter-template library (morning, study session, leaving the house, wind-down) ships with the tool. [C1]

**Project and ecosystem**
- **R31 (C)** Local-first: no account and no network needed for core features. Sync is left to the user's tools (git, Syncthing, cloud folder) because scripts are plain files. [O1][O11][O13][O15]
- **R32 (C)** Choose and publish a clear OSI license from day one. Keep the spec under a permissive license so others can implement it. [O17][O24 lesson][O7]
- **R33 (R)** Reach risk: CLI and plain text appeal to a technical subset of ADHD users. Plan the file format and an interpreter library so a mobile, web or wearable frontend can be added later. [O19][C1][C2][O8]
- **R34 (R)** Maintainer and bus-factor risk, as seen in the Simpletask archive and Habitica's contribution freeze. Mitigate with the spec-first design and a small core. [O8][O3]
- **R35 (R)** Differentiation risk: commercial apps already do routine playback well. The open DSL, interoperability and scriptability are the differentiators and must be visible in the MVP. [C1][C3]

## Open questions

1. **Who is the primary user for the MVP:** technical ADHD users happy with a terminal, or a broader audience that needs a GUI/mobile app soon? This decides whether R33 is a v1 or a v2 concern.
2. **Should time be part of the DSL or a separate layer?** Brili/Tiimo-style time awareness ("you are 5 min behind; skip optional steps?") needs start times and durations. Is that in scope?
3. **What semantics should parallel steps have for a single human?** Possible meanings are "do in any order", "background timer while doing X" (for example a kettle boiling), or real concurrency. Review how users phrase this.
4. **Should the run log be plain text (harsh-style) or SQLite (Loop-style) with plain-text export?** There is a trade-off between hand-editability and querying.
5. **Should script myself extend todo.txt or Markdown checklists rather than define a new syntax?** Is a new DSL justified by branching and parallel steps, or would a superset of Markdown checklists reduce adoption friction?
6. **How much should the system respond to skipped or abandoned runs?** For example: never mention them, offer a shorter version, or ask why (Flow's no-blame review [O17]).
7. **Will caregiver or co-author editing be a use case** (parents, coaches, partners), as in Pictostick [O19] and Brili families [C3]?
8. **Which AI deployment is acceptable** (local model, user-supplied API key, hosted)? What privacy guarantees apply to routine data?
9. **Licensing of the format spec versus the implementation** (for example CC0 spec plus MIT or GPL code)?

## References

- [O1] Loop Habit Tracker: https://github.com/iSoron/uhabits (issues: https://github.com/iSoron/uhabits/issues)
- [O2] Beaver Habit Tracker: https://github.com/daya0576/beaverhabits
- [O3] Habitica: https://github.com/HabitRPG/habitica; license: https://github.com/HabitRPG/habitica/blob/develop/LICENSE; overview: https://en.wikipedia.org/wiki/Habitica
- [O4] harsh: https://github.com/wakatara/harsh
- [O5] dijo: https://github.com/oppiliappan/dijo
- [O6] Org mode, Tracking your habits: https://orgmode.org/manual/Tracking-your-habits.html
- [O7] todo.txt format: https://github.com/todotxt/todo.txt
- [O8] Simpletask (archived): https://github.com/mpcjanssen/simpletask-android
- [O9] Taskwarrior: https://github.com/GothenburgBitFactory/taskwarrior; upgrade to v3: https://taskwarrior.org/docs/upgrade-3/; hooks: https://taskwarrior.org/docs/hooks/; recurrence: https://taskwarrior.org/docs/recurrence/
- [O10] Timewarrior: https://github.com/GothenburgBitFactory/timewarrior; Taskwarrior integration: https://timewarrior.net/docs/taskwarrior/
- [O11] dstask: https://github.com/naggie/dstask
- [O12] ultralist: https://github.com/gammons/ultralist
- [O13] Super Productivity: https://github.com/super-productivity/super-productivity
- [O14] Pomotroid: https://github.com/Splode/pomotroid
- [O15] Mindwtr: https://github.com/dongdongbh/Mindwtr
- [O16] ilseon: https://github.com/cladam/ilseon
- [O17] Flow (Takn-Oghte): https://github.com/Mahdi-mortazavi/flow
- [O18] Leantime: https://github.com/Leantime/leantime
- [O19] Pictostick: https://github.com/jsoeterbroek/pictostick; docs: https://pictostick.readthedocs.io/en/latest/intro/introduction.html
- [O20] just: https://github.com/casey/just
- [O21] Runme: https://github.com/runmedev/runme
- [O22] cli-kneeboard: https://github.com/chimbosonic/cli-kneeboard
- [O23] Dan Slimmon, "Do-nothing scripting: the key to gradual automation" (2019): https://blog.danslimmon.com/2019/07/15/do-nothing-scripting-the-key-to-gradual-automation/
- [O24] StopTimer: https://github.com/AdeelMufti/StopTimer; see also TimeR Machine: https://github.com/timer-machine/timer-machine-android
- [O25] XargsUK/awesome-adhd: https://github.com/XargsUK/awesome-adhd; GitHub topics: https://github.com/topics/adhd, https://github.com/topics/executive-function, https://github.com/topics/neurodivergent
- [C1] Routinery: https://www.routinery.app/
- [C2] Tiimo: https://www.tiimoapp.com/
- [C3] Brili: https://brili.com/
- [C4] Llama Life: https://llamalife.co/
- [C5] Goblin Tools: https://goblin.tools/About
- [S1] Secondary commentary on streaks and ADHD (anecdotal, blog-level evidence): https://dev.to/nucleusos/why-streaks-make-adhd-worse-and-what-actually-helps-5147; https://habitdoom.com/blog/streak-anxiety-habit-trackers
- [S2] LWN, todo.txt vs Taskwarrior comparison: https://lwn.net/Articles/824333/
- [S3] r/commandline discussion of Taskwarrior recurrence drift (2020), via mirror: https://redlib.hackliberty.org/r/commandline/comments/jcpd9q/taskwarrior_is_perfect/g9400uu/?context=3
