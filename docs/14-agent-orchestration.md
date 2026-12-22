# itcoin: Agent Orchestration

## 1. Setup

| Item | Decision |
|---|---|
| Number of agents | **One** Claude Code agent does every task in order (D-093). |
| Role name | **Builder**: backend, frontend, financial logic, tests and README. |
| Clock time | About equal to agent time, ~12.65 h (17 §4), plus the owner's checkpoint reviews. |
| Why one agent | The owner's choice. No two agents ever edit the same file, so there are no merge conflicts. Parallel work is not used. |

## 2. What the builder reads, in order

1. This file.
2. `00-project-overview.md` (key numbers, glossary).
3. `16-decisions-and-open-questions.md`. **The decision log wins** over every other document.
4. `13-development-tasks.md`. Then, for each task, the documents listed under "Docs".

## 3. Rules

| # | Rule |
|---|---|
| R1 | Build only what the documents specify. No extra features, pages, endpoints or settings (D-094). |
| R2 | Use only approved technology: the stack in 00 §5. Framework companion packages are approved (D-098). Anything else needs the owner's approval first. |
| R3 | **Stop and ask the owner** when: a needed rule is missing; two documents disagree; a provider's real response differs from 09; a task will exceed its estimate by more than 50%; a test cannot pass without changing a business rule; any step would need real money, real personal data or a public deployment. Write the question with the options you see; do not pick one yourself. |
| R4 | Never weaken a money or security rule to make something pass (rounding direction, transactions, conditional debits, cookie flags, guards). |
| R5 | Money is always a decimal string or decimal.js value. Never a JavaScript `Number` (D-043). |
| R6 | Never commit `.env` files, secrets or real SMTP credentials. Commit `.env.example` with placeholders. |
| R7 | Keep the code teachable (03 §4): clear names, one module per domain, short "why" comments on money, price and security logic. |
| R8 | Do not change any document. Report needed changes to the owner instead. |

## 4. Per-subtask loop

Work is done in the small subtasks of 13 (T-xx.y), in number order.

1. Read the subtask row and the task's listed documents (only the sections needed).
2. Implement.
3. Run lint and the tests that exist so far.
4. Check the subtask's "Done when" condition.
5. Commit with the message `T-xx.y: <short title>`.
6. Tick the subtask in `TASKS.md` and write the hours used (§6).

## 5. Checkpoints with the owner

| CP | After | Pause and report |
|---|---|---|
| CP-1 | T-04.6 | Live prices for all 20 assets; which providers answered |
| CP-2 | T-05.3 | Whether xaus.com has silver daily history (F-008). Wait for the owner's decision if not. |
| CP-3 | T-17.5 | Backend done; test results; hours used so far vs plan |
| CP-4 | T-15.4 | UI ready for review in both themes, desktop and phone |
| CP-5 | T-19.2 | Delivery checklist (15 §9) |

At each checkpoint the builder continues only after the owner answers, unless the owner has said to continue without stopping.

## 6. Progress tracking

`TASKS.md` in the project root is the only tracker. It lists every subtask with a checkbox.
- Tick a subtask only when its "Done when" check passes, and add the hours used, e.g. `· used 0.12 h`.
- If buffer time (T-20.2) was spent on it, add `· buffer 0.05 h`.
- Questions for the owner go in its "Open questions" section and are removed once answered.

## 7. Shared interfaces

There is one agent, so the only contracts are between backend and frontend:
- **API contract:** `06-api-specification.md` and the Swagger page. The frontend uses exactly these shapes and error codes.
- **Formatting contract:** `10-ui-ux-specification.md` §7.
- **Data contract:** `05-database-design.md`.

## 8. If more agents are used later

Not planned (D-093). If the owner changes this, the safe split is: backend tasks (T-01 to T-09, T-16, T-17) for one agent, and frontend tasks (T-10 to T-15, T-18) for another, starting after T-01. The API specification is the contract between them. Only the owner can approve such a change.

## 9. Model, effort and token use (D-099)

Code quality comes first. Within that, spend tokens only where they buy quality.

### 9.1 Choosing the model

| Rule | |
|---|---|
| M1 | Use the model and effort written on each **subtask** in 13 (§4 there has the summary). Set them before starting (`/model`, and the effort setting). |
| M2 | **Escalate once, only when needed:** if a subtask fails its "Done when" check twice, switch one step up for the fix only (Sonnet → Opus, or medium → high), then switch back. |
| M3 | **Never go below the label** on an Opus-labelled subtask (auth tokens and guards, prices, wallet core, deposits, trades, top-up, money tests), even to save tokens. |
| M4 | Haiku subtasks (T-01.1, T-04.1, T-09.5, T-10.6, T-19.1) can run as a Haiku 5.5 subagent at low effort with a short, self-contained prompt (only the table it needs). The task's main model reviews the output before it is committed. |
| M5 | **T-20.1 money-core review**, right after T-08.3: a fresh session on Opus 5.5 · high that reads only `08-wallet-and-financial-engine.md` and the `common/`, `wallet/`, `transactions/`, `trades/` and `deposits/` code, and reports problems without editing. The builder fixes what it finds. |

### 9.2 Saving tokens

| Rule | |
|---|---|
| S1 | **Group, then reset.** Run consecutive subtasks of the same task and the same model in one session. Start a fresh session (or `/clear`) when the task or the model changes. `TASKS.md` and the docs are the memory; nothing else needs carrying over. |
| S2 | **Read only what the task lists.** For `02-functional-requirements.md` (about 91 KB), read only the sections of the features named in the task, never the whole file. |
| S3 | Search before reading: use grep or targeted reads with line ranges instead of opening whole files. |
| S4 | Run tests quietly and print only failures (Jest `--silent`, Playwright `--reporter=line`). Re-run only the failing test file while fixing. |
| S5 | Never paste large outputs, logs or generated files into the conversation. Summarise them in one line in `TASKS.md` if they matter. |
| S6 | Keep `TASKS.md` short: tick, hours, and open questions only while they are open. |
| S7 | Don't re-explain the plan or narrate each step. Do the task, check the acceptance criteria and commit. |

### 9.3 Prompt to start a session

Set the model and effort shown on the first subtask, then paste this into a fresh session, replacing the IDs:

```text
Do subtasks T-xx.a to T-xx.b from docs/13-development-tasks.md, one at a time, in order.
First read docs/14-agent-orchestration.md and TASKS.md, then only the docs and sections listed for task T-xx.
Follow the rules in 14 (stop and ask if anything is missing or contradictory).
After each subtask passes its "Done when" check: commit as "T-xx.y: <title>", tick it in TASKS.md with the hours used.
Stop when the next subtask needs a different model, or at a checkpoint.
```
