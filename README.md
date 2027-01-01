# Build Mode

<p align="center">
  <img src="assets/build-mode-hero.png" alt="Build Mode by Fabricaite: plan it, prompt it, prove it" width="100%">
</p>

**A planning and prompting layer for people who build software in Claude Code but cannot read a diff.**

Claude Code is very good at writing code. It is less good at deciding what should get
built, in what order, to what standard, and whether the thing it just said was finished
actually is. Build Mode is the other half of that pairing.

You describe what you want. It interviews you once, picks the stack and tells you why,
writes a design brief with real values in it, mocks up the core screens for you to
approve, generates a full doc pack into your repo, then hands you one ready-to-paste
prompt at a time. When Claude Code reports back, it checks the live deploy, opens the
app in a browser, verifies the work and scores the design rather than taking the report
on trust.

> **Where it runs:** Build Mode is a **Cowork** skill. It does the planning, designing and
> prompt writing in Cowork, and Claude Code does the building. The two are separate
> sessions and you move between them. Install it in Cowork.

---

## What is new in 3.3.0

The January 2027 drift check: tool names, a safer scaffold and two tighter checks.

- **Railway log tools renamed.** Railway's MCP replaced `get-logs`, `http-error-rate`
  and `get-service-metrics` with one query tool, `railql-query`. Sync and Unblock now
  name it.
- **The first task keeps Next.js agent feedback off.** Next.js 16.5 turns it on by
  default. The scaffold now passes `--no-agents-md --no-agent-feedback`, and keeps
  Next's security upgrade reminders on.
- **Two more checks in Sync.** A new repo must be on the right GitHub account, and a
  project without `/version` gets it added as a small task.
- **Google's AI setting.** Search Console now has a setting that can leave a site out
  of AI Overviews. The domain task checks it.
- **Tighter project files.** `/checkpoint` pre-approves only `npm audit
  --audit-level=critical`, not every `npm audit` command, and the reviewer checks RLS
  on single-user Supabase apps too. So the setup version moves to 3.3.0, and a project
  updates itself at the start of its next session.

## What is new in 3.2.1

Database changes on autopilot, checked before the build as well as after.

- **Cowork now decides a run's database changes up front.** In 3.2.0 a run could only
  add to the database, and Cowork saw the change after it was built. Now Cowork writes
  the exact change into the job and shows it to you in plain English when you approve
  the list: what is added, changed or removed, and what would be lost. Claude Code may
  make that change and nothing else.
- **Changing or removing is allowed on a run too,** under the same rule, once a backup
  is confirmed.
- **Anything else is still held.** A database change Claude Code comes up with mid-job,
  or one that differs from what you approved, is not built.
- **Cowork checks again before you merge,** comparing what was built with what you
  approved, and the merge line says in plain words what the run does to the database.
- **Project files change,** so the setup version moves to 3.2.1. A project updates
  itself at the start of its next session: the `/autopilot` command and the reviewer's
  plan check.

## What is new in 3.2.0

Autopilot, and a recipe for apps that call Claude.

- **Autopilot: queue several jobs and leave them to run.** Say "start autopilot" or
  "run tonight". Build Mode shows you the jobs it would queue, and after your yes you type
  `/autopilot` once in Claude Code. It does them one at a time, each with its own written
  plan, a check of that plan by the read-only reviewer, and the usual `/checkpoint`. You
  stop carrying messages between the two sides.
- **You still make the calls that matter.** Nothing is pushed until the run ends, and
  then only behind Claude Code's usual push prompt. Nothing is merged for you. A plan
  that deletes data, changes or removes something already in the database, sends, posts,
  costs money or cannot be undone is held for you and not built. A job that fails its
  checks ends the run, so nothing is built on top of broken work.
- **Off until you ask.** Nothing changes in a project until you ask for a run, and
  `/next` works exactly as before. A run is capped at five jobs, three on a project's
  first run.
- **On a live project a run is one branch and one pull request** for all its jobs, so
  there is one preview to look at and one merge.
- **"Pause", "carry on", "wrap it up" and "where am I?"** work from the Cowork chat
  during a run.
- **Autopilot is new.** Do a project's first run in the daytime, where you can watch it,
  before you leave one running overnight.
- **New recipe: AI feature (app calls Claude).** A short add-on to the AI feature recipe
  for apps whose own code calls Claude through the API. Claude Code runs `/claude-api`,
  works from the live prompting guide for the exact model, starts at medium effort and
  compares levels on real examples, and adds guide snippets only for problems the
  examples showed. Features that can send, post, pay or delete enforce your approval in
  code as well as in the prompt.
