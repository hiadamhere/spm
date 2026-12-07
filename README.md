# 📦 spm — Skill and Plugin Manager

**spm** is a package manager for AI agent *skills*. Find skills in Git catalogs, install them into the coding agents you choose, and update them when their sources change.

spm follows the open agent-skills conventions, so one install reaches every agent that reads them: the
skill is copied once to the shared **`.agents/skills/<skill>/`** folder (project) or
**`~/.agents/skills/<skill>/`** (global), which every agent following that convention reads directly, and
every other selected agent gets a **link** to that copy (a junction on Windows, no admin needed; a full copy
if linking fails, or always with `--copy`). The full agent list with keys and folders is in the
[agent directory](https://github.com/hiadamhere/spm/blob/main/docs/agents.md). Run `spm agents` to see which agents are detected on your machine.

By default a skill installs to the shared `.agents/skills/` copy plus **every agent detected on your
machine** — use the interactive checklist or the `--agents` flag to pick a different set. See
[Choosing which agents](#choosing-which-agents).

**For teams:** skills come from **catalogs** — Git repos indexed by a `catalog.json`. Publish one for your
team (internal repos included) and a single `spm catalog import <url>` subscribes every developer to the
same set, with your catalog taking priority over the public index. See
[Catalog indexes](#catalog-indexes-catalogjson).

## Install

**npm** ships native binaries for Windows x64, Linux x64, and macOS on Intel and Apple silicon. No .NET installation is required.

```bash
npm install -g @hiadamhere/spm
# or run it without installing:
npx @hiadamhere/spm --help
```

**Homebrew** (macOS on Intel or Apple silicon, and Linux x64):

```bash
brew install hiadamhere/spm/spm
```

**Scoop** (Windows x64):

```bash
scoop bucket add spm https://github.com/hiadamhere/scoop-spm
scoop install spm
```

**winget** (Windows x64):

```powershell
winget install hiadamhere.spm
```

**Standalone binary** — download the self-contained executable for your platform from the
[latest release](https://github.com/hiadamhere/spm/releases/latest) (also no .NET required).

**.NET tool** — install from [NuGet](https://www.nuget.org/packages/spm) with the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0):

```bash
dotnet tool install -g spm
```

Verify any of them with `spm --help`, or run `spm` with no arguments for an interactive REPL.
See the [release notes](https://github.com/hiadamhere/spm/releases) for changes and upgrade instructions.

## Two ways to get skills

**Install one now** — point spm at any GitHub repo that has skills; nothing is kept around:

```bash
spm install anthropics/skills            # pick one or more of the repo's skills
spm install anthropics/skills/pdf        # install one directly
```

spm shallow-clones the repo to a temp folder, deploys the skill, and throws the clone away. No subscription, no clutter.

**Subscribe to a library** — when you'll reuse a set of skills, add it as a *catalog*; its skills then show up in `list`/`search` and install by bare name:

```bash
spm catalog add mine https://github.com/you/skills.git   # or: spm catalog add mine you/skills
spm catalog sync                                          # clone/pull subscribed catalogs
spm list                                                  # everything available, with descriptions
spm install some-skill                                    # by name — no URL needed
```

Or import a curated index of repos in one go:

```bash
spm catalog import          # spm's official featured catalog
spm catalog sync
```

Run `spm` with no arguments for an interactive REPL.

## Teach your agents spm

spm ships its own skill, so your agents can search and install skills for you instead of you doing it by hand:

```bash
spm install spm --global      # the `spm` skill: when to reach for spm, every command, MCP vs CLI
```

The featured catalog provides it, and the first interactive launch offers to install it after importing the
catalog. With the skill loaded, an agent that hits "is there a skill for X?" runs `spm search`, shows you the
candidates, and installs the one you pick — via the CLI, or via spm's MCP tools when the host has
`spm mcp serve` registered (the skill explains which to use when).

## Choosing which agents

Every install writes the shared `.agents/skills/` copy. In `spm agents`, a `*` marks agents that read it
directly in a project. An agent can still need its own global folder. You choose which agents get links.

- **On a terminal**, install shows a checklist of those agents — the ones detected on your machine are
  pre-checked (Claude Code when nothing is detected), and your last choice is remembered (space to toggle,
  enter to confirm).
- **Non-interactively / in scripts**, pass `--agents` with comma-separated keys (see `spm agents` or
  the [agent directory](https://github.com/hiadamhere/spm/blob/main/docs/agents.md)):

  ```bash
  spm install pdf --agents claude-code,windsurf   # these two, plus the shared .agents/skills copy
  spm install pdf --agents universal              # the shared copy only
  spm agents                                      # every key, with detection status
  ```

  The spm 0.3 keys (`claude`, `gemini`, `copilot`, `hermes`) still work as aliases.

Combine with the scope flags below (`--project` / `--global` / `--all`) to control *where* as well as
*which*, and add `--copy` to copy the skill into each agent folder instead of linking.

## install vs catalog — which do I use?

| | `spm install org/repo` | `spm catalog add` / `import` |
|---|---|---|
| **For** | grabbing a skill once | a library you'll reuse |
| **Keeps a clone?** | no (temp, discarded) | yes (a subscription) |
| **Reference by** | the repo each time | bare skill name |
| **Updates** | re-fetches the repo | pulls the catalog |

Both honor a repo's custom skills location — see [Skill layout](#skill-layout).

## Discovering skills

- **`spm list`** shows every skill across your catalogs, grouped by catalog, one line each with its description and install status.
- **`spm search <text>`** (alias `find`) ranks skills by relevance across names and descriptions — not just an exact substring. It's tolerant of word order, partial words/stems, and typos, so `spm search "seo website"` surfaces a skill described as *"analyze a website's SEO and ranking factors."*
- **`spm info <skill>`** (alias `show`) prints a detail view: catalog, description, install status/scope, version, and reference-file count.

Descriptions are read from each skill's `SKILL.md` YAML frontmatter (`description:`).

## Skill layout

A skill is a folder with a `SKILL.md` (its `name` + `description` frontmatter) and optional `references/`:

```
my-skill/
├── SKILL.md
└── references/
```

By default spm looks for skills under `skills/` at a repo's root. To keep them elsewhere, add a **`skills.json`** at the repo root — vendor-neutral, so any tool can adopt it:

```json
{ "path": "packages/skills" }
```

`path` may also be a list: `{ "path": ["skills", "extra/skills"] }`. This works for both `install org/repo` and subscribed catalogs.

## Catalogs

A catalog is a subscription to a skills repo. Manage them with:

```bash
spm catalog add <name> <url|org/repo> [--priority N] [--local <path>]
spm catalog import [<catalog.json url | org/repo | official>]
spm catalog sync            # clone/pull all subscribed catalogs
spm catalog list
spm catalog remove <name>
spm catalog root [<path>]   # where clones are stored (or set SPM_HOME)
```

- **Priority** (lower wins) decides which catalog provides a skill when names collide.
- **`--local <path>`** reuses a clone you already have (or clones there instead of the default root) — great for turning an existing checkout into a catalog. `catalog remove` never deletes a `--local` clone.
- **Private repos** work through your existing git auth (SSH keys, credential manager).
- **Clone location** defaults to `~/.spm/catalogs/`. Use `spm catalog root <path>` to select a new root. Open sessions use it on their next command. Run `spm catalog sync` to populate it. Existing clones stay in place, and a catalog added with `--local` keeps its own path. `SPM_HOME` relocates all spm data.

### Catalog indexes (`catalog.json`)

`spm catalog import` subscribes to every repo listed in a **`catalog.json`** index — spm's official one by default, or any URL / `org/repo` you pass:

```json
{
  "name": "spm featured",
  "description": "Curated agent skills",
  "repos": [
    { "url": "https://github.com/anthropics/skills", "name": "anthropic" },
    { "url": "https://github.com/openai/skills", "path": "skills/.curated", "name": "openai" }
  ]
}
```

Each entry needs a `url`; optional `path` overrides that repo's skills folder (if it has no `skills.json`), and optional `name`/`description` are for nicer output.

**Your own catalog.** The index is just a file, so a team can publish its own: list your internal skill
repos in a `catalog.json`, host it anywhere your developers can reach (a raw Git URL, an `org/repo`, or a
local path), and one `spm catalog import <url>` subscribes everyone to the same set. Give a team catalog a
lower `--priority` number than the featured index and its version of a skill name wins when both provide it.

```bash
spm catalog import https://intranet.example/catalog.json
spm catalog add platform you/agent-skills --priority 10
```

### Staying current without thinking about it

When you launch the interactive REPL (a bare `spm`) in a real terminal, spm offers two courtesies: on a
fresh install with no catalogs, to **import the featured catalog** and sync it; and when your catalogs were
last synced more than **7 days** ago, to **sync them now**. Each is a question, not a gate — "Not now" is
remembered for a week, "Never ask again" turns it off (`spm config prompts on|off` toggles it back), and
setting `SPM_NO_PROMPT=1` silences it entirely. Nothing is ever asked when spm runs with arguments, in
scripts or CI, with redirected input, or as an MCP server.

## Scopes

- Inside a project (a folder with `.git` or `package.json`), `spm install <skill>` asks for a scope in a terminal and defaults to **project** in scripts. Set `--answer:scope=0` for project, `1` for global or `2` for both. The MCP `install` tool accepts the same integer in `answer.scope`.
- Outside a project, it deploys **globally** for every detected agent.
- `--project` forces project-only; `--global` forces global-only; `--all` does both.
- To pick *which agents* receive the skill, see [Choosing which agents](#choosing-which-agents) above.
- `spm uninstall <skill>` removes only that skill's files/sections, using the same scope rules. Run `spm uninstall` with **no name** to pick a scope and then multi-select which installed skills to remove.

## Updates

Skill versions are tracked by their source's Git commit SHA.

```bash
spm update my-skill   # re-fetch this skill, refresh if it changed
spm update            # pick which installed skills to update (or updates all non-interactively)
spm resurrect         # review skills whose files went missing
```

An update **refreshes only the deployments that still exist**, reproducing the exact scope, agents, and project directory the skill was installed with — from anywhere. Skills installed straight from a repo (`install org/repo`) update by re-fetching their source; subscribed ones update by pulling the catalog.

If a source is unavailable or a deployment fails, `spm update` continues with the other skills and exits with an error listing the ones to retry. Fix the reported cause and rerun `spm update <skill>`.

If you've **manually deleted** a skill's files, update won't silently restore them — it marks the skill *lost* and leaves it alone. `spm resurrect` lists lost skills and lets you **restore** (reinstall where they were) or **forget** them. So: *update keeps things current; resurrect brings back what you removed.*

## Health check and cleanup

```bash
spm doctor            # read-only diagnosis of every tracked skill and spm folder
spm doctor --all      # include the healthy ones
spm doctor --untracked  # list the skill folders spm doesn't track (by default only counted)
spm cleanup           # preview what cleanup would do — changes nothing
spm cleanup --apply   # do it (asks first on a terminal; --yes skips the question)
```

`doctor` reports, per skill and scope: **lost** (nothing on disk), **partial** (an agent's folder is missing),
**broken link**, **old layout** (not yet migrated — `spm update <skill>` does it), **copy, not link** and
**content differs** (a real folder where a link was expected), plus **untracked** skill folders in your agents'
directories, **staging leftovers** from interrupted installs, **stale catalog clones**, and forgotten temp clones.

`cleanup` is deliberately conservative. It only acts where spm can prove ownership: it unlinks broken links,
moves staging leftovers and stale clones to a **quarantine** folder (`~/.spm/quarantine/<timestamp>/`, mirroring
their original paths so you can put them back), deletes spm's own temp clones, and flags lost records for
`spm resurrect`. Untracked folders — yours, or another tool's — are reported and never touched, and a real
folder with edited content is never replaced automatically.

## MCP server

spm ships an MCP stdio server so agents can find and install skills without leaving the conversation. Start it with `spm mcp serve` and point your MCP client at it — spm exposes its commands as tools: `search` (find a skill by intent), `list`, `info`, `install`, and the `catalog_*` family. So instead of you wiring up a skill by hand, the agent can search a catalog and install the right one itself.

The server marks read-only tools such as `list` and `search`, and marks destructive tools such as `uninstall`, `catalog_remove`, and `cleanup`. Your MCP client decides when to ask for confirmation.

## Known limitations

- A skill's install state is tracked once per skill name, not per project — installing the same skill into several projects tracks only the most recent project path.
- Keep the shared copy in the project's `.agents/skills/` folder. Moving or deleting it breaks agent links. Run `spm doctor` to inspect the deployment. If `spm update` reports the skill as lost, use `spm resurrect` to restore it.
- Upgrading from spm 0.3: the old per-agent rule files (Cursor `.mdc`, Cline rules, Aider `read:` entries, Copilot instructions) and folders are removed by the next `spm update` or `spm uninstall` of that skill. Aider is no longer a deploy target: it has no skills folder to deploy into.
- When upgrading from 0.4.0, run `spm update` to migrate existing installs to the current agent folders.
  spm keeps older copies that differ from the catalog and prints their paths for review.

## Built with

[Repl Toolkit](https://github.com/yllibed/repl) (command graph, REPL, and MCP integration) and [Spectre.Console](https://spectreconsole.net/).

## License

spm uses the [MIT license](https://github.com/hiadamhere/spm/blob/main/LICENSE). The website fonts use the SIL Open Font License. See the notices for [DM Sans](https://github.com/hiadamhere/spm/blob/main/docs/assets/fonts/OFL-DM-Sans.txt) and [DM Serif Display](https://github.com/hiadamhere/spm/blob/main/docs/assets/fonts/OFL-DM-Serif-Display.txt).
