---
name: copilot-run
description: Use when the user asks for QC work without naming a task, asks what to do next on a feature under test, or wants several QC steps chained from requirement to release, to pick the right yn-qc skill for each step and hand its output to the next one.
argument-hint: "[what you have or want, e.g. <PRD> | next | PRD to checklist | ready to release?]"
---
# QC copilot

The entry point of the plugin. Work out where the feature is in the QC life cycle, pick the skill for the next step, and carry each step's output into the next one. This skill holds no QC rules of its own: labels, priority, checklist format, ticket format and release criteria live in the skills below and are applied by loading them, never from memory.

When the request clearly names one task (for example "review this ticket"), skip this skill and go straight to the skill that owns it.

## 1. Locate the stage

Decide from what the user gave and what already exists. Ask one question only when two stages fit equally.

| What you see | Stage |
|---|---|
| A PRD, spec, user story or design, and no scenarios yet | 1 |
| Requirement analysis done, no scenario table | 2 |
| Scenarios in the chat, or a set of source documents, and no workbook | 3 |
| A workbook with NOT TESTED rows | 4 |
| Test results (a filled workbook, a run summary, notes from testers) not yet in the data file | 5 |
| A failed case or an observed defect without a ticket | 6 |
| A changed PRD, a new decision, a fix or a new build | 7 |
| A question about releasing, effort or status | 8 |

## 2. Life cycle

| # | Stage | Skill | Argument | Output handed to the next stage | Writes |
|---|---|---|---|---|---|
| 1 | Understand the requirement | `/yn-qc:requirement-review` | tasks 1–2 | Labelled items, open questions (`topic`, `question`, `kind`, `priority`) | nothing |
| 2 | Design scenarios | `/yn-qc:requirement-review` | task 3 (task 4 to check coverage) | Scenario rows in the checklist columns | nothing |
| 3 | Build the checklist | `/yn-qc:checklist-gen` for one feature; `/yn-qc:checklist-import` for a whole document set | `new <PRD>`; `<folder or files>` | Data file, Checklist + RTM workbook, Open Questions file | files |
| 4 | Execute | Testers by hand in the workbook; `/yn-qc:retest-run` through the UI; `/yn-qc:testrun-report` for an automated suite | `[round] [scope]` | Results per test case, a run summary | files; `retest-run` also drives the test site |
| 5 | Record results | `/yn-qc:checklist-gen` | `results` | Rebuilt workbook, counts by priority | files |
| 6 | Log defects | `/yn-qc:ticket-review` | `log bug` or `log improvement` | Ticket text, Issue Log entry | nothing |
| 7 | Handle a change | `/yn-qc:checklist-gen` for scope; `/yn-qc:release-review` for what to retest | `scope-change`; `regression <change>` | Updated checklist, regression list | files (scope only) |
| 8 | Decide the release | `/yn-qc:release-review` | `go/no-go`, `estimate <scope>` or `status report` | Verdict with the numbers behind it | nothing |

Stages repeat: 4 → 5 → 6 loop once per test round, and 7 sends the work back to 1 or 2 for the changed part only.

## 3. Run a step

You run every step yourself, including the ones that write files.

- **Load the skill** for the step and follow it as written, including its output format.
- **`checklist-gen`, `checklist-import` and `retest-run`** are not offered to you as skills, because they start only on a user command. Read the file instead and follow it exactly as if it had been invoked: `${CLAUDE_SKILL_DIR}/../checklist-gen/SKILL.md`, `${CLAUDE_SKILL_DIR}/../checklist-import/SKILL.md`, `${CLAUDE_SKILL_DIR}/../retest-run/SKILL.md`. Inside such a file, `${CLAUDE_SKILL_DIR}` means the folder of the file you read. Where skills are loaded by name and that path does not exist, load the skill by its name.
- **Before a step that writes**, say in one line what it will create or change and where (data file, workbook, Open Questions file, the test site and accounts for `retest-run`), then go on without waiting. Wait for the user only when the request did not ask for that output, when the step would overwrite a file you did not build in this session, or when the target site or account is not the one the user named.
- Before a step, check that the previous stage's output exists; if it does not, run that stage first and say why.
- Pass outputs on unchanged: scenario rows go into the checklist as written, open questions keep their IDs, a ticket cites the test case and question IDs it comes from.

## 4. Chained requests

For a request that spans stages ("from this PRD to a checklist", "retest the fixes and tell me if we can release"):

1. List the stages you will run, in order, with the skill for each. One line per stage.
2. Run them one at a time. Stop only for the cases in section 3 and for an open question that blocks a Critical scenario.
3. After each stage report in three lines: stage done, what it produced (counts and IDs), next step with its command.

With no clear request: locate the stage, say which one it is and why, and propose the next step.

## Common mistakes

- Analysing a requirement or judging a release from memory instead of loading the skill that owns the rules.
- Jumping to a later stage because its input "probably exists" (a verdict without checklist numbers, a checklist without scenarios).
- Running a file-writing step from memory instead of reading that skill's file first, or writing without saying what will change.
- Restarting the whole life cycle after a small change instead of redoing only the affected part.
