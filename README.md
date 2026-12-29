<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CODE20WIZARD/repo-maturity-index/main/brand/harness-score-logo-dark.svg">
    <img alt="Harness Score" src="https://raw.githubusercontent.com/CODE20WIZARD/repo-maturity-index/main/brand/harness-score-logo.svg" width="440">
  </picture>
</p>

<h1 align="center">Harness Score</h1>

<p align="center">
  <b>A free, open-source CLI that scores how ready your code is for AI coding agents, from one repo to a whole organization, and tells you what to fix first.</b><br>
  Runs locally in seconds: no LLM calls, no network, no sign-up.
</p>

<p align="center">
  <a href="https://github.com/CODE20WIZARD/repo-maturity-index/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/CODE20WIZARD/repo-maturity-index/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://www.npmjs.com/package/harness-score"><img alt="npm" src="https://img.shields.io/npm/v/harness-score"></a>
  <a href="https://code20wizard.github.io/repo-maturity-index/"><img alt="docs" src="https://img.shields.io/badge/docs-guide-blue"></a>
  <img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="node &gt;=18" src="https://img.shields.io/badge/node-%3E%3D18-339933">
  <a href="https://github.com/CODE20WIZARD/repo-maturity-index/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/CODE20WIZARD/repo-maturity-index?style=flat"></a>
</p>

```bash
npx harness-score                 # one repository
npx harness-score --repos ~/work  # every repository in a folder
npx harness-score --org acme      # a whole GitHub organization, no cloning (opt-in network use)
npx harness-score init            # preview the AGENTS.md and settings it would write
```

> The repository is `CODE20WIZARD/repo-maturity-index`. The published package and the CLI binary are still called **`harness-score`**.

## Table of contents