- **Project files change,** so the setup version moves to 3.2.0. A project updates
  itself at the start of its next session: a new `/autopilot` command, a plan-check
  section in the reviewer, two small additions to `/checkpoint` and one line in
  `CLAUDE.md`.

## What is new in 3.1.1

- **Live projects move to branches without being asked.** If a project is already live
  and still saves straight to the live site, Sync and Upgrade now put the Go live tasks
  on the roadmap as the next job and tell you in the three plain lines. Before, they
  only offered it, so an older live project could stay on `main` for good.
- **Posting counts as live.** A build that sends, posts or charges for real (emails,
  social posts, payments) now counts as live, as well as one with real users, a client
  using it or the real domain.
- **No project files change,** so the setup version stays at 3.1.0 and nothing needs an
  upgrade.

## What is new in 3.1.0

Checked against Claude Code v2.1.333 and the hosts' docs on 1 December 2026, plus fixes.

- **New projects start cleanly.** The handover now runs `setup-claude.sh` before Claude
  Code opens, so `/next` exists the first time you type it. The first task deletes the
  script once `.claude/` matches it.
- **Finding a file that never loaded.** If a command or agent is missing after setup,
  `/status` in Claude Code lists broken skill, agent and command files with the reason.
  New agent files no longer need a restart.
- **Mods and the push gate.** A Claude Code mod can approve calls that your `ask` and
  deny rules would stop, unless Claude Code's built-in guard is loaded. On a project
  where a push deploys, install no mods unless that guard shows as loaded. In auto mode,
  edits to `.claude/` now go to the safety classifier rather than always asking.
- **Restore practice, step by step.** Go live's backup practice on Railway Postgres is
  now eight steps you can follow, including when to stop.
- **Smaller fixes.** The code reviewer warns when a change reaches outside the app and no
  approval helper is named. The data model recipe checks for queries that skip the
  scoping helper. New repos name their owner explicitly. Polish tasks are only for
  milestones that add a screen.
- **Existing projects update themselves.** The code reviewer change is a project file, so
  the setup version moves to 3.1.0. A project set up with 3.0 updates its rules at the
  start of its next Cowork session. Open a spare or personal project first.

## What is new in 3.0.1

- **Out-of-date projects always speak up.** If a project's setup can't update by itself,
  the first line of the reply asks: *"This project's rules are out of date. Update them
  now? (yes / not now)"*. It asks every session until it's done, instead of quietly noting
  it in the progress log.
- **Your planning notes no longer block it.** Unsaved notes in `docs/` don't count as
  unsaved work, because an upgrade never rewrites them. Only unsaved code, `CLAUDE.md` or
  `.claude/` changes hold it back.
- **Project-specific rules are merged, not wiped.** If a setup file has lines written for
  that project, such as extra checks in the code reviewer, the upgrade keeps every one
  and adds the new lines around them.

## What is new in 3.0

<p align="center">
  <img src="assets/build-mode-banner.png" alt="Build Mode 3.0: the three plain lines" width="100%">
</p>

Easier to read, safer to ship, and projects that keep themselves up to date.

- **Three plain lines on every message.** Every update, from Cowork and from Claude Code's
  `/checkpoint`, opens with **What changed**, **Anything risky?** and **What you need to
  do**, with the detail underneath. Technical words are still used, but each one gets a
  few plain words in brackets, from a fixed glossary, so the same word always gets the
  same explanation.
- **Safety checks that run by themselves.** `/checkpoint` now scans every save for
  passwords and keys left in the code (gitleaks), checks add-on packages for critical
  known security holes (`npm audit`), and will not commit while the code reviewer has a
  critical finding open. Anything that could let one customer see another's data, expose
  a key, skip sign-in, or send, post, pay or delete without approval is always critical.
- **The customer A/B test.** On any app with more than one customer, the first task that
  stores data also writes a test where one customer tries to open another's records. It
  must be refused, it runs in every `/checkpoint`, and Go live cannot finish without it.
- **Backup practice before launch.** Go live gains a fifth task: restore a backup into a
  spare database and check the data is there, so you know the backups work before anyone
  relies on them.
- **Projects update themselves.** Each project's `CLAUDE.md` carries a setup stamp. At the
  start of a session Build Mode compares it with its own version and upgrades the
  project's setup files by itself: restore point first, never your roadmap, log or
  design, and it stops and asks if a file looks hand-edited, if permissions would loosen,
  or if something is broken. The new files install through a small script on your next
  `/next`, and the stamp only changes once they are in. Projects already live also get
  one task that runs the new checks over work done before 3.0.
