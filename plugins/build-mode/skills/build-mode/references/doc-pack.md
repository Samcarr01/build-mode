# The doc pack - templates

Six documents. Between them they hold everything the project knows, so that neither Claude Code nor Cowork has to remember anything between sessions. Fill the placeholders with real values; a template left half-generic is worse than no template, because it reads as if a decision was made when it was not.

Each file has one job. Keep them to it:

| File | Question it answers | Who writes it |
|---|---|---|
| `CLAUDE.md` | How do I work on this project? | Cowork, rarely changed |
| `docs/ARCHITECTURE.md` | How is it built and why? | Cowork, changed on replan |
| `docs/DESIGN.md` | What does it look like? | Cowork, changed on design pass |
| `docs/ROADMAP.md` | What is left and in what order? | Both |
| `docs/PROGRESS.md` | What happened? | Claude Code mostly, Cowork adds verification |
| `docs/LEARNINGS.md` | What do we now know that we did not? | Both |

---

## CLAUDE.md

Loaded into every Claude Code session, so every line costs tokens forever. Under 200 lines, no exceptions. Point at the other docs rather than importing them - an `@import` loads at launch and would drag the whole roadmap in every time.

```markdown
<!-- build-mode setup: 3.2.0 -->
# <Project name>

<One sentence: what it does and who for.>

## Stack
- <Framework and version>
- <Database / backend>
- <Hosting>
- <Anything else load-bearing>

## Commands
| What | Command |
|---|---|
| Run locally | `npm run dev` |
| Build | `npm run build` |
| Lint | `npm run lint` |
| Typecheck | `npx tsc --noEmit` |
| Deploy | <e.g. "push to main, Vercel deploys automatically", "push to main, Railway deploys web and worker", or `fly deploy` (a push alone deploys nothing)> |

## Deploying
<!-- /checkpoint reads this before it pushes anything. Be exact. -->
Pushing `main`: <does it deploy? does it run migrations? does it reach real users?>
Who decides: <"ask me first" or "push freely, deploys are manual">

<e.g. "Railway deploys the web and worker services on every push to main, and the
pre-deploy command runs migrations against the production database first. Never push
without asking." or "Vercel builds a preview per branch. Pushing main deploys, but
there is no database, so it is cheap to get wrong. Push freely." or "Pushing deploys
nothing. Deploys are `fly deploy`, run by the user. Push freely; never run the deploy
command yourself.">

<!-- Add a Test row only once tests actually exist. A command listed here that does
     not run is worse than no row: /checkpoint will try it and report a false failure. -->

## Read before you start a task
- `docs/ROADMAP.md` - what is being built and in what order
- `docs/PROGRESS.md` - what happened last session
- `docs/ARCHITECTURE.md` - the data model and the decisions already made
- `docs/DESIGN.md` - before building any screen
- `docs/LEARNINGS.md` - the mistakes already made once
- `docs/TOOLING.md` - which skills and MCP servers to use

## How we work
- One task per session. The task is in `docs/next-prompt.md`. Do that and stop.
- The one exception is `/autopilot`, which only the user starts. It works through the
  jobs listed in `docs/AUTOPILOT.md` one at a time, and its written plan and reviewer
  check replace plan mode for those jobs. Every other rule here still holds during a run.
- Use plan mode by default. Show the plan and wait before editing. Skip it only for
  a one-file change that is obviously safe.
- When the task is done, run `/checkpoint` before doing anything else. It builds,
  typechecks, drives the new flow in a browser, then commits. It pushes only if the
  Deploying section above says a push is safe. A task is not done until that passed.
- If you are stuck after two real attempts, run `/blocked` instead of guessing again.
  A clear description of the problem is worth more than a third attempt.

## Standing rules
- <Project-specific conventions Claude Code cannot infer from the code.>
- Never commit secrets. Environment variables go in `.env.local`, which is gitignored.
- <If outbound actions need approval: nothing sends, posts, pays or deletes anything
  outside the app except through `<the approved-action helper>`, which refuses any item
  a named person has not approved. Do not call a provider's send, post or payment
  endpoint from anywhere else.>
- Ask before adding a dependency that does something the stack already does.
- <Naming conventions, folder layout, anything that differs from the framework default.>

## Superpowers
<!-- Include this section ONLY if the user has the superpowers plugin. Leave it out
     entirely otherwise: instructions about an absent plugin are noise. -->
The superpowers plugin is installed and loads every session. For this project:

- **Do not run `brainstorming`.** The design work is already done. Requirements are in
  `docs/ROADMAP.md`, decisions in `docs/ARCHITECTURE.md`, visual rules in `docs/DESIGN.md`.
  Read those instead of asking. If a task looks wrong against them, say so before you
  build - that is the review, not a reason to start a fresh design conversation.
- **Do not run `writing-plans`.** The plan is `docs/ROADMAP.md` and the current task is
  `docs/next-prompt.md`. Do not write plans into `docs/superpowers/`.
- **Do use `verification-before-completion`** on every task. Evidence before claims.
- **Do use `systematic-debugging`** for any bug. Root cause before fixes.
- **Run the project's `code-reviewer` agent** before `/checkpoint` on any task that changes
  more than one file. Do not also run `requesting-code-review`; one reviewer, not two.
- Skip `using-git-worktrees` and `subagent-driven-development`. One task, one branch here.

## The person you are working with
The user is probably not a developer. They may ship fast and understand systems, but they will not
catch a bad call by reading a diff. So:
- Every message to the user opens with three plain lines: What changed (as a user would
  notice it), Anything risky? (No, or Yes and why), What you need to do (one action,
  or Nothing). Detail goes below, after a --- line.
- Technical words are fine if explained: a few plain words in brackets the first time,
  e.g. "migration (a change to how the database is laid out)".
- Flag anything irreversible - schema changes, deletions, deploys - before doing it.
- If a decision has a real trade-off, say so and recommend one. Do not present a menu.
```