- [Why it exists](#why-it-exists)
- [Quick start](#quick-start)
- [What you get](#what-you-get)
- [Team and org scale](#team-and-org-scale)
- [Supported tools](#supported-tools)
- [Safety, determinism and honest limits](#safety-determinism-and-honest-limits)
- [Outputs and badges](#outputs-and-badges)
- [GitHub Action](#github-action)
- [Plugins and MCP](#plugins-and-mcp)
- [Maturity ladder](#maturity-ladder)
- [Six dimensions](#six-dimensions)
- [Configuration](#configuration)
- [Stability and versioning](#stability-and-versioning)
- [Docs](#docs)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Why it exists

An AI coding agent is a model plus a **harness**: the context files, rules, skills, hooks, tests, CI and guardrails wrapped around it. You rent the model; you own the harness. Two repositories can run the same model and get very different results, because one has **guides** that steer the agent, **sensors** that verify its work and **guardrails** that stop damage, and the other has none.

Without a harness, the agent rediscovers your conventions every session, runs a destructive command it shouldn't, or ships code nothing checked. The fix isn't "prompt better". It is building the harness. Harness Score shows where yours stands and which piece to add next.

The scan reads files only. Every check is a filesystem fact (a file exists, parses, matches a pattern), never a judgment call and never an AI call. Results are reproducible: your laptop and CI agree, so you can gate merges on them.

| You are | What you get |
|---|---|
| 🧑‍💻 **Developer or AI engineer** | See why the agent keeps tripping over your repo. Every failed check names the file and links a recipe. |
| 🧭 **Tech lead or staff engineer** | Agree on a target level, gate pull requests with `--min-level`, and keep the score from going down. |
| 📊 **Engineering manager** | Scan many repositories at once: level spread, which AI tools are set up where, and the fixes that help the most repos. |

## Quick start

No install needed:

```bash
npx harness-score
```

Or install it for repeated, offline or CI use:

```bash
npm i -g harness-score                 # global binary
npm install --save-dev harness-score   # pinned in a repo's devDependencies
```

Common commands:

```bash
harness-score                          # score the current repository
harness-score --json                   # machine-readable report
harness-score --md report.md           # Markdown report
harness-score --min-level 3            # exit 1 if the repo is below L3
harness-score --diff                   # compare against a baseline (see the docs)
harness-score init                     # preview generated AGENTS.md and settings
harness-score init --write             # apply them
```

No terminal handy? **[Score any public GitHub repository in your browser](https://code20wizard.github.io/repo-maturity-index/try/)**. It runs the same scanner client-side and reads the repo straight from GitHub. Unlike the CLI, that mode uses the network. There is no server, account or tracking.

## What you get

One command gives you:

- a **maturity level** from L0 to L4 and a **108-point** breakdown across **six dimensions** and **36 checks**,
- the **exact gap** blocking the next level,
- a **ranked list of fixes**, each naming the file and linking a recipe.

Illustrative terminal output:

```text
  harness-score  ~/my-app

  Maturity: L2 · Guided   Score: 70/108 (65%)
  Detected: Cursor / Grok Build, Claude Code

  Context & Guides     ████████████████░░░░  80%  16/20 pts
  Skills & Commands    █████████████░░░░░░░  65%  11/17 pts
  Hooks & Guardrails   ░░░░░░░░░░░░░░░░░░░░   0%   0/14 pts
  Sensors & Feedback   ████████████████░░░░  80%  16/20 pts
  CI Feedback          ██████████████░░░░░░  71%  10/14 pts
  Hygiene & Safety     ███████████████░░░░░  74%  17/23 pts

  To reach L3: sensors ≥ 60%; ci ≥ 50%
```

Other analyses, all opt-in flags on the same scan:

| Flag | Purpose |
|---|---|
| `--references` | Check that paths and commands mentioned in your instruction files actually exist |
| `--conflicts` | Detect contradicting instruction files |
| `--packages` | Score a monorepo package by package |
| `--policy policy.json` | Apply a company rule with expiring waivers |
| `--verify` | Prove tests and hooks really run (**runs repository code**, so it is opt-in) |

## Team and org scale

Point it at a folder of repositories (or list them) and get one report: the level of each repo, the average, which tools are configured where, and the failing checks that recur across the most repos (the fixes with the widest reach).

<details>
<summary>Example team report (illustrative)</summary>

```text
  $ npx harness-score --repos ~/work

  harness-score team · 4 repositories

  Repository   Level  Tools
  api          L3     Claude Code, Cursor
  web          L2     Cursor
  mobile       L1     -
  infra        L4     Codex

  Fixes with the widest reach
  HKS-03  fails in 3/4 · Risky operations are gated
  CI-04   fails in 3/4 · Pre-commit checks installed
```

</details>

```bash
harness-score ./api ./web ./mobile                      # explicit list
harness-score --repos ~/work --md team.md               # Markdown team report
harness-score --repos ~/work --json                     # aggregate JSON
harness-score --repos ~/work --min-level 2              # exit 1 if any repo is below L2
harness-score --repos ~/work --teams teams.json --html report.html   # per-team averages, one shareable HTML file
harness-score --repos ~/work --history ~/.harness-history            # save a snapshot, compare with the last
harness-score --org acme --html report.html             # whole GitHub organization, no cloning
```

A legacy repository can set `"reportOnly": true` in its own `.harness-score.json` to stay in the report and averages without failing `--min-level`. `--enforce-min-level` ignores that setting.

| You want | Run |
|---|---|
| 🏢 A monorepo, package by package | `harness-score --packages` |
| 📜 A company rule with waivers | `harness-score --policy policy.json --min-level 2` |
| 🌐 A whole GitHub organization | `harness-score --org acme` (the only mode besides the browser scanner that uses the network, and only when you ask) |

Guides: [Measure and improve](https://code20wizard.github.io/repo-maturity-index/guide/measure-and-improve) · [From one repository to a company](https://code20wizard.github.io/repo-maturity-index/guide/from-one-repo-to-a-company).

## Supported tools

One harness, one maturity model, many tools. Harness Score recognises configuration from **15 AI coding tools**:

| | |
|---|---|
| Claude Code | Cursor / Grok Build |
| GitHub Copilot | Codex |
| Devin Local (including legacy Windsurf files) | Cline |
| Continue | OpenCode |
| Antigravity | Gemini CLI |
| JetBrains Junie | Kilo Code |
| Kiro | Zed |
| Command Code | |

Any other tool that reads shared files such as `AGENTS.md` benefits from the tool-agnostic checks. A check passes if **any** tool's version of it is in place, so you are never penalised for picking one tool over another. Coverage differs per tool (some don't have hooks or subagents scored yet), so see the [support matrix](https://code20wizard.github.io/repo-maturity-index/guide/multi-harness) and [supported stacks](https://code20wizard.github.io/repo-maturity-index/guide/supported-stacks).

## Safety, determinism and honest limits

**Invariants** (permanent commitments, not version-scoped promises):

- zero LLM calls,
- zero network access in the default scan,
- zero runtime dependencies,
- same input, same output.

**How the scan treats your tree**

- It walks the relevant filesystem tree, including tracked, untracked and ignored files.
- It skips known dependency and generated directories.
- Followed symlink targets must stay inside the scan root.
- It never reads file bodies larger than 512 KiB.
- An emergency fuse stops pathological trees above 1,000,000 files.
- Hitting the fuse, finding an out-of-root symlink, or meeting an unreadable relevant path marks the snapshot as **incomplete** instead of publishing its score as authoritative (exit code `2`).
- Devbox's generated `.devbox/` directory is skipped. `devbox.json`, `devbox.lock` and `devbox.d/` stay visible. Devbox is an environment manager, not a detected AI harness, so it adds no points.

**What it deliberately does not measure**

- **Whether your tests are good.** Only that they exist, run and gate.
- **Whether your rules are true.** A stale rule scores like a fresh one.
- **Functional correctness.** No static scan can verify behavior.
- **Team practice.** Branch protection and review culture live outside the tree.

A high score means the *infrastructure* for reliable agent work exists. It is necessary, not sufficient. Background: [Guardrails and safety](https://code20wizard.github.io/repo-maturity-index/guide/guardrails-and-safety).

## Outputs and badges

| Output | How |
|---|---|
| Terminal | default |
| JSON | `--json` |
| Markdown | `--md report.md` |
| SARIF | `--sarif out.sarif` |
| JUnit and GitLab Code Quality | see [CI recipes](https://code20wizard.github.io/repo-maturity-index/guide/ci-recipes) |
| HTML (team / org / packages) | `--html report.html` |
| Badge SVG | `--badge harness-badge.svg` |
| Share card SVG (1200×630, light and dark aware) | `--card share-card.svg` |

`harness-score --badge-snippet` prints a README line and a ready workflow that keeps the badge current. It runs offline and sends nothing anywhere.

Branded badges for each level (`badge-l0` to `badge-l4`):

<p align="center">
  <img alt="L0" src="https://raw.githubusercontent.com/CODE20WIZARD/repo-maturity-index/main/docs/public/maturity/badge-l0.svg" height="20">
  <img alt="L1" src="https://raw.githubusercontent.com/CODE20WIZARD/repo-maturity-index/main/docs/public/maturity/badge-l1.svg" height="20">
  <img alt="L2" src="https://raw.githubusercontent.com/CODE20WIZARD/repo-maturity-index/main/docs/public/maturity/badge-l2.svg" height="20">
  <img alt="L3" src="https://raw.githubusercontent.com/CODE20WIZARD/repo-maturity-index/main/docs/public/maturity/badge-l3.svg" height="20">
  <img alt="L4" src="https://raw.githubusercontent.com/CODE20WIZARD/repo-maturity-index/main/docs/public/maturity/badge-l4.svg" height="20">
</p>

<p align="center">
  <img alt="L4 · Self-correcting share card" src="https://raw.githubusercontent.com/CODE20WIZARD/repo-maturity-index/main/docs/public/maturity/card-l4.svg" width="480">
</p>

Pin a static badge for your own README:

```md
<img alt="Harness Score L3" src="https://raw.githubusercontent.com/CODE20WIZARD/repo-maturity-index/main/docs/public/maturity/badge-l3.svg" height="20">
```

Or let CI regenerate it on every run and publish `harness-badge.svg` to a badges branch or GitHub Pages:

```md
<img alt="Harness Score" src="https://raw.githubusercontent.com/<you>/<repo>/badges/harness-badge.svg" height="20">
```

X and LinkedIn don't accept SVG uploads. Convert the card with any rasterizer you already have, for example `rsvg-convert -w 1200 share-card.svg -o share-card.png`. The CLI itself stays dependency-free.

## GitHub Action

The root `action.yml` runs the scan on every push or pull request, gates on a minimum level, comments the score on PRs and can emit the badge.

```yaml
# .github/workflows/harness.yml
- uses: CODE20WIZARD/repo-maturity-index@v1   # pin the tag or commit SHA you trust
  with:
    min-level: '3'
    badge: 'harness-badge.svg'
```

No action needed? The CLI alone does the same:

```yaml
- run: npx harness-score --min-level 3 --sarif harness.sarif
```

More recipes (SARIF upload, JUnit, GitLab, team gates): [CI recipes](https://code20wizard.github.io/repo-maturity-index/guide/ci-recipes). Action sources live in [`action/`](action) and [`action.yml`](action.yml).

## Plugins and MCP

| Surface | What it does | Where |
|---|---|---|
| 🤖 **MCP server** | Lets your coding agent score and re-check its own work | `npx -y harness-score mcp` |
| 🟠 **Claude Code plugin** | `harness-audit` command and a harness-engineering skill | [`plugins/claude-code`](plugins/claude-code), catalog in [`.claude-plugin/`](.claude-plugin) |
| ⚡ **Cursor plugin** | The same command and skill for Cursor | [`plugins/cursor`](plugins/cursor) |

`server.json` holds the MCP registry metadata. Setup details: [MCP server guide](https://code20wizard.github.io/repo-maturity-index/guide/mcp-server) and [Cursor harness surface](https://code20wizard.github.io/repo-maturity-index/guide/cursor-harness-surface).

## Maturity ladder

Levels don't just add up points. They gate on the **shape** of your harness. Eighty points of beautiful docs with zero tests is not maturity; it is L1.

| | Level | What it means | Next step |
|---|---|---|---|
| 🌱 | **L0 · Unharnessed** | Agents rediscover the project every session. Mistakes ship unless a human catches them. | Write an `AGENTS.md` |
| 📖 | **L1 · Documented** | A substantive `AGENTS.md` orients every session: what the project is, how to build and test it, what not to touch. | Add scoped rules and a skill |
| 🧭 | **L2 · Guided** | Scoped rules, at least one skill or command, basic hygiene. The harness ships with the code and is reviewed like code. | Add test runner, linter, types, CI |
| 🔬 | **L3 · Sensing** | Tests, linter, type checking and CI re-verify every push. The agent can check its own work with deterministic tools. | Add gate and feedback hooks, pre-commit |
| 🛡️ | **L4 · Self-correcting** | Gate hooks make destructive actions impossible, not just discouraged; feedback hooks lint and format inline. | Keep it there with `--min-level 4` |

The scanner always names the requirement blocking the *next* level (for example `To reach L3: sensors ≥ 60%; ci ≥ 50%`). Thresholds and rationale: [Maturity model](https://code20wizard.github.io/repo-maturity-index/guide/maturity-model).

## Six dimensions

108 points, six dimensions, 36 checks. Each check names a concrete artifact, never "write better rules".

| Dimension | Points | What it measures |
|---|---|---|
| 📖 Context & Guides | 20 | `AGENTS.md` substance, scoped rules and their frontmatter |
| 🧩 Skills & Commands | 17 | Skills, slash commands, subagents, trigger-worthy descriptions |
| 🪝 Hooks & Guardrails | 14 | Gate hooks (block risky actions) and feedback hooks (lint/format on edit) |
| ✅ Sensors & Feedback | 20 | Test runner, linter, type checker, formatter, real test files |
| ⚙️ CI Feedback | 14 | Pipeline runs tests, lint and types on every push; pre-commit installed |
| 🔒 Hygiene & Safety | 23 | `.gitignore`, no leaked `.env` or secrets, license, lockfile, safe MCP config |

Full catalog with remediation recipes: [Metrics and codes](https://code20wizard.github.io/repo-maturity-index/guide/metrics-and-codes) and [Measure and improve](https://code20wizard.github.io/repo-maturity-index/guide/measure-and-improve).

## Configuration

An optional `.harness-score.json` at the repo root supports two ESLint-style keys, so a team can say a check doesn't apply without forking the model:

```json
{
  "extends": ["no-hooks"],
  "rules": { "HYG-05": "off" },
  "reportOnly": false
}
```

Excluded checks are removed from both sides of the score fraction: never penalised, never silently hidden. Every exclusion appears in terminal, Markdown and JSON output. The three checks that detect actively leaked credentials can never be excluded, by a rule or by a preset.

<details>
<summary>A worked improvement plan, from L0 to L4</summary>

1. **→ L1 (an afternoon).** Write `AGENTS.md`: what the project is, how to build and test it, which conventions hold. Include commands even if your sensors are weak.
2. **→ L2 (a day).** Add three scoped rules and one skill for your most repeated procedure. Fix hygiene: gitignore, env files, license.
3. **→ L3 (the real work, if sensors are missing).** Add a test runner, a linter, strict types and a CI workflow that runs all three.
4. **→ L4 (a morning).** Add one gate hook and one feedback hook, committed with their scripts, plus pre-commit. Then set `--min-level 4` in CI so it never regresses.

Recipes for every step: [Guides (feedforward)](https://code20wizard.github.io/repo-maturity-index/guide/guides-feedforward) and [Sensors (feedback)](https://code20wizard.github.io/repo-maturity-index/guide/sensors-feedback).

</details>

## Stability and versioning

Harness Score follows [semantic versioning](https://semver.org/) with a concrete definition of public API:

- **Check IDs** (`CTX-01` … `HYG-08`) are stable. Changing a check's meaning, removing it or repurposing it is a **major** change.
- **The `Report` JSON shape** (everything `--json` emits and the typed programmatic API exports) only gains fields in **minor** versions. Removing or renaming a field is **major**.
- **CLI flags and exit codes** are stable; removals are **major**. Exit codes: `0` pass, `1` gate failure, `2` usage error or incomplete scan.
- **Maturity model evolution** (new checks, point totals, level thresholds) ships in **minor** versions, because it changes what a repository *scores*, not how you *consume* the tool. `--diff` flags it via `maturityModelChanged`, so baselines are never silently misread.
- **Determinism invariants** (zero LLM calls, zero network access in the default scan, zero runtime dependencies) are permanent.

## Docs

The [VitePress guide](https://code20wizard.github.io/repo-maturity-index/) deploys to GitHub Pages from `docs/` via `.github/workflows/pages.yml`, in five locales: English, Español, हिन्दी, Português (Brasil) and 简体中文.

| Page | Topic |
|---|---|
| [What is harness engineering](https://code20wizard.github.io/repo-maturity-index/guide/what-is-harness-engineering) | The model-plus-harness idea |
| [Maturity model](https://code20wizard.github.io/repo-maturity-index/guide/maturity-model) | L0 to L4 and thresholds |
| [Measure and improve](https://code20wizard.github.io/repo-maturity-index/guide/measure-and-improve) | Team mode, check catalog, badges |
| [Metrics and codes](https://code20wizard.github.io/repo-maturity-index/guide/metrics-and-codes) | Check IDs, customization |
| [Multi-harness](https://code20wizard.github.io/repo-maturity-index/guide/multi-harness) | Per-tool support matrix |
| [Guardrails and safety](https://code20wizard.github.io/repo-maturity-index/guide/guardrails-and-safety) | Gate hooks and safe config |
| [Sensors and feedback](https://code20wizard.github.io/repo-maturity-index/guide/sensors-feedback) | Tests, lint, types, CI |
| [Guides and feedforward](https://code20wizard.github.io/repo-maturity-index/guide/guides-feedforward) | `AGENTS.md`, rules, skills |
| [CI recipes](https://code20wizard.github.io/repo-maturity-index/guide/ci-recipes) | Gates, SARIF, JUnit, Code Quality |
| [MCP server](https://code20wizard.github.io/repo-maturity-index/guide/mcp-server) | Agent self-checks |
| [One repo to a company](https://code20wizard.github.io/repo-maturity-index/guide/from-one-repo-to-a-company) | Scaling up |
| [Supported stacks](https://code20wizard.github.io/repo-maturity-index/guide/supported-stacks) | Languages and tooling recognised |
| [Cursor harness surface](https://code20wizard.github.io/repo-maturity-index/guide/cursor-harness-surface) | Cursor specifics |
| [References](https://code20wizard.github.io/repo-maturity-index/guide/references) | Reference check and sources |

## Development

```bash
npm install
npm test            # build + vitest (fixtures pin each maturity level)
npm run lint        # biome
npm run scan        # self-audit, must print L4
npm run docs:dev    # guide dev server
npm run bench -w harness-score   # scan-time benchmark on a synthetic large repo
```

Layout: `packages/cli/` (the CLI and its tests), `action/` and `action.yml`, `plugins/`, `fixtures/`, `scripts/`, `examples/`, `brand/`, `docs/`. Conventions and the maturity-sync rule live in [AGENTS.md](AGENTS.md), written for agents and useful for humans.

This repository **dogfoods itself**: it maintains **L4 · Self-correcting** on its own scanner (`npm run scan`), and CI fails if it regresses.

## Contributing

Issues and pull requests are welcome: new checks, new language or tool recognition (a linter or test runner the scanner doesn't know yet), docs fixes, and bug reports against real-world repositories.

1. Fork, then `npm install`.
2. Make your change, adding or updating a fixture or test under `packages/cli/test/` when behavior changes.
3. Run `npm test`, `npm run lint` and `npm run scan` (it must still print L4).
4. If you touch docs, keep the five locale folders in parity; `scripts/docs-locale-parity.mjs` checks this.
5. Open a pull request using the template.

Proposing a new check or a check change? Open a **[Check change](https://github.com/CODE20WIZARD/repo-maturity-index/issues/new?template=check_change.yml)** issue first. It changes what every existing repository scores, so it needs agreement up front. Be respectful and constructive in all discussion. For a suspected vulnerability, don't post details in a public issue; use GitHub's private vulnerability reporting on this repository's Security tab if enabled, or contact the maintainers directly.

## License

Released under the **MIT** license. Copyright is retained by the original author and contributors; there is no separate license file in this repository.

## Provenance and credits

Harness Score was created by **Fernando Paladini** in the original project [paladini/harness-score](https://github.com/paladini/harness-score). This repository, `CODE20WIZARD/repo-maturity-index`, mirrors that work under a new owner. Commit history has been **re-authored to the new owner**, so commit authorship here does not reflect who wrote the original code. The design, the maturity model and the scanner are Fernando Paladini's work, and credit for them belongs to him and the original contributors.

The guide draws on public writing on harness engineering, including Birgitta Böckeler's articles on martinfowler.com, LangChain's harness lessons and Cursor's own documentation. See the [references page](https://code20wizard.github.io/repo-maturity-index/guide/references) for the full list.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/CODE20WIZARD/repo-maturity-index"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/CODE20WIZARD/repo-maturity-index/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/CODE20WIZARD/repo-maturity-index/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="CODE20WIZARD/repo-maturity-index star, fork and clone history" src="https://opensourceads.com/api/widget/CODE20WIZARD/repo-maturity-index/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/CODE20WIZARD/repo-maturity-index"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/CODE20WIZARD/repo-maturity-index/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/CODE20WIZARD/repo-maturity-index/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="CODE20WIZARD/repo-maturity-index sponsor" src="https://opensourceads.com/api/widget/CODE20WIZARD/repo-maturity-index/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/CODE20WIZARD/repo-maturity-index/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/CODE20WIZARD/repo-maturity-index/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/CODE20WIZARD/repo-maturity-index/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