- **Tidier inside.** Upgrade lives in the new `references/upgrade.md`. The scaffold step
  builds in a scratch folder, because `create-next-app` refuses a folder holding
  `.claude/` as well as `CLAUDE.md`, and switches off the framework's own `AGENTS.md`.
  Cowork cannot write into `.claude/` over the folder bridge, so setup files always travel
  as `setup-claude.sh`.

**Coming from 2.x:** install the new version (see Updating). Your projects pick it up by
themselves the next time you open them in Cowork. Install gitleaks once:
`brew install gitleaks` on a Mac.

## What is new in 2.9

Branches and previews once something is live.

- **Branch mode after launch.** Before launch, tasks still commit straight to `main`.
  Once the build has real users, every task gets its own branch and a pull request,
  you check a preview, and your merge is the one moment it goes live. A pushed branch
  cannot break production, and an unmerged pull request is the cheapest undo there is.
  All of it lives in the new `references/branch-mode.md`.
- **A live line, planned at kickoff.** The roadmap says where the build goes live: from
  day one, after the first useful milestone, or at the end. Cowork makes the call and
  shows the other two. The Go live tasks finish just before the line, so the switch is
  done before real users arrive, and until then Claude Code flags anything that would
  make something real early rather than deciding for you.
- **Go live mode.** Four one-off tasks: find out which database a preview would touch
  and whether it would run migrations there, block emails, posts and payments outside
  production, switch previews on for your host, and prove it on the first pull request.
- **Per host.** Vercel previews are already on. Railway needs PR environments switched
  on, and it copies production's variables into them, so a pasted database URL would
  point the preview at live data. Hosts without previews still get the merge as the
  single go-live moment.
- **Sync, Next task and Undo know about it.** Prompts start on a fresh branch and end
  with a pull request. Sync checks the preview, not production, and ends with "Merge it"
  or a fix. Undo is closing the pull request, or GitHub's Revert button once merged.
  Only you merge, with a merge commit, so the SHAs in PROGRESS stay valid.

## What is new in 2.8

Sites that get found, by Google and by AI answers.

- **SEO, GEO and AIO treated as one job.** Google's own guidance says AI Overviews and
  AI Mode come from the normal Search index, so good SEO is most of it. The one extra
  rule for ChatGPT, Claude and Perplexity: their crawlers do not run JavaScript, so the
  words must be in the first HTML the server sends. All of it lives in the new
  `references/findability.md`.
- **Decided at kickoff.** Each project is marked public, private or mixed. Public builds
  get crawl basics in Phase 0 (robots, sitemap, canonicals, noindex on preview
  addresses, a redirect map when replacing an old site), a page plan built from real
  customer questions before pages are designed, and a findability task in every
  milestone that adds public pages.
- **What every public page carries.** Title and description, one h1 in the customer's
  words, structured data that matches what is on the page, answer-first copy, internal
  links. A thin page fails even if it looks good.
- **Blogs fed by another tool.** If a writing pipeline or agent publishes posts into the
  site, the contract lives in one place, the site validates exactly that contract at
  build, and every post is server-rendered with its sources and Article markup.
- **Checked, not assumed.** Sync reads the raw HTML the way an AI crawler does, checks
  the title, the single h1 and every JSON-LD block, and runs the Rich Results Test.
  Polish tasks add an SEO score to the Lighthouse gate. Uses the SearchFit SEO plugin
  where installed; none of it requires it.
- **What not to bother with.** llms.txt, separate pages for bots and "chunking" are
  named and skipped, with the reason.

## What is new in 2.7

Motion you can check, and a mode for sites that need to impress.

- **Motion is decided at kickoff.** Each project picks a motion personality (calm
  Corporate for apps, Premium for marketing pages), one curve, three durations and at
  most three signature moments, chosen when you approve the mockups. All of it lives in
  the new `references/motion.md`.
- **Which tool does which job.** Plain CSS through Tailwind first, Motion only for exits,
  layout changes and springs, GSAP only on Showcase pages, Reanimated on Expo. Pages
  never become client components just to animate.
- **Craft rules and a ban list.** Nothing on an app screen over 300ms, transform and
  opacity only, nothing hidden while it waits to animate in, a pause control on long
  loops. Fade-up on every section, glowing beams and bouncing cards are banned as the
  current AI look.
- **Motion gets checked, not assumed.** A screenshot cannot see motion, so check 5 now
  compares settled states, reads the real transition timings in the browser, flags any
  reveal that never fired, and checks the code. Polish tasks add a Lighthouse gate and a
  short GIF for you to judge.
- **Showcase mode.** For sites whose job is to impress: one signature moment drawn from
  the client's own world, up to four supporting effects from a menu (split-text
  headlines, pinned scroll scenes, 3D, video heroes, image reveals), a three-frame
  storyboard you approve first, and guardrails for phones, reduced motion and page
  weight. It uses GreenSock's official `gsap-skills` plugin where installed.