Three sections do the heavy lifting there. **Deploying** is what stops `/checkpoint`
turning every finished task into a live deploy. **Superpowers** stops a plugin that
reloads on every `/clear` from re-opening decisions that were already made, while keeping
the three of its skills that genuinely protect someone who cannot read a diff. **The
person you are working with** changes how Claude Code reports back for the whole project.


---

## docs/ARCHITECTURE.md

```markdown
# Architecture

## Stack and why
| Layer | Choice | Why |
|---|---|---|
| Frontend | <e.g. Next.js 15, App Router> | <one line> |
| Styling | <e.g. Tailwind + shadcn/ui> | <one line> |
| Database | <e.g. Supabase Postgres, or Railway Postgres + Drizzle> | <one line> |
| Auth | <e.g. Supabase Auth, email + Google, or Better Auth> | <one line> |
| Files | <e.g. Supabase Storage, or a Railway bucket via signed URLs> | <one line, or "none"> |
| Hosting | <e.g. Vercel, or Railway project `<name>` with services web/worker, or Netlify> | <one line: why this host, and "user's choice" if they named it> |
| Payments | <e.g. Stripe, or "none yet"> | <one line> |

Running cost: about £<n> a month at launch. <What starts costing money and when.>

## Data model
<Every table: columns, types, relationships. Plain text or SQL, but complete -
this is the thing most expensive to change later, so it is worth being explicit.>

### <table_name>
| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| ... | | |

Access rules: <who can read and write what. Supabase: the RLS policy in words.
Postgres without RLS (Railway Postgres, most other hosts): name the one helper or
middleware that scopes every query by the signed-in user or organisation, and the
rule that nothing queries around it.>

## Routes and screens
| Path | What it is | Auth |
|---|---|---|
| `/` | Landing | public |
| ... | | |

## Jobs and outbound actions
Everything the app does that nobody clicked, and every way it reaches outside itself.
Write "none" if there is nothing, so a later session knows it was checked.

| What | Trigger | When (local time) | Reaches | Gated by |
|---|---|---|---|---|
| <Draft overdue reminders> | <schedule> | <09:00 weekdays, Europe/London> | <nothing, drafts only> | <n/a> |
| <Send approved reminders> | <a person approves> | <on approval> | <the email provider> | <the approved-action helper> |
| <Inbound payment webhook> | <provider call> | <any time> | <updates invoice status> | <signature check, event id dedupe> |

Approval: <does a person approve outbound actions, yes or no, and the date it was decided>.
Run log: <the table every job writes one row to per run>.
Off switch: `JOBS_ENABLED`. Unset means every job logs a skipped run and does nothing.

## Environment variables
| Name | What it is | Where it comes from |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | Supabase dashboard, Settings > API |
| `DATABASE_URL` | Postgres connection string (Railway Postgres) | Railway reference variable `${{Postgres.DATABASE_URL}}`, private network |
| ... | | |

Set every value in the host's dashboard or CLI, never in a committed file. Say
where in the third column, because "where do I put this key" is the question that
stalls a project for a day.

## Decisions
Newest first. Record anything you would otherwise be asked to re-justify.

**<date> - <the decision>**
Why: <reason>. Alternative considered: <what and why not>.
Reversible: <yes/no, and what it would cost to change>.

## Open questions
- <Thing not yet decided, when it needs deciding by, and what it blocks.>
```

