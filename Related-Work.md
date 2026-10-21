# Related Work

> **RE activity:** Elicitation (background / domain analysis) · **Issue:** [#3](https://github.com/Ghostflamez/ScriptMyself/issues/3) · **Date:** 2026-10-21 · **Status:** draft, pending maintainer review
>
> Desk research carried out with four parallel AI research agents, then synthesised. Nothing on this page is a requirement yet. Items here are **requirement candidates** (`RC-xx`) to be validated with users and decided in later issues.

## Contents

1. [Scope and method](#1-scope-and-method)
2. [Headline insights](#2-headline-insights)
3. [Requirement candidates](#3-requirement-candidates)
4. [Risks](#4-risks)
5. [README foundations to revise](#5-readme-foundations-to-revise)
6. [Guidance for our own elicitation](#6-guidance-for-our-own-elicitation)
7. [Open questions](#7-open-questions)
8. [Suggested follow-up issues](#8-suggested-follow-up-issues)
9. [Verification status](#9-verification-status)

Detailed track reports (full findings and references):

| Track | Page | Keys | Focus |
| --- | --- | --- | --- |
| 1 | [[Behavioral & Clinical Research|Related-Work-Behavioral-Research]] | `B1`–`B41` | Digital interventions for ADHD/procrastination, implementation intentions, JITAIs, habit formation, replication status |
| 2 | [[HCI & Design|Related-Work-HCI-and-Design]] | `H1`–`H30` | How neurodivergent adults use and abandon tools, framing, co-design, cognitive accessibility, streaks, privacy, LLM use |
| 3 | [[Open-Source Landscape|Related-Work-Open-Source-Landscape]] | `O1`–`O25`, `C1`–`C5`, `S1`–`S3` | Habit trackers, plain-text task systems, routine players, ADHD apps, runbooks-as-code |
| 4 | [[DSLs & End-User Programming|Related-Work-DSL-and-End-User-Programming]] | `D1`–`D45` | Trigger-action programming, DSL usability, prior-art formats, formal routine models, LLM generation |

Some sources appear in two tracks under different keys: `B18` = `H1`, `B19` = `H3`, `B36` = `H21`, `B37` = `H8`, `B40` = `H11`, `B11`/`B13` relate to `D30` (Gollwitzer).

---

## 1. Scope and method

- **Question:** what can recent research (≈2019–2026, plus essential older foundations) and existing open-source projects teach the requirements engineering of *script myself*?
- **Method:** four independent desk-research tracks using web search and page fetches; each track produced findings, requirement implications, open questions and references. This page merges them, removes duplicates and resolves overlaps.
- **Evidence rules:** agents were instructed never to fabricate citations; unverifiable claims were dropped or flagged. See [§9](#9-verification-status).
- **Out of scope:** no user data was collected; no implementation decisions are made here.

## 2. Headline insights

1. **The strongest scientific foundation is implementation intentions ("if-then plans"), and the README does not mention it.** Contingent *if-then* plans improve goal attainment and especially *starting* (d = 0.65 in 94 tests; d = .27–.66 in 642 tests, larger with explicit if-then format and rehearsal) [B11][B12][D30]. A decision script *is* an externalised if-then plan. Caveat: ADHD evidence exists only for children in lab tasks [B13][B14]; no adult-ADHD RCT was found.
2. **Several README foundations are weak or contested.** Ego depletion ("decision fatigue") failed two large multi-lab replications [B31][B32]; the Zeigarnik *memory* effect does not replicate while the Ovsiankina *resumption* effect does [B34]; nudging shows no overall effect after bias correction [B35]. See [§5](#5-readme-foundations-to-revise).
3. **Starting is a distinct, under-served pain point, and mainstream tools demand the self-regulation they are meant to provide** [H1][H2][H29]. Users abandon tools with high upkeep [B18][B19]; engagement decay is the norm (≈62% adherence across 79 app RCTs; human contact halves attrition) [B9][H6].
4. **The open-source gap is real but narrow.** No open-source project combines (a) a plain-text routine DSL, (b) a step-through "routine player" built around starting, and (c) habit tracking. Each piece exists separately; the player exists mainly in closed mobile apps (Routinery, Brili, Tiimo) [C1][C2][C3] (Track 3 landscape overview). The *do-nothing scripting* pattern is a direct conceptual ancestor [O23]. Value will come from the combination, openness and ADHD-specific interaction design, not new technology.
5. **Streaks and judgmental feedback are a real risk for this population.** Broken streaks reduce later engagement, worse with self-blame, softened when repairable [B36]; data framing shifts users between rumination and self-compassion [H19][H20]. Several ADHD-oriented OSS projects deliberately drop streaks [O15][O17].
6. **Show only the next step.** Convergent evidence from HCI (gradual subtask reveal [H29]), cognitive accessibility (COGA "Make each step clear", "Do not rely on memory" [H16]), microtask research [B21] and existing tools [O16][C1][O23].
7. **The DSL should be gradual and forgiving.** A one-action-per-line "level 0" should be valid [D14]; syntax choices measurably affect novices [D12]; most trigger-action bugs come from state-vs-event and instant-vs-extended confusion [D3][D4]; tooling (dry-run, linting) helps more than syntax alone [D5][D6].
8. **AI drafting must be grounded, validated and confirmed.** LLMs plan unreliably [D34]; they do better with the user's known action vocabulary and examples [D32][D33] and with grammar in the prompt [D35]. In a home-automation study with users with intellectual disabilities, 33.93% of generated rules had practical errors, 6 with safety implications [D44]. Neurodivergent users already use chatbots for initiation and task breakdown, but report masking, over-reliance and sycophancy risks [H25][H27][H28][H29].
9. **Neurodiversity-affirming framing is a requirement, not a nicety.** ADHD technology research is mostly normalising and rarely co-designed [H8][H9]; goals must be user-defined [B37][H10].
10. **Reach risk:** a CLI/plain-text tool will mainly reach tech-literate users [H5][H25] (also Track 3 overview). The plain-text format matters most as a *portable source of truth* that other frontends and AI tools can produce.

## 3. Requirement candidates

Types: **F** functional · **NF** non-functional · **C** constraint. "Sources" lists the strongest supporting keys; see track pages for detail. Priority is not yet assigned.

### 3.1 Script player (interactive run)

| ID | Candidate | Type | Sources |
| --- | --- | --- | --- |
| RC-01 | **Initiation-first, one step at a time.** Running a script shows only the current step (optionally "next: …"); the full list only on request. The first step should be trivially easy. | F | H29, H16, B21, B38, O16, C1, O23 |
| RC-02 | **No-penalty step actions.** Every step supports *done / skip / later / smaller / back / quit*; skipping is recorded neutrally and never aborts the script by default. | F | H16, H4, B36, O4, O23, D25 |
| RC-03 | **Pause and resume without loss; no timeouts.** Progress is persisted after every step; an interrupted run resumes at the exact step with a visible "where you left off". | F/NF | B34, H16, O22, O17, D27 |
| RC-04 | **Optional, user-defined timing.** Steps may carry durations; both time-based and "until done" steps; no hard-coded pomodoro blocks; optional visible elapsed/remaining time. Timers never block advancing. | F | B20, H4, C1, C4, O24 |
| RC-05 | **Shrinkable steps.** A step can declare a minimum-viable variant (e.g. 5 min → 1 min) that the player offers on hesitation. | F | H29, B38, B21 |
| RC-06 | **Rehearse / dry-run.** Preview a script as an if-then plan and simulate which branches would run, without reminders. | F | B12, D6, D4 |
| RC-07 | **"Just start" entry.** Running with no arguments suggests the routine that fits the current time/context, so the user does not have to choose. | F | C2, C3, O16 |
| RC-08 | **Guilt-free re-entry.** After lapses, a "welcome back" path starts at step 1 without surfacing failure history. | F | B9, H18, H2 |
| RC-09 | **Inspectable state.** "Step 3 of 7 in [morning]; next: make_coffee" is always available. | NF | D27, D25, H16 |

### 3.2 Script language (DSL)

| ID | Candidate | Type | Sources |
| --- | --- | --- | --- |
| RC-10 | **Plain-text source of truth.** Scripts are UTF-8 text files, readable and editable by hand; no database is the source of truth for scripts. | C | O4, O6, O7, O8, H30 |
| RC-11 | **Gradual levels.** One action per line with no special symbols is a valid script ("level 0"); `a -> b -> c` and line-per-step parse to the same structure; advanced constructs are opt-in. | NF | D14, D12, D17 |
| RC-12 | **Implementation-intention triggers.** First-class cues: `when <cue>`, `after <routine/step>` (routine anchor), and clock times. | F | B11, B12, B27, D30, D1 |
| RC-13 | **Construct set for daily routines** (v1 subset to be decided): sequence; named routine + sub-routine call; user-answered choice with rejoin; optional step and fallback; bounded repeat; wait; "while waiting" parallel tracks. | F | D19, D21, D22, D25–D29 |
| RC-14 | **Make step kinds visible:** instantaneous vs extended/timed steps; events vs states in triggers. | F | D3, D7, D17 |
| RC-15 | **Open metadata.** Steps accept light `key:value`-style metadata (note, url, icon, cue, duration) that unknown tools ignore. | F | O7, O6, D17, D23 |
| RC-16 | **Natural-language step names**, including spaces and non-ASCII/CJK, not forced `snake_case`. | C | D17, H16 |
| RC-17 | **Explicit, readable recurrence** (e.g. "every 1d from done", "3 of 7 days", weekdays, optional earliest/latest window); no hidden template objects. | F | O4, O6, O9, S3 |
| RC-18 | **Formal specification.** Publish an EBNF grammar, a JSON Schema for the intermediate representation, and a conformance test corpus. | C | D35, D37, O7, O8 |
| RC-19 | **Forgiving parser and tooling.** Tolerant recovery (unknown words become plain steps); errors with line/column, plain-language explanation, suggested fix, positive tone; accept variants (`->`, `→`, `then`); linter for likely bugs; canonical formatter. | F/NF | D15, D14, D4, D6, H16, O20 |

### 3.3 Tracking and reminders

| ID | Candidate | Type | Sources |
| --- | --- | --- | --- |
| RC-20 | **Forgiving progress, no streaks by default.** Report consistency over rolling windows ("5 of the last 7 days") or habit strength; neutral wording; no broken-streak alerts or red failure marks; any streak feature opt-in with grace/repair. | F/C | B36, H19, H20, O1, O15, O17, B26, B28 |
| RC-21 | **Reminder budget.** Reminders are opt-in, per script, rate-limited, de-duplicated (none for started/finished runs), back off after being ignored, and respect quiet hours. | NF | B24, B25, B22, H6, O1 |
| RC-22 | **Plain-text run log.** Append-only, line-oriented log (timestamp, script, step, outcome, optional duration/comment); export to CSV/JSON. | F | O4, O1, O10 |

### 3.4 AI-assisted drafting

| ID | Candidate | Type | Sources |
| --- | --- | --- | --- |
| RC-23 | **Optional and pluggable.** AI is opt-in; local, user-key or no-AI modes; all core functions work without AI; the CLI shows exactly what would be sent. | C | H25, H23, O15, C5 |
| RC-24 | **Grounded generate → validate → repair pipeline.** Prompt with the grammar, the user's own action vocabulary and example scripts; generate freely, then convert/validate with the parser and feed errors back for bounded repair. | F | D32, D33, D35, D36, D38, D43 |
| RC-25 | **Read-back and confirmation.** Every AI draft is paraphrased in plain language and must be confirmed/edited by the user before saving or scheduling; it never runs automatically; labelled as a suggestion. | F/C | D44, D40, C5 |
| RC-26 | **Small, reflective drafts.** Default to few, small steps; ask for one likely obstacle and add an if-obstacle branch (mental contrasting); prefer reflective questions over agreement ("beneficial friction", anti-sycophancy); preserve the user's own wording; user-controlled granularity. | F | B15, B38, H25, H27, H28, H29 |

### 3.5 Extensibility and interoperability

| ID | Candidate | Type | Sources |
| --- | --- | --- | --- |
| RC-27 | **Hooks and gradual automation.** Lifecycle hooks (`run-start`, `step-done`, `run-end`) with JSON-lines I/O; steps may later carry actions (open URL/app, start timer, run command) only with explicit per-script trust. | F | O9, O10, O23, O21, O5 |
| RC-28 | **Import/export.** Export to Markdown checklists, todo.txt, iCalendar, Mermaid/PlantUML; import Markdown/Org checklists. | F | O7, O22, O6, D18, D19 |
| RC-29 | **Interpreter as a library, separate from the UI**, so non-CLI frontends (mobile, web, wearable) remain possible. | C | O19, H5, C1, C2 |

### 3.6 Cross-cutting constraints

| ID | Candidate | Type | Sources |
| --- | --- | --- | --- |
| RC-30 | **Local-first and private.** No account, no network or telemetry for core features; sync left to the user's tools; documented data inventory. Routine data is health-adjacent. | C | H23, H30, O1, O11, O13 |
| RC-31 | **Non-medical positioning.** No treatment claims; non-medical-advice notice; pointers to assessment and care. | C | B5, B6, H7 |
| RC-32 | **Neurodiversity-affirming product rules.** User-defined goals, no normative routines or productivity scoring; a non-judgmental microcopy style guide; no dark patterns (confirmshaming, guilt re-engagement, artificial urgency). | C | B37/H8, H9, H10, H24, B40 |
| RC-33 | **Cognitively accessible, low-sensory output.** Predictable layout, short plain sentences, no colour-only meaning, no spinners/ASCII art by default, `NO_COLOR`, `--plain`/`--json`, screen-reader friendly; COGA heuristic review. | NF | H16, H17, O16 |
| RC-34 | **Clear licensing** for both the format specification and the implementation. | C | O17, O24, O7 |
| RC-35 | **Planned DSL usability evaluation** (Cognitive Dimensions + task-based tests with non-programmers and people with ADHD) before freezing v1 syntax. | C | D8, D9, D10, D11 |
| RC-36 | **Optional local self-evaluation hooks** (starts/completions) so claims can be tested later, e.g. N-of-1 or micro-randomised designs. | NF | B25, B9 |

## 4. Risks

| ID | Risk | Mitigation candidates | Sources |
| --- | --- | --- | --- |
| RK-01 | **Setup burden defeats the purpose** — writing a script needs the executive function the user lacks. | Templates library, quickstart, AI "draft with me" (RC-23–26), level-0 syntax (RC-11) | H1, H2, B18, C1 |
| RK-02 | **Abandonment after novelty** is the norm. | Guilt-free re-entry (RC-08), forgiving tracking (RC-20), measure easier restarts not streaks | B9, H6, H18 |
| RK-03 | **Rigidity causes stress** when life deviates from the script. | Optional steps, fallbacks, branching, graceful "off-script" exit (RC-02, RC-13) | H4, H29 |
| RK-04 | **CLI reaches mainly tech-literate users.** | Library/UI separation (RC-29), test a non-CLI concept during elicitation | H5, H25, Track 3 overview |
| RK-05 | **Feature creep** turns the DSL into a full workflow language and kills learnability. | Gradual levels, cap on v1 constructs (RC-11, RC-13) | D13, D14 |
| RK-06 | **AI drafts are wrong, unsafe or over-ambitious**, and users may not notice. | RC-24–26 | D34, D42, D44, B38 |
| RK-07 | **Over-reliance on the scaffold** (outage or data loss hurts). | Plain-text, portable, printable scripts (RC-10) | B2, B18 |
| RK-08 | **Displacing effective care** if framed as "overcoming ADHD". | Non-medical positioning (RC-31) | B5, B6 |
| RK-09 | **Executable steps are a code-execution surface**, especially for shared or AI-generated scripts. | Per-script trust (RC-27) | O21, O23 |
| RK-10 | **Differentiation** — commercial apps already do routine playback well. | Make openness, the DSL, interop and scriptability visible in the MVP | C1, C3 |
| RK-11 | **Notifications worsen inattention.** | Reminder budget (RC-21) | B24 |
| RK-12 | **Maintainer / bus-factor risk** (cf. archived Simpletask, Habitica contribution freeze). | Spec-first design, small core (RC-18) | O8, O3 |

## 5. README foundations to revise

From [[Track 1|Related-Work-Behavioral-Research]] §"Weak or contested foundations".

| README foundation | Status | Suggested direction |
| --- | --- | --- |
| Decision fatigue | Weak: ego depletion failed multi-lab replications [B31][B32]; "hungry judges" inflated [B33] | Reframe as *pre-deciding / reducing in-the-moment choices* via if-then planning [B11][B12] |
| Zeigarnik effect | Not supported as a memory effect [B34] | Replace with the Ovsiankina (resumption) effect, or drop |
| Nudges | No overall effect after publication-bias correction [B35] | "Sparing, transparent defaults and prompts"; no general efficacy claim |
| Tiny Habits | Consistent with habit research, but no published RCT results for the branded method [B41] | Cite routine-anchored cue research [B27][B29] instead of the brand |
| Habit loop | Popular-science framing [B30] | "Repetition in a stable context; ~2 months, highly variable" [B26][B28] |
| Chunking | Term refers to working-memory chunking | "Task decomposition into small steps" [B21] |
| Behavioral activation | Evidence is for depression [B39] | Present as inspiration from depression treatment |
| *(missing)* Implementation intentions | Strongest foundation [B11][B12] | Add as the core rationale |

## 6. Guidance for our own elicitation

From [[Track 2|Related-Work-HCI-and-Design]] §"Implications for our elicitation process".

1. **Partners, not subjects:** involve neurodivergent adults (self-identified or diagnosed) as co-designers/advisors [H8][H12][H13][H16].
2. **Write a framing charter first:** support users' own goals, avoid deficit language in all recruitment and interview material; include strengths questions [H8][H9][H10].
3. **Multiple ways to participate:** async surveys, short interviews with breaks, GitHub Discussions, questions in advance, camera-off/chat-only allowed [H12][H14][H15].
4. **Concrete artefacts early:** example scripts and mock CLI transcripts; one idea at a time; shared glossary [H14][H15]; concept speed-dating [H1].
5. **Light, kind diary studies:** minimal optional prompts; missed entries are fine [H11][H18].
6. **Recruit lapsed users and non-users**, not only enthusiasts [H2][H18][H25].
7. **Online communities with care:** paraphrase rather than quote identifiable posts [H2][H27].
8. **Data ethics:** minimal collection, local/encrypted storage, easy withdrawal, no participant data in third-party LLMs without consent [H23][H25].
9. **COGA heuristic review** of DSL and CLI mock-ups [H16]; **Cognitive Dimensions** review of the notation [D8].
10. **Co-design the method itself** after the first sessions [H13].

## 7. Open questions

Merged from all tracks (`T1 OQ5` = open question 5 on the Track 1 page); each should become a decision in a later issue.

| ID | Question | Sources |
| --- | --- | --- |
| OQ-01 | **Primary MVP user:** technical ADHD users comfortable with a terminal, or a broader audience needing a GUI soon? | T1 OQ5, T2 OQ7, T3 OQ1 |
| OQ-02 | **New DSL or a superset of Markdown checklists / todo.txt?** Are branching and parallel steps enough to justify a new syntax? | T3 OQ5, T4 |
| OQ-03 | **Arrow chains vs line-per-step; significant indentation or explicit blocks?** | T4 OQ1–2 |
| OQ-04 | **Parallel semantics for one human:** "any order", "while waiting" background timer, or real concurrency? How to present it without overload? | T4 OQ4, T3 OQ3 |
| OQ-05 | **Time model:** is time in the DSL (durations, deadlines, "at 07:30", behind-schedule adaptation) or a separate layer? | T4 OQ6, T3 OQ2 |
| OQ-06 | **Skip/failure model:** step statuses, defaults on skip (continue / ask / fallback)? | T4 OQ5, T3 OQ6 |
| OQ-07 | **Which cues can a CLI detect** vs must be self-reported? How does a CLI deliver reminders (OS notifications, cron, calendar export)? | T1 OQ2, T2 OQ4 |
| OQ-08 | **Habit tracking at all?** Is any tracking view net positive for this audience, or a separate opt-in module? | T1 OQ4, T2 OQ3 |
| OQ-09 | **AI scope and deployment:** drafting only or live coaching; local / user key / hosted; privacy guarantees for routine data? | T2 OQ5, T3 OQ8, T4 OQ12 |
| OQ-10 | **Social features** (body doubling, sharing, caregiver co-authoring) vs local-first privacy? | T1 OQ6, T2 OQ6, T3 OQ7 |
| OQ-11 | **Keyword localisation** (e.g. Chinese keywords) and natural-language identifiers? | T4 OQ7, OQ15 |
| OQ-12 | **Regulatory exposure:** could adaptive features be classed as a medical device / digital therapeutic? | T1 OQ8 |
| OQ-13 | **Licensing** of the format spec vs implementation? | T3 OQ9 |
| OQ-14 | **Evaluation:** can we run N-of-1 or micro-randomised evaluations of if-then scripts in adults with ADHD? | T1 OQ1 |

## 8. Suggested follow-up issues

Proposals only; to be confirmed by the maintainer before creation.

1. `docs: revise README psychological foundations` — apply [§5](#5-readme-foundations-to-revise).
2. `req: decide MVP target user and interface scope` — resolves OQ-01, RK-04.
3. `req: write the elicitation plan and framing charter` — applies [§6](#6-guidance-for-our-own-elicitation).
4. `req: define stakeholders and user personas`.
5. `req: establish the project glossary` (script, step, routine, cue, run, …).
6. `req: scope the DSL v1 constructs` — RC-11–RC-19, OQ-02–OQ-06.
7. `req: define ethics, privacy and non-medical boundaries` — RC-30–RC-33, OQ-12.
8. `spike: verify flagged citations` — [§9](#9-verification-status).

## 9. Verification status

All references were located during the research session, but some details are second-hand. Before any formal citation, check:

- **Track 1:** [B5] authors/journal unverified (abstract-level only); [B17], [B18] are preprints; several co-author lists / pages marked "from memory" ([B1], [B8], [B10], [B22], [B27], [B39]); [B3], [B4], [B25] titles not verified.
- **Track 2:** ACM pages for [H4], [H25], [H26], [H29] not accessible — content via third-party summaries; [H22], [H27] partly from memory; [H30] not re-fetched; full texts of [H3], [H13], [H17] not obtained. [H3] author initials differ from [B19] — resolve.
- **Track 3:** star counts approximate (2026-10-21); licenses of [O17] and [O24] unverified; [S1] is anecdotal blog-level evidence.
- **Track 4:** [D2], [D45] author lists from memory (DOIs verified); [D24] not fetched; [D26] venue and [D42] first names unverified; [D23] secondary source; several papers abstract-level ([D2]–[D4], [D6]); Brackenbury et al.'s ten bug classes [D4] not yet read in full.

Sources excluded because they could not be verified: a bias-corrected d = 0.36 for implementation intentions, a 2021 *Computers in Human Behavior* "streak guilt" study, Owens et al. (2008).
