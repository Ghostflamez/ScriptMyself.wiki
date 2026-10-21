# Related Work: DSLs & End-User Programming

> Part of the [[Related Work survey|Related-Work]] ([issue #3](https://github.com/Ghostflamez/ScriptMyself/issues/3)). Desk research compiled on 2026-10-21 with AI research agents; **pending maintainer review**. Citation keys `[D…]` are unique across the survey, so they can be referenced from other pages.
>
> Verification notes are kept inline: entries marked *abstract-level*, *from memory*, *not verified* or *preprint* must be checked before formal citation.


*Desk research for "script myself" requirements engineering. Compiled 2026-10-21. Sources were checked by web search or by fetching the pages. For several papers only the abstract or a repository record was available. Those are marked "(abstract-level)" and their detailed findings are not quoted. Syntax snippets marked "verbatim" were copied from official docs. Snippets marked "illustrative" were written by us following the documented syntax.*

---

## Key findings

### 1. Trigger-action programming (TAP): how non-programmers write rules

- **Non-programmers can write if-then rules, which supports a small, rule-like notation.** In a Mechanical Turk study, Ur et al. (CHI 2014) collected 318 participants' wishes for a smart home. Many of those behaviours fit trigger-action form. Participants with no programming experience created rules, including rules with multiple triggers or actions [D1]. A scrape of about 224,590 public IFTTT recipes from more than 100,000 users found wide use, and frequent copying of other users' recipes [D2] (abstract-level). *Implication:* templates and shareable scripts will drive adoption.
- **Users' mental models break on the difference between states and events, and on how long actions last.** Huang & Cakmak (UbiComp 2015) separate trigger types (states vs. events) from action types (instantaneous, extended, sustained). Users interpreted rule behaviour inconsistently and made errors when writing rules for a desired behaviour [D3] (abstract-level). Home Assistant's docs make the same distinction for practitioners. A *trigger* is the event that starts an automation, while a *condition* "check[s] whether something is true at that moment". If Paulus arrives home before sunset, the lights do not turn on at sunset, because the condition was false when the trigger fired [D7]. For us, steps like `start_exercise(5min)` (an extended action) and `make_coffee` (an instantaneous user action) are different kinds of things, and the DSL should make that difference visible.
- **Bugs cluster around timing, control flow and wrong expectations.** Brackenbury et al. (CHI 2019) organised the temporal paradigms a TAP system could use and identified **ten bug classes** related to control flow, timing and inaccurate user expectations. In a study with 153 participants, most bug classes made it harder to predict what a rule would do [D4] (abstract-level; we did not get the full taxonomy, so it should be read before the spec is written).
- **Tools help more than syntax alone.** AutoTap (ICSE 2019) lets novices state the *properties* they want. These are compiled to LTL and the system synthesises or repairs rules. Novices made significantly fewer errors than when writing TAP rules directly [D5]. Trace2TAP (IMWUT 2020) synthesises rules from logs of manual actions and proposes changes when users revert an automation [D45]. EUDebug (CHI 2019) flags likely problems across a whole rule set and offers step-by-step simulation, which helped 15 end users find problems that were otherwise hard to see [D6]. *Implication:* a "dry-run / simulate" mode and static warnings are worth as much as the grammar.

### 2. End-user programming, learnability, error messages, DSL usability methods

- **Syntax choices measurably affect novices.** Stefik & Siebert (TOCE 2013) found that novices using C-style languages (Perl, Java) were not significantly more accurate than with a language whose keywords were chosen at random. Languages that departed from C style (Quorum, Python, Ruby) gave significantly higher accuracy. They also surveyed which words and symbols students found intuitive [D12]. (Caveat: the authors designed Quorum.) *Implication:* choose words and symbols empirically. Do not assume `->`, `{}` or `;` are intuitive.
- **Gradual syntax.** Hedy (Hermans, ICER 2020) starts with no brackets, colons or indentation, for example `print hello` without quotes, and adds syntax level by level [D14]. *Implication:* a "level 0" script could be one action per line, with branching and parallel syntax added only when needed.
- **Blocks vs. text.** In a 5-week quasi-experiment, Weintrop & Wilensky (TOCE 2017) found larger learning gains and more interest in the block-based group. Students in the text group saw their experience as closer to real programming. Confidence and enjoyment did not differ [D13]. *Implication:* plain text is defensible, especially because LLMs and diff tools work on text. A structured editor or visual preview could later lower the entry barrier.
- **Error messages are a known weak spot.** The ITiCSE working group report by Becker et al. reviewed about 330 papers from 1965 to 2019 on programming error messages. A reviewer's summary lists recommendations such as increasing readability, reducing cognitive load, providing context, using a positive tone, and reporting errors at the right time [D15]. This matters even more for users with ADHD, for whom an unfriendly error is another barrier to starting.
- **End-user software engineering.** Ko et al. (ACM CSUR 2011) survey requirements, testing, debugging and reuse by end-user programmers, with cross-cutting factors of risk, reward and self-efficacy [D16]. *Implication:* the cost of learning the DSL has to be much smaller than the perceived reward.
- **Methods for designing and evaluating DSLs.**
  - Mernik, Heering & Sloane (CSUR 2005) give patterns for the decision, analysis, design and implementation phases of DSL development [D11].
  - Cognitive Dimensions of Notations (Green & Petre 1996) offers a vocabulary for notation trade-offs, such as viscosity (resistance to local change), secondary notation (layout and colour), closeness of mapping, and hidden dependencies [D8].
  - USE-ME (Barišić, PhD thesis, and SLE 2017) is a model-driven, iterative way to evaluate DSL usability with end users. It is motivated by a systematic review finding that DSL papers often skip or relax usability evaluation [D9].
  - Usa-DSL (Poltronieri et al., SAC 2018) is a usability evaluation framework, later turned into a process in JUCS 2024, with a heuristic checklist paper in 2021 [D10].
  - *Implication:* the requirements should include a planned DSL usability evaluation (Cognitive Dimensions questionnaire plus task-based tests with non-programmers).

### 3. Existing plain-text formats for procedures (details in the comparison table)

- **Cooklang is the closest analogy** [D17]. Each paragraph is a step, and steps are separated by blank lines. Prose stays readable while entities are marked inline: `@ingredient{qty%unit}`, `#cookware{}`, `~timer{25%minutes}`. Sections use `= Name`, comments use `--`, and metadata is YAML front matter. The lesson is that **the file reads as prose for a human and is still machine-parsable**, including timers that apps can turn into notifications. Cooklang has no branching or parallelism.
- **Ink** and **Yarn Spinner** (interactive narrative) are the closest models for a *CLI that walks a person through choices*. Ink has `=== knot ===`, diverts `-> knot` and choices `+`/`*`, with conditions such as `{not catacombs}` [D21]. Yarn has nodes (`title:` / `---` / `===`), options marked `->`, `<<if>>…<<endif>>` and `<<wait 2>>` [D22]. Both treat "pause, present options, branch" as a basic operation, which is what a guided routine needs.
- **Mermaid and PlantUML** are good *export or visualisation* targets. PlantUML activity diagrams have explicit `fork / fork again / end fork`, `if/then/else/endif` and `repeat … repeat while` [D19]. Mermaid flowcharts are graphs with decision nodes; the docs list a fork/join shape but no parallel-execution semantics [D18]. Neither is a natural authoring language for non-programmers.
- **Gherkin** shows that an English keyword-led grammar (`Given/When/Then/And/But`, `*` as a bullet) works for non-programmer stakeholders. Steps run in order and are bound to code by matching text [D20].
- **TaskPaper**: a line ending in `:` is a project, `- ` starts a task, `@tag(value)` adds metadata, and `@done` marks completion [D23]. It is very lightweight, with no control flow.
- **YAML workflow formats** (GitHub Actions [D24], Home Assistant automations [D7]) are very expressive, but YAML indentation and quoting are hostile to non-programmers. YAML is attractive as an interchange or intermediate representation (IR) format, not as the authoring surface.

### 4. Formal models for routines

- **Behaviour trees** (Colledanchise & Ögren book [D25]; Iovino et al. survey [D26]) compose behaviour from Sequence, Fallback/Selector, Parallel and Decorator nodes, with leaves returning Success/Failure/Running. They are modular and *reactive*. A routine step that "fails" (no coffee left) can fall back to an alternative without the author drawing every transition. The Running status matches long steps like `start_exercise(5min)`.
- **Statecharts** (Harel 1987) add hierarchy, concurrency (orthogonal regions) and communication to state machines [D27]. They are the reference semantics for interrupts, nested routines and parallel tracks, and for being able to answer "where am I now?" during execution.
- **Task models.** ConcurTaskTrees (Paternò) use temporal operators for enabling (sequence), choice, concurrency, disabling (interrupt) and suspend/resume [D28]. A W3C discussion notes that the semantics are clear only for binary operators (abstract-level). HTA (Stanton 2006) decomposes goals into sub-tasks with *plans* that state the order and conditions for running them. It started as a way to find training needs and is still widely used [D29]. HTA's "goal → sub-tasks + plan" structure matches `[study_session] …` blocks closely.
- **Constructs a daily routine needs** (synthesised from D3, D4, D25–D29): sequence; choice or condition (including *user-answered* questions); optional or skippable step; parallel or "while waiting" steps (kettle boils while you brush teeth); timed or extended action (duration, countdown); wait or delay; loop or repeat (bounded: "3 sets"); interrupt/abort with a clean exit; suspend/resume (a phone call in the middle of a routine); sub-routine call and reuse; fallback when a step cannot be done; and triggers (time, manual start, after another routine).
- **Psychology link: implementation intentions.** Gollwitzer (1999) shows that if-then plans ("when situation X arises, I will do Y") hand control of a response to a situational cue and improve goal attainment [D30]. This gives a behavioural justification for making `when <cue> -> <first tiny action>` a first-class construct.

### 5. LLMs generating DSL code and plans

- **Household procedures as programs.** VirtualHome represents household activities as programs, sequences of atomic actions on objects, crowd-sourced through a Scratch-like interface [D31]. Huang et al. (ICML 2022) showed that large LMs can break high-level tasks into mid-level plans zero-shot, but naive plans often are not executable. Translating each step into an *admissible action* improved executability, with a trade-off against correctness [D32]. ProgPrompt prompts the model with program-like specifications of the available actions and objects plus example programs, and reached state-of-the-art results on VirtualHome tasks [D33]. *Implication:* LLM drafting works better when the prompt includes the user's known action vocabulary and example scripts.
- **Planning limits.** PlanBench work by Valmeekam, Kambhampati et al. argues that LLMs, and even reasoning models such as o1, are far from reliable planners [D34]. For us this means the LLM should *draft* scripts, while a deterministic validator and the user make the final decision.
- **Grammars help with DSLs.** Grammar Prompting (NeurIPS 2023) puts a BNF grammar in each demonstration and lets the model predict a specialised grammar before generating. It improved DSL generation, including PDDL planning [D35]. A survey of LLM code generation for low-resource languages and DSLs (accepted at ACM TOSEM) notes that DSL syntax is poorly represented in training data and that benchmarks are lacking [D39]. *Implication:* keep the syntax close to forms LLMs have seen often (Markdown lists, arrows, indentation), and publish a short formal grammar.
- **Constrained and structured output.** JSONSchemaBench (Geng et al., 2025) found that constrained-decoding frameworks differ widely in schema coverage and effectiveness, even though they promise compliance [D37]. Tam et al. (EMNLP Industry 2024) found that strict format constraints can *reduce* reasoning quality. Generating in natural language first and then converting was one option they studied [D36]. *Implication:* a two-step pipeline (NL → free draft → constrained or validated DSL), or generation of a JSON IR from a schema that is then rendered to DSL text.
- **Validation loops work.** In Self-Debugging (ICLR 2024), models use execution feedback and self-explanation to fix their own code, with gains of up to 12% when tests are available [D38]. A parser and linter with machine-readable errors can feed this loop.
- **Evidence from LLMs writing home automations, 2023–2026.**
  - Sasha (IMWUT 2024) handles under-specified goals ("make it cozy") creatively but shows recurring failure patterns [D40].
  - GPT-based Home Assistant generation produced valid JSON for complex commands, with occasional syntax and message errors. A user study (N=56) found it engaging (arXiv preprint) [D41].
  - A WebMedia 2025 comparison of GPT-4o, GPT-4.5 and Gemini 2.5 on HA YAML found task complexity was the main factor. Logic errors were most common, then syntax and entity errors [D42].
  - AwareAuto (arXiv preprint 2024) uses a two-step LLM pipeline for rules with branches and temporal constraints and reports 91.7% intent and feasibility accuracy [D43].
  - **Safety:** with 14 people with intellectual disabilities, 33.93% of rules ChatGPT-4o generated from their natural language contained practical errors. Six included actions with direct safety implications. The authors call for validation mechanisms that non-experts can use [D44].
  - *Implication:* our users (ADHD and procrastination, often non-programmers) may not be able to check generated scripts. Showing the script back in plain language and requiring confirmation is a requirement, not a nice-to-have.

---

## Prior-art syntax comparison

| Format | Domain | Sequence | Branch | Parallel | Time / duration | Plain-text authoring? | Notes for script myself |
|---|---|---|---|---|---|---|---|
| **Cooklang** [D17] | Recipes | Yes (paragraph = step) | No | No | Yes: `~{25%minutes}`, named timers | Yes, prose-first | Best model for "readable prose plus inline entities". Timers can drive notifications. |
| **Ink** [D21] | Interactive narrative | Yes (flow + divert `->`) | Yes (`+`/`*` choices, `{cond}`) | No | No | Yes | Strong "present choice, branch, rejoin (gather)" model for a guided CLI. |
| **Yarn Spinner** [D22] | Game dialogue | Yes (lines in node) | Yes (`->` options, `<<if>>`) | No | `<<wait 2>>` | Yes | Commands in `<<…>>` are a clean extension hook (`<<remind>>`, `<<timer>>`). |
| **Gherkin** [D20] | BDD test specs | Yes (`Given/When/Then/And`) | No (via separate scenarios) | No | No | Yes | Keyword-led English is approachable. Matching step text to bindings is useful for reusable actions. |
| **TaskPaper** [D23] | To-do lists | Implicit (list order) | No | No | Via tags `@due(...)` | Yes | Tags `@tag(value)` are a minimal metadata syntax; `@done` is a status marker. |
| **Mermaid flowchart** [D18] | Diagrams | Yes (`-->`) | Yes (decision `{}` + labelled edges) | Shape only (fork/join) | No | Yes, but graph-oriented | Good *export* for visualising a script. |
| **PlantUML activity** [D19] | UML diagrams | Yes (`:a;`) | `if/then/else/endif` | `fork / fork again / end fork` | No | Yes, but verbose | Its parallel and loop constructs are a reference for semantics. |
| **Home Assistant YAML** [D7] | Home automation | Yes (action list) | Conditions, choose | Yes (parallel actions) | Delays, time triggers | YAML (hard for novices) | Clear trigger/condition/action split. Target for interop. |
| **GitHub Actions YAML** [D24] | CI workflows | Steps in a job | `if:` expressions | Jobs run in parallel unless `needs:` | `timeout-minutes` | YAML | Dependency-graph model (`needs`). Overkill for authoring. |
| **Behaviour trees** [D25,D26] | Robotics / games | Sequence node | Fallback / conditions | Parallel node | Running status, decorators (timeout) | Usually XML or code | Semantics model for interpreter (success/failure/running). |
| **Statecharts** [D27] | Reactive systems | Transitions | Guards | Orthogonal regions | Timed events | Usually visual or code | Semantics for interrupt, suspend, resume and nesting. |
| **CTT / HTA** [D28,D29] | Task analysis | Enabling / plan | Choice / plan conditions | Concurrency | Not core | Diagram / tabular | HTA "goal + subtasks + plan" matches `[routine]` blocks. |

**Syntax snippets**

Cooklang (verbatim examples from the spec [D17]):
```
Place @bacon strips{1%kg} on a baking sheet and glaze with @syrup{1/2%tbsp}.
Bake for ~{25%minutes}.
= Dough
-- Don't burn the roux!
```

Ink (verbatim fragments [D21]):
```
=== london ===
+ {not catacombs} [Visit the catacombs] -> catacombs
+ [Nod curtly.] -> nod
```

Yarn Spinner (verbatim fragments [D22]):
```
title: Start
---
-> Captain: Let's alter our trajectory and break this temporal loop!
<<wait 2>>
<<if $money < 50>>
    Shopkeeper: You can't afford my pies!
    <<stop>>
<<endif>>
===
```

PlantUML activity (verbatim fragments [D19], line breaks restored):
```
start
fork
  :action 1;
fork again
  :action 2;
end fork
if (counter?) equals (5) then
  :print 5;
else
  :print not 5;
endif
stop
```

Mermaid flowchart (illustrative, following the documented flowchart syntax [D18]):
```
flowchart TD
  A[wake_up] --> B[brush_teeth] --> C{coffee left?}
  C -->|yes| D[make_coffee]
  C -->|no| E[make_tea]
```

Gherkin (illustrative, following the reference [D20]):
```
Scenario: Morning start
  Given I am awake
  When I get out of bed
  Then I brush my teeth
  And I make coffee
```

TaskPaper (illustrative, following the documented conventions [D23]):
```
Morning:
- brush teeth @done(2026-10-21)
- make coffee @duration(5m)
```

---

## Implications for requirements

Tags: **F** = Functional, **NF** = Non-functional, **C** = Constraint, **R** = Risk.

### Constructs (language)
- **R-L1 (F)** Support linear sequences written either with arrows on one line (`a -> b -> c`) or one step per line. Both forms parse to the same IR. [D17, D14, D31]
- **R-L2 (F)** Support named routines (`[study_session]`) that other routines can call as a step (sub-routines, as in an HTA goal hierarchy). [D29, D28]
- **R-L3 (F)** Support branching on *user-answered questions* ("coffee left? yes / no"), on simple context (time of day, weekday), and rejoining after the branch (Ink "gather"). [D21, D22, D18]
- **R-L4 (F)** Support "while-waiting" parallelism for a small number of tracks (e.g. kettle plus brushing teeth), with clear join semantics. The CLI must show progress on each track. [D19, D27, D25]
- **R-L5 (F)** Distinguish *instantaneous* steps from *extended or timed* steps (`start_exercise(5min)`), and *events* from *states* in triggers. Make the duration and kind visible in the syntax. [D3, D7, D17]
- **R-L6 (F)** Support optional or skippable steps and a fallback alternative when a step cannot be done (behaviour-tree Fallback). Skipping must never abort the whole script by default. [D25, D26]
- **R-L7 (F)** Support bounded repetition (`repeat 3`) and wait/delay. Unbounded loops should be disallowed or warned about. [D19, D4]
- **R-L8 (F)** Support triggers or cues in an implementation-intention form, `when <cue> -> <first action>` (time, manual start, after another routine). [D30, D1, D7]
- **R-L9 (F)** Support interrupt, abort and suspend/resume of a running script with a well-defined state. [D27, D28]
- **R-L10 (F)** Support inline metadata (duration, reminder, tag, note) with a light marker, in the style of Cooklang `~{5%min}` or TaskPaper `@tag(value)`, and optional YAML front matter for script-level metadata. [D17, D23]

### Readability and learnability
- **R-N1 (NF)** A one-action-per-line script with no special symbols must be valid (a "level 0" subset). Advanced constructs are opt-in, following Hedy's gradual approach. [D14]
- **R-N2 (NF)** Prefer words over punctuation for control flow, and validate keyword and symbol choices with target users (intuitiveness survey plus task accuracy). [D12, D20]
- **R-N3 (NF)** Low viscosity: inserting, reordering or deleting a step must be a one-line edit with no re-indentation or renumbering cascade. [D8]
- **R-N4 (C)** Identifiers must allow natural phrases (spaces, non-ASCII/CJK), as Cooklang does with `{}` terminators, so non-programmers are not forced into `snake_case`. [D17]
- **R-N5 (NF)** Evaluate the DSL with an explicit method: a Cognitive Dimensions analysis plus USE-ME/Usa-DSL-style task-based tests with non-programmers, including people with ADHD, before freezing v1. [D8, D9, D10, D11]

### Error handling and debugging
- **R-E1 (F)** Parser errors must give a line and column, a plain-language explanation, and a suggested fix, in a positive tone. Never show raw parser jargon. [D15]
- **R-E2 (F)** The parser should recover tolerantly. Unknown words become plain action steps rather than errors, so imperfect scripts still run. [D14, D17]
- **R-E3 (F)** A "dry run / simulate" command that walks through the script and timeline without reminders, and shows which branch would run. [D6, D4]
- **R-E4 (F)** A static linter that warns about likely bugs: unreachable steps, branches that never rejoin, unbounded loops, overlapping parallel timers, triggers that conflict with conditions. Base the categories on the Brackenbury bug classes. [D4, D6, D5]
- **R-E5 (NF)** The interpreter state must be inspectable at all times ("you are at step 3 of 7 in [morning]; next: make_coffee"). [D27, D25]

### LLM-friendliness and validation
- **R-A1 (C)** Publish a short formal grammar (EBNF) and a JSON Schema for the IR. Both are used in prompts and for validation. [D35, D37]
- **R-A2 (F)** AI drafting must use a two-step pipeline: (1) the LLM proposes in free or semi-structured text, (2) conversion and validation into the DSL or IR, with parser errors fed back for automatic repair up to N times. [D36, D38, D43]
- **R-A3 (F)** Put the user's own action vocabulary and example scripts in the prompt, so the LLM prefers known (admissible) actions over invented ones. [D32, D33]
- **R-A4 (F)** Every AI-generated script must be shown back in plain language (paraphrase plus step list) and explicitly confirmed by the user before it is saved or scheduled. [D44, D40]
- **R-A5 (NF)** Keep the syntax close to forms common in LLM training data (Markdown lists, `->`, indentation, `#` comments) to reduce low-resource DSL errors. [D39]
- **R-A6 (F)** Canonical formatting (a `fmt` command) so LLM output and hand edits normalise to one style, with stable diffs. [D8, D37]

### Interoperability
- **R-I1 (F)** Export to Mermaid or PlantUML for visualisation. [D18, D19]
- **R-I2 (F)** Treat import/export of Markdown task lists or TaskPaper and of calendar or reminder formats as candidates. Home Assistant YAML is optional and later. [D23, D7]

### Risks
- **R-R1 (R)** The state/event and instant/extended confusion causes scripts that do not behave as users expect. Mitigation: R-L5, R-E3. [D3, D4]
- **R-R2 (R)** LLM drafts contain logic or entity errors, or unsafe or unrealistic steps (e.g. an overloaded schedule), and users may not detect them. Mitigation: R-A2, R-A4. [D42, D44, D34]
- **R-R3 (R)** Feature creep: a full workflow language (YAML, BPMN-like) would destroy the "minimal" promise and the learnability that motivates the project. Mitigation: R-N1, plus a cap on constructs in v1. [D13, D14]
- **R-R4 (R)** Constrained decoding may degrade content quality or be unavailable across providers. Mitigation: validate after generation rather than relying only on constrained decoding. [D36, D37]
- **R-R5 (R)** Error messages that feel judgmental may reinforce avoidance in the target population. Mitigation: R-E1, R-E2. [D15, D16]

---

## Open questions

1. **Arrow chains vs. line-per-step:** must both be supported? Can they be mixed in one script, and does `->` mean "then" only, or also "go to"? (Ink and Yarn use `->` for jumps and options, which may clash with user expectations.)
2. **Whitespace:** is indentation significant (Python/YAML style) or are blocks explicit (`[name] … end`, `===`)? Indentation is readable but fragile in chat and LLM output.
3. **Branch condition sources:** what can a branch test — only user answers, or also time, weekday, previous step outcome, or external sensors? What is the minimal expression language?
4. **Parallel semantics:** is "parallel" real concurrency (multiple timers) or just "do these in any order"? How does the CLI present two active tracks to someone with ADHD without overloading them?
5. **Failure and skip model:** does every step have Success/Skipped/Failed status (behaviour-tree style)? What is the default when a step is skipped: continue, ask, or run the fallback?
6. **Time model:** how are durations, deadlines, timeouts, "at 07:30" triggers and reminders expressed? Do we adopt Cooklang-style `~{5%min}` inline markers or function-call style `(5min)`?
7. **Natural-language identifiers:** are steps free text ("make coffee") or identifiers (`make_coffee`)? Is there a registry or vocabulary of actions, and is it needed for LLM grounding (admissible actions)?
8. **Interrupt and resume:** what happens to a running script when the user quits the CLI, the machine sleeps, or a day passes? Is state persisted?
9. **Gradual levels:** which constructs are in level 0/1/2, and does the parser enforce levels or just document them?
10. **Error strategy:** strict (reject) vs. tolerant (run what can be run plus warnings)? Which errors are fatal?
11. **IR and canonical format:** is the canonical artifact the text file or a JSON IR? Which one is versioned, diffed and shared?
12. **LLM pipeline:** which providers, and is constrained decoding required or only post-validation? How many repair iterations? How is the plain-language read-back generated and checked?
13. **Safety and wellbeing guardrails:** should the validator flag unrealistic total durations, missing breaks, or health-related steps produced by an LLM?
14. **Evaluation plan:** which Cognitive Dimensions and which tasks, with which participants (non-programmers, ADHD), before v1 syntax is frozen?
15. **Localisation:** are keywords English-only, or localisable (e.g. Chinese keywords), as Gherkin supports keywords in many languages? (Gherkin's multi-language support was not verified in this research; to check.)

---

## References

- **[D1]** B. Ur, E. McManus, M. Pak Yong Ho, M. L. Littman. "Practical Trigger-Action Programming in the Smart Home." CHI 2014, pp. 803–812. DOI: 10.1145/2556288.2557420. Summary: https://blog.cs.brown.edu/2014/04/29/michael-littman-chi2014-programming-smart-home/
- **[D2]** B. Ur, M. Pak Yong Ho, S. Brawner, J. Lee, S. Mennicken, N. Picard, D. Schulze, M. L. Littman. "Trigger-Action Programming in the Wild: An Analysis of 200,000 IFTTT Recipes." CHI 2016, pp. 3227–3231. DOI: 10.1145/2858036.2858556. (Author list from memory; DOI verified.)
- **[D3]** J. Huang, M. Cakmak. "Supporting Mental Model Accuracy in Trigger-Action Programming." UbiComp 2015. https://hcrlab.cs.washington.edu/publications/huang2015ubicomp (abstract-level)
- **[D4]** W. Brackenbury, A. Deora, J. Ritchey, J. Vallee, W. He, G. Wang, M. L. Littman, B. Ur. "How Users Interpret Bugs in Trigger-Action Programming." CHI 2019. DOI: 10.1145/3290605.3300782. https://par.nsf.gov/biblio/10106413 (abstract-level)
- **[D5]** L. Zhang, W. He, J. Martinez, N. Brackenbury, S. Lu, B. Ur. "AutoTap: Synthesizing and Repairing Trigger-Action Programs Using LTL Properties." ICSE 2019. https://homes.cs.washington.edu/~jessejm/data/ZhangICSE2019.pdf
- **[D6]** F. Corno, L. De Russis, A. Monge Roffarello. "Empowering End Users in Debugging Trigger-Action Rules." CHI 2019. https://elite.polito.it/research/initiatives/eudebug (abstract-level)
- **[D7]** Home Assistant documentation, "Automation basics." https://www.home-assistant.io/docs/automation/basics/ (accessed 2026-10)
- **[D8]** T. R. G. Green, M. Petre. "Usability Analysis of Visual Programming Environments: A 'Cognitive Dimensions' Framework." Journal of Visual Languages & Computing 7(2):131–174, 1996. DOI: 10.1006/jvlc.1996.0009
- **[D9]** A. Barišić. "Usability Evaluation of Domain-Specific Languages" (USE-ME), PhD thesis, NOVA University of Lisbon. https://run.unl.pt/handle/10362/28928; and A. Barišić, D. Blouin et al., "A Requirements Engineering Approach for Usability-Driven DSL Development," SLE 2017. https://conf.researchr.org/event/sle-2017/sle-2017-papers-a-requirements-engineering-approach-for-usability-driven-dsl-development (co-author list not verified)
- **[D10]** I. Poltronieri, A. F. Zorzo, M. Bernardino, M. de Borba Campos. "Usa-DSL: Usability Evaluation Framework for Domain-Specific Languages." ACM SAC 2018; process version: "Usa-DSL: a Process for Usability Evaluation of Domain-Specific Languages," J. Universal Computer Science, 2024. https://doaj.org/article/7fad20f103ed46ab9fc41f458a91691c
- **[D11]** M. Mernik, J. Heering, A. M. Sloane. "When and How to Develop Domain-Specific Languages." ACM Computing Surveys 37(4):316–344, 2005. DOI: 10.1145/1118890.1118892
- **[D12]** A. Stefik, S. Siebert. "An Empirical Investigation into Programming Language Syntax." ACM Transactions on Computing Education 13(4), 2013. https://www.vidarholen.net/~vidar/An_Empirical_Investigation_into_Programming_Language_Syntax.pdf
- **[D13]** D. Weintrop, U. Wilensky. "Comparing Block-Based and Text-Based Programming in High School Computer Science Classrooms." ACM Transactions on Computing Education 18(1), 2017. https://ccl.northwestern.edu/2017/a3_weintrop_wilensky.pdf
- **[D14]** F. Hermans. "Hedy: A Gradual Language for Programming Education." ICER 2020. DOI: 10.1145/3372782.3406262. https://hedy.org/research/Hedy_A_Gradual_Language_for_Programming_Education_2020.pdf
- **[D15]** B. A. Becker, P. Denny, R. Pettit, D. Bouchard, D. J. Bouvier, B. Harrington, A. Kamil, A. Karkare, C. McDonald, P.-M. Osera, J. L. Pearce, J. Prather. "Compiler Error Messages Considered Unhelpful: The Landscape of Text-Based Programming Error Message Research." ITiCSE-WGR 2019, pp. 177–210. DOI: 10.1145/3344429.3372508
- **[D16]** A. J. Ko, R. Abraham, L. Beckwith, A. Blackwell, M. Burnett, M. Erwig, C. Scaffidi, J. Lawrance, H. Lieberman, B. Myers, M. B. Rosson, G. Rothermel, M. Shaw, S. Wiedenbeck. "The State of the Art in End-User Software Engineering." ACM Computing Surveys 43(3), Art. 21, 2011. DOI: 10.1145/1922649.1922658
- **[D17]** Cooklang Specification. https://cooklang.org/docs/spec/ ; https://github.com/cooklang/spec (accessed 2026-10)
- **[D18]** Mermaid documentation, "Flowcharts – Basic Syntax." https://mermaid.js.org/syntax/flowchart.html (accessed 2026-10)
- **[D19]** PlantUML, "Activity Diagram (new syntax)." https://plantuml.com/activity-diagram-beta (accessed 2026-10)
- **[D20]** Cucumber, "Gherkin Reference." https://cucumber.io/docs/gherkin/reference/ (accessed 2026-10)
- **[D21]** inkle, "Writing web-based interactive fiction with ink" (ink tutorial). https://www.inklestudios.com/ink/web-tutorial/ (accessed 2026-10)
- **[D22]** Yarn Spinner documentation, "Options" and "Commands." https://docs.yarnspinner.dev/write-yarn-scripts/scripting-fundamentals/options ; https://docs.yarnspinner.dev/write-yarn-scripts/scripting-fundamentals/commands (accessed 2026-10)
- **[D23]** TaskPaper format (Hog Bay Software); conventions as documented in Editorial, "Writing Todo Lists." https://omz-software.com/editorial/docs/ios/editorial_writing_todo_lists.html (secondary source; official spec not checked)
- **[D24]** GitHub Docs, "Workflow syntax for GitHub Actions." https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions (not fetched in this session; features cited from general knowledge — verify)
- **[D25]** M. Colledanchise, P. Ögren. *Behavior Trees in Robotics and AI: An Introduction.* CRC Press (Chapman & Hall/CRC AI and Robotics Series), 2018. arXiv:1709.00084. https://arxiv.org/abs/1709.00084
- **[D26]** M. Iovino, E. Scukins, J. Styrud, P. Ögren, C. Smith. "A Survey of Behavior Trees in Robotics and AI." arXiv:2005.05842 (journal version in Robotics and Autonomous Systems, 2022 — venue from memory, verify). https://arxiv.org/abs/2005.05842
- **[D27]** D. Harel. "Statecharts: A Visual Formalism for Complex Systems." Science of Computer Programming 8(3):231–274, 1987. https://www.inf.ed.ac.uk/teaching/courses/seoc/2006_2007/resources/statecharts.pdf
- **[D28]** F. Paternò, ConcurTaskTrees (CTT); W3C Model-Based UI Incubator wiki, "ConcurTaskTrees." https://www.w3.org/2005/Incubator/model-based-ui/wiki/ConcurTaskTrees.html (secondary; primary: Paternò's chapter in *The Handbook of Task Analysis for HCI*, 2003/2004 — not consulted)
- **[D29]** N. A. Stanton. "Hierarchical Task Analysis: Developments, Applications and Extensions." Applied Ergonomics 37(1):55–79, 2006. https://bura.brunel.ac.uk/handle/2438/1423
- **[D30]** P. M. Gollwitzer. "Implementation Intentions: Strong Effects of Simple Plans." American Psychologist 54(7):493–503, 1999. DOI: 10.1037/0003-066X.54.7.493
- **[D31]** X. Puig, K. Ra, M. Boben, J. Li, T. Wang, S. Fidler, A. Torralba. "VirtualHome: Simulating Household Activities via Programs." CVPR 2018, pp. 8494–8502. arXiv:1806.07011
- **[D32]** W. Huang, P. Abbeel, D. Pathak, I. Mordatch. "Language Models as Zero-Shot Planners: Extracting Actionable Knowledge for Embodied Agents." ICML 2022, pp. 9118–9147. arXiv:2201.07207
- **[D33]** I. Singh et al. "ProgPrompt: Generating Situated Robot Task Plans Using Large Language Models." ICRA 2023. arXiv:2209.11302
- **[D34]** K. Valmeekam et al. "Large Language Models Still Can't Plan" / PlanBench (arXiv:2206.10498); K. Valmeekam, K. Stechly, S. Kambhampati, "LLMs Still Can't Plan; Can LRMs? A Preliminary Evaluation of OpenAI's o1 on PlanBench," arXiv:2409.13373 (NeurIPS 2024 workshop). (Preprints)
- **[D35]** B. Wang, Z. Wang, X. Wang, Y. Cao, R. A. Saurous, Y. Kim. "Grammar Prompting for Domain-Specific Language Generation with Large Language Models." NeurIPS 2023. arXiv:2305.19234
- **[D36]** Z. R. Tam et al. "Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models." EMNLP 2024 Industry Track. arXiv:2408.02442
- **[D37]** S. Geng et al. "JSONSchemaBench: A Rigorous Benchmark of Structured Outputs for Language Models" (v2: "Generating Structured Outputs from Language Models: Benchmark and Studies"). arXiv:2501.10868, 2025 (preprint; ICML 2025 ES-FoMo workshop).
- **[D38]** X. Chen, M. Lin, N. Schärli, D. Zhou. "Teaching Large Language Models to Self-Debug." ICLR 2024. arXiv:2304.05128
- **[D39]** S. Joel, J. J. Wu, F. Fard. "A Survey on LLM-based Code Generation for Low-Resource and Domain-Specific Programming Languages." arXiv:2410.03981 (accepted at ACM TOSEM per v3).
- **[D40]** E. King, H. Yu, S. Lee, C. Julien. "Sasha: Creative Goal-Oriented Reasoning in Smart Homes with Large Language Models." Proc. ACM IMWUT 8(1), Art. 12, 2024. arXiv:2305.09802
- **[D41]** M. Giudici, A. Sironi, I. Villa, S. Scherini, F. Garzotto. "Generating HomeAssistant Automations Using an LLM-based Chatbot." arXiv:2505.02802, 2025 (preprint).
- **[D42]** Cruz, Rettore, Santos. "Análise do uso de Modelos de Linguagem de Grande Escala na Geração de Códigos para Automação Residencial." WebMedia 2025 (SBC, in Portuguese). https://sol.sbc.org.br/index.php/webmedia/article/view/37946 (first names not verified)
- **[D43]** Y. Shi, X. Liu, C. Yu, T. Yang, C. Gao, C. Liang, Y. Shi. "Bridging the Gap between Natural User Expression with Complex Automation Programming in Smart Homes" (AwareAuto). arXiv:2408.12687, 2024 (preprint).
- **[D44]** M. Andrao, D. Morra, G. Schiavo. "Do Ambiguous Prompts Lead to Risky Behavior? Insights from a Home Automation Study with Individuals with Intellectual Disabilities." CoPDA 2026 workshop (CEUR-WS Vol-4216). https://ceur-ws.org/Vol-4216/paper11.pdf
- **[D45]** L. Zhang, W. He, O. Morkved, V. Zhao, M. L. Littman, S. Lu, B. Ur. "Trace2TAP: Synthesizing Trigger-Action Programs from Traces of Behavior." Proc. ACM IMWUT 4(3), 2020. DOI: 10.1145/3411838 (author list from memory; DOI verified via Crossref link).