---

## docs/DESIGN.md

Built in the design step. Full guidance and the template in `design-brief.md`. Two rules that matter. **Real values only**: "modern and clean" tells Claude Code nothing, `#0A0A0A` tells it exactly what to do. **Tokens are not enough**: the file also carries Layout (does the main area fill the viewport or sit in a column), Hierarchy (what leads on each screen, which numbers get a picture), a Copy budget, and a Screens section pointing at the mockups in `docs/design/`. A token-only file produces a token-compliant screen that is still flat and wordy.

---

## docs/ROADMAP.md

```markdown
# Roadmap

**Now:** M1-T3 - <task name>
**Next:** M1-T4 - <task name>
**Shipped:** <one line on what currently works>

**Worked if:** <what is true for the user if this succeeded, in their own units>
**Riskiest assumption:** <the one belief that sinks the project if it is wrong> -
checked by <`M0-Tn`, or a question for the user, and the answer once known>

Status key: [ ] not started, [~] in progress, [?] built but not verified,
[x] done and verified, [!] blocked, [@] waiting on the user, ~~cut~~

---

## Phase 0 - Skeleton
Goal: something deployed and reachable on the internet.

- [x] `M0-T1` Repo, Next.js app, pushed to GitHub
- [@] `M0-T2` **Needs you:** create the <host> account and project, and connect the
      GitHub repo
- [ ] `M0-T3` Deployed to <host>, `/version` on the live URL shows the pushed commit
- [@] `M0-T4` **Needs you:** point the custom domain at it (skip until there is one)
- [ ] `M0-T5` Database connected, one test read working

## Phase 1 - <the smallest useful version>
Goal: <what a user can do at the end of this phase>.

- [ ] `M1-T1` <task>
      Done when: <the single most important check>
- [ ] `M1-T2` <task>
- [ ] `M1-T6` Design polish: <the screens this phase added>
      Done when: each screen scores 4 or more on the five checks in the design review

## Phase 2 - <next>
...

## Later
Not scheduled. Here so they stop taking up space in conversation.
- <idea>

## Cut
- ~~`M1-T5` <task>~~ - <why it went>
```

Phase 0 changes shape with the host, so write it for the one in `docs/ARCHITECTURE.md`:

- **Vercel**: as above. `M0-T2` is "create the Vercel project from the GitHub repo".
- **Railway with Supabase**: `M0-T2` is "create the Railway project, add a service
  from the GitHub repo, generate a domain". Migrations stay with Supabase, as on Vercel.
- **Railway with Railway Postgres**: add `[@]` **Needs you:** add a Postgres service
  to the Railway project and set `DATABASE_URL` on the web service to
  `${{Postgres.DATABASE_URL}}`. Then the database build task adds Drizzle, the first
  migration, and `"deploy": { "preDeployCommand": [...] }` in `railway.json` so
  migrations run on every deploy, and records that in the Deploying section of
  `CLAUDE.md`. Then `[@]` **Needs you:** on the Postgres service's Backups tab, switch on
  scheduled backups and enable point-in-time recovery, before any real data exists.
- **A host that deploys by command** (Fly.io, a VPS): the Deploying section of
  `CLAUDE.md` carries the exact deploy command, `/checkpoint` pushes but never runs it,
  and the user deploys before each Sync.

Rules that keep this useful:

