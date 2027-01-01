# Tooling - what is available and how to use it

Two failure modes this file exists to prevent. One: planning around a tool the user does not have, so the plan quietly does not work. Two: Claude Code hand-rolling something an installed skill already does properly, because nobody told it the skill was there. Both are cheap to avoid and expensive to discover late.

## The two sides

Cowork and Claude Code load skills from different places. Cowork uses the skills enabled on the user's claude.ai account. Claude Code uses `~/.claude/skills/` on their machine plus the project's `.claude/skills/`. Neither can see the other's, and you cannot copy one across.

**So the inventory is a thing you establish, not assume.** Do it once at kickoff, write it into `docs/TOOLING.md`, and never guess again in that project.

**Where both sides have a skill, name it directly in prompts.** "Use `ui-ux-pro-max` for the component patterns" is a stronger instruction than "if `ui-ux-pro-max` is installed, use it, otherwise work from DESIGN.md" - the hedge earns nothing once you have confirmed it is there, and a hedged prompt reliably produces "I'll use the skill" followed by improvisation.

**Where only Cowork has it, bake the output in instead.** This is the single most useful thing this skill does. Use the design skills here, in Cowork, and write their actual conclusions - the hex values, the type scale, the spacing steps - into `docs/DESIGN.md`. Use the database skills here and write the resulting rules into `docs/ARCHITECTURE.md`. Claude Code then reads a document with real numbers in it and does not need the skill at all.

The `design` skill (the Claude Design canvas) is the clearest case. It is Cowork-only, and it is how the screen mockups in `docs/design/` get made: draft the artboards here, get the user's yes, render them to PNG. Claude Code never needs the skill; it needs the pictures, which it can read.

Do this even when both sides have the skill. A document beats a skill call: it is already decided, it cannot drift between sessions, and it survives a compact. The skill on the Claude Code side becomes a second pair of hands rather than the only source.

**Where neither side has it, say so and give the fallback in the same breath.** A named gap with a workaround is fine. A silent gap is what wrecks a plan.

## The one dependency that changes what this skill can promise

**A browser-driving tool on the Claude Code side.** Either the Playwright MCP or the `webapp-testing` skill. This is what lets `/checkpoint` click through the work and prove a task is done, rather than assert it. Nothing in Cowork can do this: Cowork has no route to localhost on the user's machine, so the only side that can run the app is the side that lives on it.

Check for it at kickoff and record the answer.

- **Present.** Generate `/checkpoint` with the browser walk in, as written in `claude-code-setup.md`. This is the intended setup.
- **Absent.** Generate `/checkpoint` with build and typecheck only, and **tell the user plainly what that costs**: Claude Code can now prove the code compiles but not that the feature works, so every Done-when tick lands back on them to click, once, manually. Then offer the fix in the same message - installing the Playwright MCP is a few minutes and it is the highest-value thing they can add to this workflow. Do not quietly generate a weaker `/checkpoint` and say nothing.

Never write a check into `/checkpoint` that the machine cannot run. A command that errors every time trains the user to ignore the output, which is worse than not having the check.

## Running the scan

**What is connected here.** `ListSkills` for the skills on their account, `ListConnectors` for the MCP servers wired into this session. If a job needs a connector they do not have, `SearchMcpRegistry` then `SuggestConnectors` rather than working around the gap.

**The host gets checked specifically**, because Sync and Unblock lean on it more than on anything else. Is the host from the interview connected here (Vercel and Railway both have Claude connectors)? Does Claude Code have its MCP or CLI? For a host other than those two, search its docs for "Claude Code" and "MCP"; many now publish both. Whatever you find goes in the Hosting section below, and whatever is missing goes in **Not available** with the fallback.

**What the project already has.** If the project folder is connected, list it:

```bash
ls -la /sessions/<session>/mnt/<project>/.claude/skills/ 2>/dev/null
cat  /sessions/<session>/mnt/<project>/.mcp.json 2>/dev/null
```

Two path traps worth remembering. `device_list_dir` and `device_stage_files` take the real path on the user's machine (`/Users/<name>/...` or equivalent). `device_bash` runs in a Linux VM where connected folders are mounted at `/sessions/<session>/mnt/<folder-name>` - run `ls mnt/` to get the exact name. And that VM has **no network**, so git reads, node and python work, but `npm install`, `git push` and anything that fetches do not.

