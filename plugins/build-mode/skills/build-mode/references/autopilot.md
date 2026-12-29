# Autopilot - a queued run

In the normal loop the user carries every message between the two sides. They type `/next`, and many paste Claude Code's plan here, paste the reply back, and paste the result here again. They add judgement at two points only: when they approve the idea, and when they look at the finished thing. Autopilot removes the carrying and keeps both judgements. Cowork queues several jobs at once, Claude Code works through them one at a time with every check it runs today, and the user comes back to a finished run.

**It is opt-in, per project and per run.** The user asks for it: "start autopilot", "run tonight", "queue these up", "let it run". Never switch it on because it would be quicker, and never suggest it in a handover. A project where it is off works exactly as before, and `/next` keeps working on a project where it is on.

Autopilot is new and has not been through many runs. Anything that behaves differently from this file gets logged as a `[skill]` note at the next Sync (SKILL.md, Learn).

## Contents

1. [What changes](#what-changes)
2. [Before switching it on](#before-switching-it-on)
3. [Choosing the jobs](#choosing-the-jobs)
4. [Writing a queued job](#writing-a-queued-job)
5. [docs/AUTOPILOT.md](#docsautopilotmd)
6. [Switching on](#switching-on)
7. [While a run is on](#while-a-run-is-on)
8. [What Claude Code does](#what-claude-code-does)
9. [After the run: Sync](#after-the-run-sync)
10. [Branch mode](#branch-mode) and [before the live line](#before-the-live-line)
11. [Running overnight](#running-overnight)
12. [What stays with the user](#what-stays-with-the-user)

## What changes

| | Normal loop | Autopilot run |
|---|---|---|
| Jobs handed over | One, in `docs/next-prompt.md` | Several, in `docs/queue/`, listed in `docs/AUTOPILOT.md` |
| Who starts work | The user types `/next` for each job | The user types `/autopilot` once for the run |
| Who reads the plan | The user, with Cowork's help | The `code-reviewer` agent, against the job and the docs. A plan with anything risky in it is not built: it waits for the user |
| Checks on each job | The reviewer, then `/checkpoint` | The same, unchanged |
| Pushing | Decided per job by `/checkpoint` | Once, when the run ends, by the same rules and behind the same push prompt |
| Sync | After each job | After the run, covering every job in it |
| Going live | The user merges | The user merges |

Nothing about permissions changes. `settings.json` is the same file, the `ask` rule on `git push` still stops every push for the user's yes, and Claude Code and Cowork still never merge.

**Why the plan check can move.** The plan is the user's review because they cannot read a diff, and in practice many bring it here to be checked. Everything Cowork checks it against is already in the repo: the job, `docs/ARCHITECTURE.md`, `docs/DESIGN.md`, `docs/LEARNINGS.md`. So a fresh pair of eyes inside Claude Code can make the same check against the same documents. What cannot move is the judgement about risk, which is why a plan that lists anything risky stops and waits for them.

## Before switching it on

Check all five, and say which one failed rather than switching on anyway.

1. **The project has the command.** `.claude/skills/autopilot/SKILL.md` exists, and `.claude/agents/code-reviewer.md` has a Plan check section. If either is missing, the project predates autopilot: run Upgrade first (`upgrade.md`). The user asking for autopilot counts as the user asking for that Upgrade.
2. **Phase 0 is finished.** The skeleton, the first deploy and the database connection need the user's dashboard steps and a pre-approved push. They are never queued.
3. **Nothing is half-checked.** No task is `[~]`, `[?]` or `[!]`. If one is, Sync or Unblock it first, so the run starts from a known-good state.
4. **No unsaved work.** `git status --short` shows nothing outside `docs/`.
5. **In branch mode, no pull request is open.** A run opens one of its own, and two open at once collide (`branch-mode.md`).

## Choosing the jobs

Go down the unticked tasks in `docs/ROADMAP.md` in order. Leave out each task that should not run without the user, and every task that builds on one you left out. A later task that stands on its own can still be queued: that is what the Needs line is for.

Leave out:

- an `[@]` task, or anything that needs them in a dashboard
- a Go live task, a first deploy, or a change of host
- a task whose prompt cannot be written today because it depends on how an earlier one turns out. Design polish and Design pass tasks are always this kind: they start from a Sync score that does not exist yet
- a task that deletes data, sends or posts anything, costs money to run, or cannot be undone, either while it is built or in what the finished feature lets a user do. It would be held at the plan check anyway, and leaving it out saves the run a stop. It goes through `/next`, with the plan in front of the user
- a task that changes the database in any way, unless it is pre-approved as Database changes, below, sets out

### Database changes

Code can always be put back. Data cannot, which is why the database gets its own rule. A run may change the database only when Cowork has written the exact change into the job and the user has approved it before the run. That puts Cowork's check in front of the build as well as after it. Claude Code never decides a database change on its own during a run.

A database job can be queued when all four hold:

1. **Cowork designs the change, not Claude Code.** Work it out from the Data model in `docs/ARCHITECTURE.md` and write it into the job's Database block: every table, column or index added, changed or removed, by its exact name. If you cannot say exactly what the change is without seeing how an earlier job turns out, the job is not ready for a run.
2. **The user has seen it in plain English.** In the approval table, each database job gets a line under it: what is added, what is changed, what is removed, and what information would be lost. "Removes the fax number column. Any fax numbers saved so far are gone for good." Their yes covers those words, so do not soften them.
3. **Local builds do not use the live database.** `docs/ARCHITECTURE.md` must say so, in a `Local development database:` line under Environment variables. If the line is missing, database jobs stay out of runs until it is there. Getting it is one small `/next` task: Claude Code works out whether local builds point at the live database and writes `separate` or `the live one`, never the connection string itself. If the answer is the live one, every database job stays with `/next`.
4. **A backup is confirmed, for anything that changes or removes what is already there on a project past its live line.** Check it today, do not assume it: the host's backup setting through its MCP, or the ticked roadmap task that switched backups on. Say in the block how you confirmed it. No confirmed backup, no run: the job goes through `/next`. Before the live line there is no real data yet, so no backup is needed.

A pre-approved removal is the one case where a run deletes data, which is why it needs the exact words, the yes and the backup.

`/autopilot` then makes exactly the change in the block and nothing more. A database change the block does not name, or a job that touches the database with no block, is held like any other risky plan.

On a live project the change reaches real data only when the user merges, and the merge line says in plain words what the run does to the database (Branch mode, below). Before the live line it runs when they approve the push.

**Three jobs is the default for a first run on a project, and five is the most in one run.** One Claude Code session holds every job of the run, and a session that has built five things has little room left to think about a sixth (Context hygiene, `claude-code-setup.md`). More than five is two runs with `/clear` between them. Say the number you picked and let the user change it.

**Show the user the list before writing anything**, as one small table: the ID, what a user will notice, and what it needs first. Under a database job, the plain-English line from Database changes, above. Under the table, one line for each task you left out and why. Their yes to that table is the approval that used to happen plan by plan, so do not skip it. Only after the yes do the job files and `docs/AUTOPILOT.md` get written.

## Writing a queued job

Each job is a full prompt in the standard shape from `prompt-recipes.md`, saved as `docs/queue/<ID>.md` (for example `docs/queue/M3-T2.md`). It must stand alone exactly as a `/next` prompt does. Five differences:

1. **No plan-mode line.** Plan mode waits for an approval nobody is there to give. `/autopilot` has Claude Code write the plan to `docs/plans/<ID>.md` and have it checked instead.
2. **A Needs line under the title**: `**Needs:** M3-T1`, or `**Needs:** nothing`. List every queued job this one builds on. When a job is held, `/autopilot` passes over the jobs that need it and carries on with the ones that do not, so a wrong `nothing` means building on something that is not there.
3. **Before you finish reads as below.** The reviewer line is unchanged. The `/checkpoint` line drops the sentence about pushing, and the last line changes:

   ```markdown
   ## Before you finish
   - Run `@agent-code-reviewer` on the files you changed. Fix anything it marks critical or
     warning, say what you changed, then run `/checkpoint`.
   - `/checkpoint` builds, checks what you made the way this project checks it, then
     commits. It does not push during a run.
   - Do not start another job yourself. `/autopilot` decides what comes next.
   ```

4. **In branch mode, no start line and no pull-request line.** The run has one branch and one pull request (Branch mode, below).
5. **A Database block under Needs, on any job that changes the database.** Write it only when the four conditions under Database changes hold. `/autopilot` makes exactly this change, and holds the job if it arrives without the block or its plan needs anything the block does not name:

   ```markdown
   **Database:** <every table, column or index added, changed or removed, by exact name>
   Lost: <what information goes for good, or "nothing">
   Local builds: separate database, not the live one (docs/ARCHITECTURE.md)
   Backup: <how it was confirmed today, or "not needed: nothing changed or removed", or "not needed: before the live line">
   ```

Do not describe how an earlier queued job was built. Point at `docs/ARCHITECTURE.md` and at the files the job itself names, which will be true by the time it runs. "The table you added in the last job" is the Assuming context anti-pattern with a delay on it.

Job files are not edited once a run has reached them, and are never deleted. They are the record of what was asked, which `docs/next-prompt.md` loses every time it is overwritten.

## docs/AUTOPILOT.md

The switch and the running order. Cowork writes it. Claude Code only reads it, and reads it again before every job.

```markdown
# Autopilot

State: on
Run: 2026-12-19-a
Limit: 3 jobs
Stop at: 2026-12-20 07:00

## Order
1. M3-T1 - Invoice list
2. M3-T2 - Invoice filters
3. M3-T3 - CSV export

## Notes
<Anything Claude Code should know for this run, or "none".>
```

- **State** is `on`, `paused` or `off`. Anything else, or no file, means off.
- **Run** names the run: the date and a letter. In branch mode it names the branch too.
- **Limit** is how many jobs this run may build. A held job does not count.
- **Stop at** is optional: no new job starts after it. Write the full date and time in the user's local time, because a bare `07:00` read at 23:00 looks as if it has already passed. Use the time the user gives. If they give none, leave the line out.
- **Order** is the only thing that decides what runs next. "Do this next" means moving a line up, not reshuffling the roadmap.

## Switching on

After the user's yes: write the job files, then `docs/AUTOPILOT.md` with `State: on`, then hand over in the usual three lines:

```
**What changed:** Three jobs are queued and autopilot is on for this project.
**Anything risky?** No. Nothing is pushed or put live without you.
**What you need to do:** Open Claude Code in the project folder and type /autopilot

---

Queued: M3-T1 Invoice list, M3-T2 Invoice filters, M3-T3 CSV export
It stops after 3 jobs, or sooner if a check fails or a plan has something risky in it.
Say "pause" here at any time. Say "done" here when Claude Code says "Autopilot run ended".
```

## While a run is on

Claude Code is writing to the same folder, so keep out of its way.

- **Cowork writes only** `docs/AUTOPILOT.md`, new files in `docs/queue/`, and single-line additions to `docs/ROADMAP.md` made straight after reading it fresh. Never write the roadmap back from a copy read earlier in the conversation: Claude Code ticks it as it goes, and an old copy would untick a finished job. Leave `docs/PROGRESS.md` alone until the run has ended.
- **"Pause."** Set `State: paused`. Claude Code finishes the job it is on, including its `/checkpoint`, then stops without pushing and prints `Autopilot paused`. Tell the user that is what happens, so they do not expect an instant stop, and say where the run stands from the roadmap and progress log. If nothing shows it has started, say that too.
- **"Carry on."** Set `State: on`. If Claude Code has already stopped, the user types `/autopilot` again and it picks up at the first job in Order that is not done.
- **"Wrap it up"**, when the user wants what is built so far and no more. Set `Limit` to the number of jobs already built and `State: on`. The user types `/autopilot`, which sees the limit is reached and goes straight to the end of the run: the push, then `Autopilot run ended`.
- **"Stop it now."** Cowork cannot stop Claude Code. The user presses stop in Claude Code. Set `State: off`. The job in flight is left half-built and uncommitted, so the next step is Undo, not another run: say what would be lost and let them choose.
- **A new idea mid-run** is a Replan as usual: a task on the roadmap with a new ID, then a job file and a line in Order. It goes at the end unless the user says "do this next". If it changes something a queued job has not built yet, rewrite that job file only if the run has not reached it. Otherwise it becomes a follow-up job.
- **"Where am I?"** Read `docs/ROADMAP.md` and the newest `docs/PROGRESS.md` entries and answer from those, not from the Order list alone.

## What Claude Code does

The command is `.claude/skills/autopilot/SKILL.md`, and its template is in `claude-code-setup.md` with the other project commands. Only the user can start it. For each job in Order it:

1. reads `docs/AUTOPILOT.md` again, and stops if the run is paused or off, the limit is reached or the stop time has passed
2. writes its plan to `docs/plans/<ID>.md`, with a `Risky steps:` list and a `Conflicts:` line at the top in plain English
3. **holds the job if anything is risky, or if the job contradicts the docs in a way a user would notice**: marks it `[@]` with the reason, adds a `HELD by autopilot` entry to `docs/PROGRESS.md`, saves that paperwork as its own commit, and moves to the next job that does not need it. Nothing has been built, so there is nothing to undo
4. has `@agent-code-reviewer` check the plan against the job and the docs, fixes what it finds, and holds the job if a critical finding survives a second check
5. copies the job into `docs/next-prompt.md`, so `/checkpoint` finds the Done-when list where it always has. A held job never reaches that file, so a later `/next` cannot pick it up by accident
6. builds, runs the reviewer on the changed files, then `/checkpoint`, exactly as in the normal loop
7. **ends the whole run if `/checkpoint` still fails after two fix attempts.** Half-built code is in the folder at that point, and building the next job on top of it is how one fault becomes four. This is deliberately stricter than a hold

When the run ends it saves its paperwork, handles the push once by the Deploying rules, and prints `Autopilot run ended` with what was built, held, failed and not started. A paused run prints `Autopilot paused` instead and does not push.

## After the run: Sync

Claude Code has printed `Autopilot run ended`, and the user says "done" or "check it", or just comes back. Do not ask them to paste anything: the record is in the repo. A paused run is not ended, so it gets "where am I?", not this.

1. Read `docs/AUTOPILOT.md`, then the PROGRESS entries the run added. Each built job has its own entry with a commit SHA, a build result and a Checked line, the same as any `/checkpoint`. Each held job has a `HELD by autopilot` entry. A queued job with neither did not run.
2. Read `docs/plans/<ID>.md` for each built job. This is the plan that used to be read before the build. Check it did what the job asked and that `Nothing risky` was true. A risky step that got built anyway is the first finding, and a `[skill]` note. For a database job, compare the migration that was built with the job's Database block, line by line, before anything else. Anything the block did not name is the first finding, and that run is not merged until the user has decided what to do about it.
3. **If the run is not pushed yet**, say so and stop there: "Three jobs are built and saved on your computer. Approve the push in Claude Code and I'll check them live." The deployed checks need a deploy.
4. Once it is pushed, run Sync (SKILL.md) for every job in the run, in the order they were built: the deploy or the preview, `/version`, the flow in a browser, and the design score for any screen touched. Report one compact table with a row per job: built, checked, verdict.
5. For each held job, read its plan first. Nothing checked that plan, so judge the hold yourself: a real risk or a real mismatch goes to the user in plain words with one question, go ahead or not. A mismatch that is a slip in the job file is yours to fix, by correcting the job and saying so. Either way the task goes back to `[ ]` and runs through `/next` with the plan in front of them, not through another run.
6. Set `State: off`, and bring the roadmap's Now and Next lines up to date. A finished run is over. The next one gets a new `Run` name and a new yes from the user.
7. Learn, then the handover. A job that failed Sync gets a fix prompt through `/next`.

**A run that ended on a failed job.** The jobs before it are committed and the failed one is half-built in the folder. Unblock it as usual. In branch mode the debugging prompt has no start line: the fix stays on the run's branch, and the push at its `/checkpoint` updates the run's pull request.

**A job that has to come out.** In branch mode nothing is live yet, so use Undo to revert that job's commit on the run's branch before the user merges, and check which later jobs listed it under Needs: they come out too, or get a fix job. Before the live line it is an ordinary Undo.

## Branch mode

A run is one branch and one pull request, not one per job. `/autopilot` starts from an up-to-date `main` on a branch named `autopilot-<Run>`, commits each job to it, and when the run ends it pushes the branch and opens a pull request titled `Autopilot <Run>: <the IDs built>`. That keeps the one-open-pull-request rule in `branch-mode.md`, gives the user one preview with every job in it, and leaves their merge as the single moment anything goes live.

- Sync checks the one preview, job by job.
- If any job in the run contains a migration, the merge line says so in plain words: what is added, changed or removed, and what is lost.
- The push shows Claude Code's push prompt as always. A branch push deploys nothing, so the user can approve it knowing that.

## Before the live line

Jobs commit to `main` as usual and nothing is pushed during the run. When the run ends, `/autopilot` reads the Deploying section the way `/checkpoint` does: where a push deploys, it stops and asks once for the whole run.

## Running overnight

Nothing extra is needed. The user says "run tonight", the jobs are queued with a `Stop at` time, and they type `/autopilot` before they go. Tell them these first, in plain words:

- **Nothing is pushed or put live overnight.** The push prompt and the merge wait for them in the morning.
- **The deployed checks happen in the morning too.** Overnight each job gets what `/checkpoint` does on this project (the build, and the click-through where Claude Code has a browser tool) plus the reviewer. The design score and the live check wait for the push, so a screen that works but looks generic is caught at breakfast, not at midnight.
- **It uses their Claude allowance while they sleep.** A long run can leave less for the morning, and if the allowance runs out the run stops where it is.
- **A daytime run first is the advice, not a rule.** On a project's first run, say once that watching one in the day is the safer start, then go with their answer. If a run goes quiet between jobs without printing `Autopilot run ended` or `Autopilot paused`, that is a `[skill]` note. The thing to try next is `/goal` (`claude-code-setup.md`, Optional power-ups), typed once the run has started.

**A morning summary is optional.** If this session has a scheduling tool and the user wants one, offer a single one-off scheduled task for the time they get up: it reads `docs/ROADMAP.md` and the new PROGRESS entries and sends them the three plain lines. It reads and reports, nothing else. Never schedule anything that pushes, merges or edits the project.

## What stays with the user

Autopilot never does these, and no wording in a job file changes that:

- approve a push, merge a pull request, or run a deploy command
- build a plan that deletes data, sends or posts anything, costs money to run, or cannot be undone
- change the database in any way the job's Database block did not spell out
- do an `[@]` task
- decide whether something looks right. Sync scores it and the user judges it