- **IDs are permanent.** `M1-T3` means the same task forever. Never renumber. PROGRESS entries and old prompts point at these.
- **`[?]` is the honest default** when there is no evidence yet. `/checkpoint` writes `[x]` only after it has built the project and walked the flow in a browser, and `[!]` when either fails. If you are looking at a `[x]` with no build result and no click recorded in PROGRESS.md, treat it as `[?]` and check.
- **`[@]` is for the steps only the user can do**: creating an account, pasting an API key into the host's dashboard, pointing a domain, approving something in a dashboard. Give these their own task IDs rather than burying them inside a build task, because a build task that secretly needs the user is the most common way a project stalls for a week. Say exactly what they have to do and where.
- **Every phase that adds a screen ends with a polish task.** It is the scheduled home for the design review in `design-review.md`. If the screens already scored 4 or 5 in Sync, tick it with a note; it costs nothing when the work was right first time.
- **Every phase that adds a way to send, post, pay or delete ends with an approval audit task** (`Mx-Tn Approval audit`), in a project where a person approves outbound actions. Recipe in `prompt-recipes.md`. The rule is written in CLAUDE.md, but a written rule is a request. The audit is what proves the code cannot act without a person.
- **Worked if and Riskiest assumption** are written at kickoff and only change through Replan. If the riskiest assumption is technical ("the booking system has a usable API"), it is a Phase 0 task before any feature. If it is about people ("staff will approve drafts every morning"), it is a question for the user before Phase 1 starts.
- **The three lines at the top** are what the user reads on their phone. Keep them current.
- Tasks are one session each. If the Definition of Done needs more than four ticks, split it.

---

## docs/PROGRESS.md

Append at the top. Never edit or delete history - a wrong entry that was later corrected is itself useful information.

```markdown
# Progress

<!-- Newest at the top. Claude Code writes after each task; Cowork adds verification notes. -->

## 2026-08-07 - M1-T3 - Sign-up form
**By:** Claude Code
**Commit:** `a4f9c21`
**Built:** Email and password sign-up at `/signup`, wired to Supabase Auth.
Validation on both sides, error states for taken email and weak password.
**Files:** `app/signup/page.tsx`, `components/auth-form.tsx`, `lib/supabase/client.ts`
**Checked:** Build passes, no type errors. Drove it in the browser: signed up with a
new email and landed on the redirect, then tried the same email again and got the
"already registered" error rather than a blank page.
**Pushed:** no - waiting, a push deploys on this project.
**Not done:** No email verification yet - that is M1-T5.
**Unsure about:** Redirect after sign-up goes to `/dashboard`, which does not exist yet.

> **Cowork check 2026-08-07:** Verified against the deployed preview. Form and
> validation are there. Redirect target confirmed missing, added as `M1-T4`. Marked `[x]`.
```

Three lines carry most of the weight. **Commit** is the project's undo button - without a SHA on every entry, "put it back to before M1-T3" is archaeology rather than a command. **Checked** is what separates a real tick from an optimistic one: it records what was actually clicked and seen. **Pushed** says whether this is live yet, so nobody has to guess whether the deployed site includes it.

When you decided something on the user's behalf because you could not ask - which this skill tells you to do constantly - record it here too, so it is visible and cheap to reverse:

```markdown
## Assumptions - 2026-08-07
Decided without asking, flag anything wrong and it gets changed:
- Days roll over at 04:00 rather than midnight, so a late meal counts to the right day.
- Two users maximum, no invite flow. Adding one later is a morning's work.
```

The **Unsure about** line is the highest-value line in the file. It is where the next session's problems get flagged before they cost anything.

---

## docs/LEARNINGS.md

```markdown
# Learnings

<!-- Only things that would change a decision later. Not a diary. -->

## Stack and setup
- Supabase client must be created per-request in server components. A module-level
  client leaks auth state between users. Cost 40 minutes on M1-T2.

## Gotchas
- `next build` fails silently if an env var is missing at build time rather than
  runtime. Check `.env.local` first when a build breaks for no visible reason.

## Decisions that did not work
- Tried putting auth state in React context. Fought the App Router the whole way.
  Using Supabase's server-side session helpers instead. Do not retry the context version.

## Commands that work
- Reset the local database: `npx supabase db reset`
```

The filter: **would this change a decision next time?** If not, leave it out.

---

## docs/AUTOPILOT.md, docs/queue/ and docs/plans/

Not part of the pack, and not written at Kickoff. They appear the first time the user asks for a queued run: Cowork writes `docs/AUTOPILOT.md` and the job files in `docs/queue/`, and Claude Code writes its plan for each job into `docs/plans/`. The template and the rules for all three are in `autopilot.md`.