## What is new in 2.6

Tools that act on their own, and plans you can judge at a glance.

- **A recipe for automations.** Scheduled jobs, webhooks, anything that runs without a
  click or reaches outside the app. Every job is safe to run twice, logs every run, has
  an off switch and gets the time zone right, including the UTC trap in Railway cron and
  Vercel's older Cron Jobs.
- **Approval, enforced in code.** When the app can send, post, pay or delete, Build Mode
  asks once whether a person approves each item first, and recommends yes. If so, one
  helper is the only way out, the code reviewer checks it on every task, and the phase
  ends with an approval audit that tries to get round it.
- **Plans name the risky bits.** Every plan now opens with anything that deletes data,
  changes the database, sends something, costs money or cannot be undone, or "Nothing
  risky".
- **AI features keep their prompt in a file**, with a version and a samples test, so a
  model upgrade or a stray edit shows up before anyone's numbers change.
- **Worked if, and the riskiest assumption**, written at the top of every roadmap.
- **Smaller fixes.** Mockups use the Design artifact type where a session has no `design`
  skill, marketing pages get named image slots, and the Claude Code reference covers
  `/goal`, mods and `/design`, with why none is in the default loop yet. Projects set up
  before 2.6 get the new `/next` wording and reviewer check with an upgrade.

## What is new in 2.5

A maintenance release. Claude Code and the hosts moved, and the loop's safety rails moved
with them.

- **Pushes ask, even in auto mode.** Claude Code now starts every session in auto mode,
  where leaving `git push` off the allow list no longer means a prompt. The generated
  `settings.json` carries an `ask` rule for `git push`, so a push that deploys still waits
  for you. Projects set up before 2.5 can get it with an upgrade.
- **Point-in-time recovery on Railway Postgres.** The Phase 0 backups task now switches on
  PITR as well as scheduled snapshots, so a bad migration can be rolled back to the minute.
- **Upgrade never duplicates your docs.** Before writing anything it looks for an existing
  roadmap, progress log or learnings file anywhere in the repo and uses that.
- **Smaller fixes.** Supabase's log tool is now `query_logs`; `/checkpoint` wording no longer
  says it always pushes; the architecture template has a Files row.

## What is new in 2.4

Build Mode now keeps a record of where it got things wrong, so it can be fixed in one
batch rather than rediscovered on every project.

- **`[skill]` notes.** When Sync, Unblock or Undo finds that the problem is in Build Mode
  itself (a template, a recipe, a missing rule, a tool name that changed), it logs a
  one-line note under `## Skill issues` in that project's `docs/LEARNINGS.md` and tells
  you it has.
- **Skill review mode.** Say "any skill issues?" in a session connected to a project and
  it gathers the notes, groups them by file and proposes one update. Anything seen in two
  projects goes first.
- **Reporting upstream.** If a note would affect anyone using the skill, it offers to
  draft a GitHub issue for you using the new "Skill problem" template. You file it.

## What is new in 2.3

Up to 2.2, Build Mode quietly assumed Vercel. Railway only appeared as the place a
background worker went, and Sync and Unblock read the Vercel MCP whatever the project
ran on. 2.3 makes hosting your call.

- **The interview asks where it should run.** Vercel, Railway, anything else you name,
  or "you decide". If you name a host, that is the host. Build Mode only pushes back
  when the host cannot run the thing, and then with the smallest change that fixes it.
- **Railway is a full path.** One project per app, one service per deployable, what a
  push does (it deploys, and the pre-deploy command runs migrations against
  production), reference variables, the cost (no free tier that runs a live app), and
  the Railway connector and Claude Code plugin. It also covers where the data lives:
  Supabase alongside Railway by default, or Railway Postgres in the same project with
  Drizzle, Better Auth, a private bucket, API-layer scoping and scheduled backups when
  you want one bill.
- **Any other host works too.** Netlify, Cloudflare, Render, Fly.io, your own server.
  Build Mode answers five questions from the host's docs at kickoff (what triggers a
  deploy, does it touch real data, where the build logs and runtime errors are, which
  variable carries the commit) and writes them into a new **Hosting** section of
  `docs/TOOLING.md`, which Sync and Unblock read instead of assuming. What a push does
  goes into `CLAUDE.md`, where `/checkpoint` reads it.
- **The live site says which commit it is running.** The first deploy task adds a
  `/version` route. Sync compares it with the SHA in `PROGRESS.md`, which works on every
  host, with or without an MCP, and catches "deployed fine, but the old commit".