**What is on their machine globally.** You cannot see it. `device_bash` only reaches connected folders, not their home directory, so `~/.claude/skills/` and `~/.claude.json` are out of reach. Ask once at kickoff, write the answer into `docs/TOOLING.md`, and never ask again in that project. That inventory - accounts, CLIs, which MCPs Claude Code has - is the most valuable thing in the file, precisely because it is the part you cannot look up.

## docs/TOOLING.md

Write what you found into the project so both sides can read it. Keep it short; it is a lookup, not an essay.

```markdown
# Tooling

## MCP servers
| Server | Available to | Use it for |
|---|---|---|
| Playwright | Claude Code | Driving a real browser. This is how `/checkpoint` proves a task is done. |
| Supabase | Both | Schema, migrations, RLS advisors, logs. Ask it rather than guessing at the database. |
| <Host: Vercel / Railway / yours> | <Both / Cowork / none> | Deploys, build logs, runtime errors. Check here first when a deploy fails. Keep the row for this project's host and delete the others. |
| GitHub | Both | Commits, PRs, issues. |
| context7 | Claude Code | Current docs for any third-party library. |

## Plugins
Ask whether the user has any Claude Code plugins enabled, and check `/plugin` output if
they can paste it. **obra/superpowers** matters most: it is common, it loads itself on
every session, and it will re-open design questions this skill already settled unless
`CLAUDE.md` tells it not to. See `claude-code-setup.md` for the full handling.

Also look for **GreenSock's `gsap-skills`**. It is the right tool for Showcase builds, but installed at user scope it is active in every project, and its React skill recommends GSAP for any React animation unless a library has been chosen. That is why non-Showcase UI prompts say "Animation: CSS and Motion only, not GSAP". See `motion.md`.

## Skills
| Skill | Cowork | Claude Code |
|---|---|---|
| <e.g. ui-ux-pro-max> | yes | yes |
| <e.g. dataviz> | yes | no - bake values into DESIGN.md |
| <e.g. design> | yes | no - mockups rendered to docs/design/*.png, which Claude Code reads |
Name the both-sides ones directly in prompts. No hedging.

## Hosting
<!-- Sync and Unblock read this. /checkpoint reads the Deploying section of CLAUDE.md
     instead, so keep the two saying the same thing. Fill every line; "unknown" is a finding. -->
Host: <Vercel project `<name>` | Railway project `<name>`, services web/worker/postgres | Netlify site `<name>` | ...>
Live URL: <https://...> (Sync opens this, and `/version` on it)
Deploys when: <push to main | push to main, after GitHub Actions pass | `fly deploy`, run by the user>
Runs on deploy: <nothing | migrations, via the pre-deploy command, against production>
Deploy status and build logs: <Vercel MCP `list_deployments`, `list_deployment_events` | Railway MCP `list-deployments`, `get-deployment-diagnosis` | `<host>` CLI on the Claude Code side | dashboard only, user pastes>
Runtime logs and errors: <Vercel MCP `get_runtime_errors` | Railway MCP `railql-query` (logs, HTTP errors, metrics) | ...>
Live commit: <`/version` shows `VERCEL_GIT_COMMIT_SHA` | `RAILWAY_GIT_COMMIT_SHA` | `COMMIT_REF` baked in at build | ...>
Variables set in: <host dashboard | `railway variables` | ...>. Never in a committed file.

## Accounts
GitHub: `<owner>/<name>` (the user's account or their organisation)
Supabase: project `<ref>`, free tier
<Host>: <plan>, connected to the GitHub repo
Domain: <where it is registered>

## Not available
<Things neither side has, and what to do instead. Be specific: "no browser tool on the
Claude Code side, so /checkpoint builds and typechecks only and the user clicks the rest."
This section stops you re-proposing the same missing thing every session.>
```

The **Not available** section earns its place. It stops you re-proposing the same missing thing every session.

## Naming tools in prompts

Add one line to every prompt you hand over. This is the highest-leverage line in the whole skill. Claude Code will not go looking for a skill nobody reminded it of, so an install full of good skills sits unused while it hand-rolls a colour palette from scratch. If the user's Claude Code shows usage counts per skill, look: the ones that get named get used, and the rest read "never used".