- **A first-deploy prompt recipe**, written per host, including hosts that deploy by
  command (`fly deploy`), where `/checkpoint` pushes but never runs the deploy itself.
- **Moving host is a Replan.** It becomes its own short milestone: new project, deploy
  with variables copied, domain, then switch the old one off. Never in the same task as
  moving the database.
- **Vercel MCP names updated.** Build logs are now `list_deployment_events`;
  `get_deployment_build_logs` no longer exists.
- **Upgrade mode adds the Hosting section** to an older project, written from what is
  actually there rather than from the template.
- **Smaller fixes.** The data-model recipe has a variant for Postgres without Supabase,
  and the debugging recipe's nested code block no longer breaks the markdown.

## What is new in 2.2

2.1 made the design loop honest. 2.2 gives the build loop a second pair of eyes, in the
two places where a fresh context actually helps and nowhere else.

- **Every project now ships two Claude Code subagents.** `code-reviewer` is read-only
  (it has no edit, shell or MCP tools, so it cannot touch the code it judges) and runs
  before `/checkpoint` on every non-trivial task, with the stack's data-isolation check
  built in: RLS on Supabase, tenant scoping in the API layer, or none for a single-user
  app. `test-debug-runner` opens every debugging prompt: it reproduces the failure with
  the narrowest command and reports the cause and a fix plan without applying it, so the
  test noise never lands in the main conversation.
- **They are named at two fixed points in the prompts**, by `@agent-` mention so they
  are guaranteed to run: the reviewer in Before-you-finish, the runner in the debugging
  recipe's Use-these line. The scaffold task and trivial one-file changes skip the
  reviewer.
- **Nothing else is delegated, on purpose.** Building stays in the main session, because
  the steps of one task depend on each other and touch the same files. `/next` and
  `/checkpoint` stay where you can see them. Research already uses Claude Code's built-in
  Explore agent. Splitting a task across subagents is now a named anti-pattern.
- **One reviewer, not two.** If you have the superpowers plugin, `CLAUDE.md` now points it
  at the project reviewer instead of `requesting-code-review`.
- **Upgrade mode adds the two agents** to a project already under way and reminds you
  that Claude Code needs one restart to see a new `.claude/agents/` folder.
- **Measured, not assumed.** Both agents were tested on a planted bug (a lookup that took
  a tenant id and never used it). The reviewer named the line and called it critical, the
  runner reproduced it in one command, neither edited a file, and together they cost about
  a tenth of that session.

## What is new in 2.1

2.0 made the build loop honest. 2.1 makes the design loop honest, because a project that
passed every 2.0 check still came out flat, grey and wordy: every hex value correct, and
nothing to look at.

- **Design gets its own interview round, with pictures.** After the stack call it asks for
  a reference URL you like, a density choice, and a mood picked from three direction
  artboards it draws with the `design` skill. Three adjectives in a text box produced
  "dark and technical" and the most literal grey reading of it; three pictures do not.
- **`DESIGN.md` is no longer just tokens.** It now carries Layout (does the main area fill
  the viewport or sit in a centred column), Hierarchy (what leads on each screen, which
  numbers get a sparkline or a ring), a Copy budget (labels 3 words, helper text one line
  and only where needed, under 60 words per screen outside the data) and a Screens section.
- **Mockups before code.** Each core screen is drafted on the design canvas, you say yes,
  and the PNG goes into `docs/design/`. Every UI prompt from then on says "match this
  picture". Claude Code reads images; a mockup settles layout in a way no token table can.
- **The Never list now bans both defaults.** The 2024 look (gradients, glass, three
  feature cards) and the flat dev-tool clone (grey-on-grey at 13px, monospace everywhere,
  identical card grids, text-only stat tiles, content in a narrow column, nothing moving).
  Banning only the first lands you in the second.
- **Sync scores the design.** Any task that touched a screen gets five checks: squint
  test, five-second test, space used, word count, picture and motion. Three or under
  fails the task and queues a design pass, without you having to say "it looks generic".
- **A polish task ends every milestone** that adds a screen, so the review has a
  scheduled home.
- **Upgrade mode adds the new sections** to `DESIGN.md` in a project already under way,
  which is the route for lifting an older build.

## What was new in 2.0

Version 1 was a good planner with a weak evidence loop. It could tell Claude Code what to
build, but nothing in the system ever proved the result worked. Version 2 closes that.

- **`/checkpoint` now has to prove it.** Before a task can be ticked off it builds the
  project, typechecks it, walks the new flow in a real browser, then commits and pushes.
  If any of that fails the task is marked blocked, not done.