```
**Use these:** `docs/DESIGN.md` for the palette and type scale - the values there are
already decided, do not invent new ones. `ui-ux-pro-max` for the component patterns
and `ux-designer` for the empty state and the error copy.
```

Point at the document first, since that always exists and is already decided. Then name the skills, plainly, no conditionals.

Rough mapping from task type to what to name:

| Task | Name these |
|---|---|
| Any screen or component | The mockup in `docs/design/`, `docs/DESIGN.md` (§Layout, §Hierarchy, §Copy, §Screens), `ui-ux-pro-max`, `frontend-design` |
| Stat tiles, sparklines, progress rings | `ui-ux-pro-max` chart patterns, plus the chart tokens in `docs/DESIGN.md` (designed in Cowork with `dataviz` where installed) |
| Forms, onboarding, empty states, error copy | `ux-designer` |
| Reviewing UI that already exists | `web-design-guidelines` |
| Database, auth, RLS, migrations on Supabase | `supabase`, `supabase-postgres-best-practices`, Supabase MCP |
| Database on Railway Postgres (Drizzle, Better Auth) | `supabase-postgres-best-practices` (it is Postgres advice), `context7` for current Drizzle and Better Auth docs, Railway MCP for the service wiring |
| A failed deploy, a service that will not start, errors in production | The host's MCP tools from the Hosting section of `docs/TOOLING.md`; failing that, its CLI |
| Anything Railway-specific: services, variables, domains, volumes | `use-railway` skill and Railway MCP, where the Railway plugin is installed |
| React or Next.js structure and performance | `vercel-react-best-practices`, `vercel-composition-patterns` |
| Anything that moves on an app screen | `docs/DESIGN.md` §Motion and the craft rules from `motion.md` in the Constraints, with "Animation: CSS and Motion only, not GSAP"; `context7` for Motion's docs |
| Page transitions | `vercel-react-view-transitions` |
| Showcase pages: scroll scenes, split text, 3D | `gsap-skills:gsap-react`, `gsap-skills:gsap-scrolltrigger`, `gsap-skills:gsap-plugins` where GreenSock's plugin is installed (full list in `motion.md`); `context7` for React Three Fiber |
| Native iOS or macOS | `apple-hig` |
| Public pages, metadata, schema, sitemap | `references/findability.md`; SearchFit SEO's `schema-markup`, `on-page-seo` and `internal-linking` where `docs/TOOLING.md` says it is installed in Claude Code |
| Checking it works before saying done | Playwright MCP, `webapp-testing` |
| Any third-party library or API | `context7` MCP for the current docs |
| A feature where the app itself calls Claude through the API | `/claude-api`, the skill that comes with Claude Code, then the live prompting guide for the model the app uses (AI feature (app calls Claude) in `prompt-recipes.md`) |
| Charts, dashboards, KPI tiles | `ui-ux-pro-max`, plus the chart values already in `docs/DESIGN.md` |

For MCP work, name the tool, not just the server: "use the Supabase MCP `get_advisors` to check the RLS policies" beats "use Supabase".

## Wiring MCP servers into Claude Code

A `.mcp.json` in the project root makes servers available to Claude Code the way they are to you here. Worth setting up at kickoff for the database and the host - Supabase, Vercel, Railway, or whatever the host publishes - because it is the difference between Claude Code reading the real schema and Claude Code guessing at it.

Some hosts ship a Claude Code plugin that does this wiring for them. Railway's is `/plugin install railway@claude-plugins-official`: its hosted MCP server plus the `use-railway` skill, signed in with OAuth. It also ships a hook that auto-approves single Railway CLI calls; the `ask` and deny rules in `settings.json` still win over it. Prefer a host's own plugin over a hand-written `.mcp.json` entry when one exists.

The user has to add the credentials themselves. Give them the file and tell them which environment variables to fill in; never write a key into a file that gets committed. Check the current config shape at `/docs/en/mcp` before generating one, since this format has changed before.

## When the tool is missing

Say so plainly and give the fallback in the same breath. "There is no Stripe connector wired up, so I cannot check live payments. I will plan the integration from the docs and you can verify the first test payment yourself." A named gap with a workaround is fine. A silent gap is what wrecks a plan.