- **Sync looks at the running app**, not just the repo. It reads the deploy status, opens
  the live URL, screenshots it and audits what it sees against the design values it wrote.
- **Nothing was pushing.** In v1 only the first task pushed to git, so the deployed site
  quietly fell behind the code. `/checkpoint` now pushes every time.
- **Undo mode.** "Put it back", "it was working yesterday". Finds the last good commit,
  tells you in plain English what you lose, and refuses to strand your database.
- **Upgrade mode.** Refreshes the setup files in a project you already started, so
  improvements to this skill reach projects already under way.
- **Superpowers handling.** If you run [obra/superpowers](https://github.com/obra/superpowers),
  it will re-open design decisions Build Mode already settled. Build Mode now detects this
  and resolves it in `CLAUDE.md`. See [Plugins](#plugins-you-might-already-have).
- **First-prompt bug fixed.** v1 wrote `CLAUDE.md` into your folder and then told Claude
  Code to run `create-next-app` there, which refuses a non-empty directory. Session one,
  first prompt, stalled.

---

## Install

### In Cowork

Paste this into a Cowork session:

```
Install this skill: https://github.com/Samcarr01/build-mode
```

That is it. Then connect the session to your project folder and start talking.

### In Claude Code (optional)

The repo is also a plugin marketplace, if you want the skill available on the Claude Code
side too:

```
/plugin marketplace add Samcarr01/build-mode
/plugin install build-mode@samcarr
```

If the install summary says `Run /reload-plugins to activate.`, run that. Update later
with `/plugin marketplace update samcarr`.

This is genuinely optional. The skill is written for Cowork and uses Cowork's tools, so
Cowork is where it earns its keep.

---

## What you need

Build Mode works with nothing else installed. But one thing changes what it can promise,
and the rest make its output better.

### The one that matters

| What | Where | Why |
|---|---|---|
| **A browser-driving tool** - the [Playwright MCP](https://github.com/microsoft/playwright-mcp) or the `webapp-testing` skill | **Claude Code** | This is what lets `/checkpoint` click through your app and prove a task works |

Without it, `/checkpoint` still builds and typechecks, but it cannot confirm the feature
actually does anything. Every check then lands back on you to click, once, manually. Build
Mode will say so rather than quietly generating a weaker setup.

Cowork cannot fill this gap. It has no route to localhost on your machine, so the only
side that can run your app is the side that lives on it.

### Accounts

You need somewhere to put the code and somewhere to run it. The defaults are GitHub,
Vercel and Supabase, all of which have free tiers that cover a project until it has real
users. Build Mode asks which you already have during the interview and plans around what
is missing.

Hosting is your choice. Vercel and Railway have full paths; anything else (Netlify,
Cloudflare, Render, Fly.io, your own server) works once Build Mode has looked up how it
deploys and where its logs are. Railway has no free tier that will run a live app, so
expect a small monthly bill from the start there.

### Skills that make it better

None are required. Build Mode degrades gracefully where they are absent and writes the
values into your docs instead. Install them in **Cowork**, alongside Build Mode.

**Design and UI**

| Skill | What it adds |
|---|---|
| `ui-ux-pro-max` | Colour palettes, type pairings, spacing scales, product-type patterns, chart types |
| `frontend-design` | Aesthetic direction, so the result does not read as templated |
| `ux-designer` | Flows, forms, onboarding, accessibility, microcopy |
| `apple-hig` | Native Apple apps, exact measurements and platform conventions |
| `web-design-guidelines` | Auditing UI code that already exists |
| `dataviz` | Any number that deserves a picture: sparklines, rings, KPI tiles, charts |
| `design` | Direction artboards and screen mockups you approve before anything is coded. Ships with Cowork |

**Backend and framework**

| Skill | What it adds |
|---|---|
| `supabase` | Auth, database, edge functions, RLS |
| `supabase-postgres-best-practices` | Schema design, migrations, indexes, slow queries |
| `vercel-react-best-practices` | React and Next.js performance |
| `vercel-composition-patterns` | Component API design |
| `vercel-react-view-transitions` | Page and shared-element animation |

### MCP connectors worth wiring up

| Connector | Where | What it unlocks |
|---|---|---|
| **Playwright** | Claude Code | The verification loop above. The highest-value thing on this page |
| **Your host's**: Vercel, Railway, or whatever it publishes | Both | Deploy status, build logs, runtime errors. Sync and Unblock use these first. On Railway, the Claude connector in Cowork and `/plugin install railway@claude-plugins-official` in Claude Code |
| **Supabase** | Both | Real schema, migrations, RLS advisors and logs, instead of guessing |
| **GitHub** | Both | Commits, PRs, issues |
| **context7** | Claude Code | Current docs for third-party libraries, instead of working from memory |
| **Figma** | Cowork | Turns a design into buildable spec, and pushes built screens back |

### Plugins you might already have

**[obra/superpowers](https://github.com/obra/superpowers)** is worth calling out, because
it and Build Mode overlap, and it wins by default if you do nothing.

Superpowers loads itself on every session through a startup hook, including after every
`/clear`. Its entry skill routes "let's build X" into a brainstorming skill that hard-gates
on you approving a design. So you type `/next`, and instead of building the task Build Mode
already scoped, Claude Code opens a design conversation about decisions made days ago.

That is not a bug in either one. Superpowers assumes the person driving Claude Code is a
developer who has not planned yet. Build Mode assumes the planning already happened,
somewhere else, with the person who could not do it alone.

Build Mode resolves it in the `CLAUDE.md` it writes: skip `brainstorming` and
`writing-plans`, keep `verification-before-completion` and `systematic-debugging`, and
use the project's own `code-reviewer` agent in place of `requesting-code-review` so there
is one reviewer rather than two. Those skills are genuinely excellent for someone who
cannot review code, so this is a merge rather than a fight.

If you do not have superpowers, Build Mode leaves the block out entirely.

**[greensock/gsap-skills](https://github.com/greensock/gsap-skills)** is GreenSock's
official GSAP plugin, and the right tool for Showcase builds. Install it once in Claude
Code with `/plugin marketplace add greensock/gsap-skills`, then
`/plugin install gsap-skills@gsap-skills`. Its React skill recommends GSAP for any React
animation unless a library has been chosen, so on ordinary builds Build Mode's prompts
say "CSS and Motion only, not GSAP" and it stands down.

---

## Using it

Once installed, connect a Cowork session to your project folder and say something like:

> I want to build a habit tracker

or, mid-build:

> give me the next prompt

It triggers on its own. You do not need to type `/build-mode`.

**One session per project.** Everything the project knows lives in that repo, so a
session pointed at a different folder cannot see any of it.

### Updating

In Cowork, install from the repo URL again to pick up a new version. In Claude Code,
`/plugin marketplace update samcarr`. From 3.0, each project already under way catches
up by itself the next time you open it in Cowork: it checks its setup stamp, upgrades its
setup files and tells you in three plain lines. You can still say "upgrade my project
files" at any time. Your roadmap, progress log and design are never touched by an
upgrade.

### Found a problem?

Open an issue with the **Skill problem** template:
[github.com/Samcarr01/build-mode/issues/new/choose](https://github.com/Samcarr01/build-mode/issues/new/choose).
The most useful reports say which file was wrong, what it made Claude Code do, and the
version from `plugin.json`. If you are using 2.4 or later, the skill will draft it for
you from a `[skill]` note. Please leave out your project's code, names and keys.

---

## How it works

```
Your idea
   -> Cowork      : interview, stack call, design brief, roadmap, doc pack
   -> Cowork      : writes docs/next-prompt.md into the repo
   -> You         : in Claude Code, type  /next
   -> Claude Code : plans, builds, then /checkpoint - builds it, clicks through it
                    in a browser, commits. Ticks it off only if that passed, and
                    pushes only where a push does not deploy or you say yes
   -> You         : back in Cowork, "done" / "it broke" / "next"
   -> Cowork      : checks the deploy, opens the app, verifies against DESIGN.md and
                    the mockup, scores the design, learns, writes the next prompt
```

Two places check, and they check different things. Claude Code proves the code runs,
because it is the only side that can execute anything. Cowork judges whether what runs is
what was asked for, because it wrote the spec. You are the last resort, not the first, and
you get one judgement question rather than a test plan.

Nothing in that loop depends on you remembering anything. The repo carries the state.

### Thirteen modes

It reads what you said and picks one:

| You say | Mode |
|---|---|
| "I want to build X", "new project", "set up the repo" | **Kickoff** |
| "next", "what do I tell it now", "give me the prompt" | **Next task** |
| "done", "it built it", "check this", "where am I" | **Sync** |
| "it's stuck", "this error", "it built the wrong thing" | **Unblock** |
| "put it back", "undo that", "it was working yesterday" | **Undo** |
| "it's live", "we've launched", "switch to branches" | **Go live** |
| "I want to add", "actually let's change", "drop that", "move it to Railway" | **Replan** |
| "make this look better", "the UI is generic", "it's boring" | **Design pass** |
| "make it flashy", "wow", "award-winning" | **Showcase** |
| "SEO", "get it on Google", "show up in ChatGPT" | **Findability** |
| "upgrade my project files", "refresh the setup" | **Upgrade** |
| "start autopilot", "run tonight", "queue these up" | **Autopilot** |
| "any skill issues?", "skill review" | **Skill review** |

---

## What it writes into your repo

| File | What it holds |
|---|---|
| `CLAUDE.md` | How this project works. Claude Code loads it every session |
| `docs/ROADMAP.md` | Milestones and tasks with permanent IDs |
| `docs/PROGRESS.md` | What actually got built, with commit SHAs, newest first |
| `docs/LEARNINGS.md` | Anything that cost more than ten minutes to figure out |
| `docs/ARCHITECTURE.md` | Stack call, schema, decisions and why |
| `docs/DESIGN.md` | Fonts, hex codes, spacing, layout, hierarchy, copy budget, one spec per core screen |
| `docs/design/*.png` | The approved mockup for each core screen, named in every UI prompt |
| `docs/TOOLING.md` | What is actually available, so plans do not assume tools you lack |
| `docs/next-prompt.md` | The current prompt, overwritten each time |

It also sets up `.claude/skills/` in the repo so you get `/next`, `/checkpoint`,
`/blocked` and `/autopilot` inside Claude Code, `.claude/agents/` with the read-only `code-reviewer` and
the `test-debug-runner`, plus a `paths:`-scoped design rule that only loads when
Claude Code touches a UI file.

When you ask for an autopilot run it also writes `docs/AUTOPILOT.md` (the on, paused or
off switch and the running order), one file per queued job in `docs/queue/`, and Claude
Code's plan for each job in `docs/plans/`.

---

## What is actually in here

Fourteen files. The bulk of it is not prose, it is specifics:

- **`SKILL.md`** - the thirteen modes, the memory rules, the folder discipline
- **`references/stack-picker.md`** - default stack and when to deviate, with costs, and
  hosting: Vercel, Railway (including Railway Postgres), and the five questions that
  make any other host work
- **`references/design-brief.md`** - the two ways AI-built apps all look the same, and the
  full `DESIGN.md` template with layout, hierarchy, copy budget and screens
- **`references/design-review.md`** - the five-check design score Sync runs, and the
  diagnosis table a design pass starts from
- **`references/motion.md`** - motion personality, which tool does which job, craft rules,
  the ban list, how Sync checks motion, and Showcase mode
- **`references/findability.md`** - SEO, GEO and AIO as one job: content in the first
  HTML, crawl basics, what every public page carries, blogs fed by another tool, and the
  check Sync runs
- **`references/branch-mode.md`** - going live: the live line, what a preview touches, blocking outside
  actions outside production, previews per host, the branch and pull-request lines every
  task gets, and who merges
- **`references/upgrade.md`** - bringing a project already under way up to date: the
  safe order, the automatic route and when it stops to ask, the setup script, and the
  one task added to projects that are already live
- **`references/autopilot.md`** - queued runs: the checks before switching on, choosing
  and writing the jobs, the status file, pause and carry on, what Claude Code does on
  each job, Sync after a run, and what always stays with you
- **`references/doc-pack.md`** - exact templates for every document
- **`references/prompt-recipes.md`** - the six-part prompt shape, plus worked recipes for
  the first deploy, a new screen, a third-party integration, an LLM feature (with an add-on for apps that call Claude), an
  automation, an approval audit, the customer A/B test and a bug report
- **`references/claude-code-setup.md`** - verified `CLAUDE.md`, `.claude/rules/`, skill and
  subagent frontmatter syntax, the two subagent templates, the `/checkpoint` safety
  checks, permission modes, the superpowers handling, the traps that fail silently
- **`references/tooling.md`** - the capability scan and the skill-visibility gap
- **`references/memory.md`** - what to write down and what to leave out

---

## Who this is for

Someone who ships, understands systems, and has ideas worth building, but who will not
catch a bad architectural call by reading a diff. Build Mode assumes that by default:
it decides for you, explains in one line why, keeps prompts self-contained, and verifies
the work rather than trusting a "done" message.

Tell it you read code fluently and it dials back the explaining.

---

## Notes

- The prompt recipes and the generated `/checkpoint` assume Node and npm. Build Mode
  adapts the commands for a Python, Swift or other stack, but the templates read as
  JavaScript.
- Costs are quoted in pounds per month. Change that line in `SKILL.md` if you want
  another currency.
- Verified against Claude Code as of November 2026 (v2.1.316), with `/goal`, mods and
  `/design` checked on 6 November 2026. It moves fast, so check the live docs at
  [code.claude.com](https://code.claude.com/docs) if something behaves differently to the
  `claude-code-setup.md` reference.

## Licence

MIT. See [LICENSE](LICENSE).
