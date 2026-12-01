<div align="center">

# 📐 implementation-plan

### The AI coding agent skill that plans before it codes

**Turn one ticket into a researched, verifiable implementation plan,
checked against your real code before a single line is written.**

For Claude Code · OpenAI Codex · Google Antigravity · Gemini CLI · Cursor · GitHub Copilot · OpenCode

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-8A2BE2)](https://agentskills.io)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757)](#claude-code)
[![Works with 7+ agents](https://img.shields.io/badge/works%20with-7%2B%20agents-2ea44f)](#install)
[![GitHub stars](https://img.shields.io/github/stars/lllmoseslll/claude-implementation-plan-skill?style=flat&logo=github)](https://github.com/lllmoseslll/claude-implementation-plan-skill/stargazers)

[Quick start](#quick-start) · [Why](#why) · [What you get](#what-you-get) · [How it works](#how-it-works) · [Install](#install) · [Use](#use) · [FAQ](#faq)

</div>

---

Most AI-written plans are to-do lists written from memory. This skill makes your agent **read the
code first**. Every claim in the plan cites `file:line`, every decision names the alternative it
rejected, and every step is one commit with a check you can run.

The plan is written to your project's private `plans/` repo and leaves nothing for the implementer
to guess. A cheaper model can build it step by step while a stronger one reviews each commit.

<a id="quick-start"></a>

## ⚡ Quick start

```bash
npx skills add lllmoseslll/claude-implementation-plan-skill -a claude-code -a codex -a antigravity
```

Then ask your agent:

> Write an implementation plan for PROJ-123

Using Claude Code? You can also install it as a plugin. See [Claude Code](#claude-code).

<a id="why"></a>

## 🤔 Why not just ask your agent for a plan?

You can. Here is what usually comes back, next to what this skill produces:

| | A plan you get by asking | A plan from this skill |
|---|---|---|
| **Grounded in** | The model's memory of your code | `file:line` citations, read at a fresh `origin/develop` SHA |
| **Decisions** | Picked silently | Numbered, each with the alternative it rejected |
| **Unknowns** | Guessed | Open questions, each with a safe default and the step it blocks |
| **Steps** | "Implement the feature" | One commit each, with the exact message and a **Verify:** line |
| **Risks** | A generic list | Tied to steps, with a cut line for when time runs out |
| **After the build** | Forgotten | A Session log of what the plan got wrong and the tests that prove the fix |
| **Who can build it** | Only the model that wrote it | A cheaper model, step by step, with a stronger one reviewing each commit |

<a id="what-you-get"></a>

## 📋 What you get

One Markdown file, `plans/<ticket-id>-<slug>.md`, with these sections:

| § | Section | What makes it different |
|:-:|---|---|
| 0 | **Contract** | The branch name, the base SHA from a freshly fetched `origin/<integration>`, the commit format, the PR target, and the models for the four roles |
| 1 | **Context** | Every claim cites `path/to/file.ext:line`, read at that SHA. A search that found nothing counts as a finding too |
| 2 | **Research** | Each borrowed pattern or library, and *why it applies here* |
| 3 | **Decisions** | Numbered, each with a rejected alternative. An open question gets a safe default and a gating step instead of a silent guess |
| 4 | **Steps** | One commit per step, each with a **Verify:** line of checks you can observe and the exact commit message |
| 5 | **Risks** | Each tied to a step, including the **cut line**: where to stop if the plan has to be cut |
| 6 | **End-to-end verification** | The acceptance journeys for the whole branch, run before the PR |
| 7 | **Execution prompts** | Who builds and who reviews each step, in landing order |
| 8 | **Session log** | Filled in as each step lands: what the plan got wrong, and the tests that prove it now works |
| 9 | **Pull request** | The title, description and review rules |

<details>
<summary><b>See an example step</b></summary>

```markdown
#### Step 3 — Reject requests over the tenant's rate limit (D2; FR-04).
Add `RateLimitFilter` in `api/src/main/java/.../filter/RateLimitFilter.java`, registered after
authentication. Over the limit it returns `429` with a `Retry-After` header and the standard
error body. Do not touch `PublicHealthController`, which must stay unthrottled.
**Verify:** `RateLimitFilterTest` passes 6 tests including tenant B unaffected by tenant A's
burst; `/health` returns 200 under load; `./gradlew check` green.

**Commit:** `PROJ-123 Add per-tenant rate limiting`
```

</details>

<a id="how-it-works"></a>

## ⚙️ How it works

```mermaid
flowchart LR
    A[Ticket code] --> B[Fetch latest<br/>origin/develop]
    B --> C[Find or create<br/>plans/ repo]
    C --> D[Read the code<br/>at that SHA]
    D --> E[Fill every<br/>section]
    E --> F[plans/proj-123-slug.md<br/>+ open questions]
```

1. **Asks** for the ticket code (if you didn't give one) and what the ticket is asking for.
2. **Fetches** the latest remote integration branch (`develop`, else `dev`) and records its SHA.
3. **Finds** the project's `plans/` repo by walking up from the working directory. If there is
   none, it creates one at the project root and keeps it out of the product repo with
   `.git/info/exclude`.
4. **Researches** the code at that SHA and fills every mandatory section of the template.
5. **Writes** the plan and lists every open question with the step it blocks.

> [!NOTE]
> The planning run never creates the branch, commits or pushes. Those stay your call.

<a id="install"></a>

## 📦 Install

Every agent needs the same folder, `skills/implementation-plan/`. Keep `SKILL.md`,
`template.md` and `lessons-template.md` together and keep the folder named `implementation-plan`.

| Agent | Fastest install |
|---|---|
| **Any agent** | `npx skills add lllmoseslll/claude-implementation-plan-skill -a <agent>` |
| **Claude Code** | `/plugin marketplace add lllmoseslll/claude-implementation-plan-skill` |
| **OpenAI Codex** | `npx skills add lllmoseslll/claude-implementation-plan-skill -a codex -g` |
| **Google Antigravity** | `npx skills add lllmoseslll/claude-implementation-plan-skill -a antigravity -g` |
| **Gemini CLI** | `gemini skills install <repo-url> --path skills/implementation-plan` |
| **GitHub Copilot** | `gh skill install lllmoseslll/claude-implementation-plan-skill implementation-plan` |
| **Cursor · OpenCode** | `npx skills add … -a cursor` or `-a opencode` |
| **No GitHub access** | [Install from the zip](#install-zip) |

Open your agent below for the full steps and the manual copy option.

<details>
<summary><b>Any agent: <code>npx skills</code></b></summary>

The [`skills`](https://github.com/vercel-labs/skills) CLI installs the skill for one or more
agents at once. It needs Node.js.

```bash
# Into the current project, for the agents you name
npx skills add lllmoseslll/claude-implementation-plan-skill -a codex -a antigravity

# For every project on your machine (user scope)
npx skills add lllmoseslll/claude-implementation-plan-skill -a codex -g

# See what it would install without installing
npx skills add lllmoseslll/claude-implementation-plan-skill -l
```

- **Agent names for `-a`:** `claude-code`, `codex`, `antigravity`, `gemini-cli`, `cursor`,
  `github-copilot`, `opencode`.
- **On Windows,** add `--copy` to copy the files instead of symlinking them.
- **Privacy:** the CLI sends the repo and skill name as anonymous usage stats. Set
  `DISABLE_TELEMETRY=1` to turn that off.

</details>

<a id="claude-code"></a>
<details>
<summary><b>Claude Code</b></summary>

**As a plugin (recommended),** inside Claude Code:

```
/plugin marketplace add lllmoseslll/claude-implementation-plan-skill
/plugin install implementation-plan@claude-implementation-plan-skill
```

To update later, run `/plugin marketplace update claude-implementation-plan-skill`.

**Or copy the folder by hand:**

```bash
git clone https://github.com/lllmoseslll/claude-implementation-plan-skill.git
mkdir -p ~/.claude/skills
cp -r claude-implementation-plan-skill/skills/implementation-plan ~/.claude/skills/
```

To use it in one project only, copy it into that project's `.claude/skills/` instead.

</details>

<details>
<summary><b>OpenAI Codex</b></summary>

```bash
npx skills add lllmoseslll/claude-implementation-plan-skill -a codex -g
```

**Or copy the folder by hand.** Codex reads `~/.agents/skills/` for all projects and
`.agents/skills/` inside a project.

```bash
git clone https://github.com/lllmoseslll/claude-implementation-plan-skill.git
mkdir -p ~/.agents/skills
cp -r claude-implementation-plan-skill/skills/implementation-plan ~/.agents/skills/
```

</details>

<details>
<summary><b>Google Antigravity</b></summary>

```bash
npx skills add lllmoseslll/claude-implementation-plan-skill -a antigravity -g
```

**Or copy the folder by hand.** Antigravity reads `~/.gemini/config/skills/` for all projects and
`.agents/skills/` inside a project. If Antigravity was already open, run `/skills reload`.

```bash
git clone https://github.com/lllmoseslll/claude-implementation-plan-skill.git
mkdir -p ~/.gemini/config/skills
cp -r claude-implementation-plan-skill/skills/implementation-plan ~/.gemini/config/skills/
```

</details>

<details>
<summary><b>Gemini CLI</b></summary>

```bash
gemini skills install https://github.com/lllmoseslll/claude-implementation-plan-skill.git \
  --path skills/implementation-plan --scope user
```

Or copy the folder into `~/.gemini/skills/` (all projects) or `.gemini/skills/` (one project).

</details>

<details>
<summary><b>GitHub Copilot</b></summary>

```bash
gh skill install lllmoseslll/claude-implementation-plan-skill implementation-plan --scope user
```

Or copy the folder into `~/.copilot/skills/` (all projects) or `.github/skills/` (one project).

</details>

<details>
<summary><b>Cursor and OpenCode</b></summary>

Use `npx skills add … -a cursor` or `-a opencode`, or copy the folder by hand:

| Agent | All projects | One project |
|---|---|---|
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |

</details>

> [!TIP]
> **Team on several agents?** Every agent above also reads `.agents/skills/` inside a project. Put
> the skill there once and commit it with the project:
>
> ```bash
> mkdir -p .agents/skills
> cp -r claude-implementation-plan-skill/skills/implementation-plan .agents/skills/
> ```

<a id="troubleshooting"></a>

### Install troubleshooting

Every install method above downloads from GitHub. The repo is public, so an install that fails
with a connection error means the computer can't reach github.com.

<details>
<summary><b><code>Failed to connect to github.com port 443</code> or <code>Could not connect to server</code></b></summary>

The network is blocking GitHub. To find out why:

1. Run `curl -I https://github.com`. If it hangs or times out, GitHub is blocked on this network.
2. On a work network with a proxy, point git at the proxy, then install again:
   `git config --global http.proxy http://<proxy-host>:<port>`
3. Pause a VPN or antivirus that scans web traffic, or try another network. A phone hotspot is
   the quickest test.

If GitHub stays blocked, [install from the zip](#install-zip).

</details>

<details>
<summary><b><code>Host key verification failed</code> (SSH)</b></summary>

Claude Code tries SSH when HTTPS fails, and this machine has never connected to GitHub over SSH.
Run `ssh -T git@github.com` once, check the fingerprint it shows against
[GitHub's published fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints),
and type `yes`. If HTTPS failed too, fix the connection first, since SSH goes to the same host.

</details>

<a id="install-zip"></a>
<details>
<summary><b>Install from the zip (no git or GitHub needed on this machine)</b></summary>

Every release has the skill as one zip:
[implementation-plan.zip](https://github.com/lllmoseslll/claude-implementation-plan-skill/releases/latest/download/implementation-plan.zip)
(latest version, or see [all releases](https://github.com/lllmoseslll/claude-implementation-plan-skill/releases)).
Download it on any machine that can reach GitHub, or ask someone to send it to you.

1. Unzip it. You get a folder named `implementation-plan` with `SKILL.md` inside.
2. Put that folder in your agent's skills folder (listed for each agent above). For Claude Code
   that is `~/.claude/skills/implementation-plan/`, which on Windows is
   `%USERPROFILE%\.claude\skills\implementation-plan\`.
3. Restart the agent.

A zip install does not update itself. To update, download the latest zip and replace the folder,
or switch to the plugin or `npx skills` once GitHub works.

</details>

<a id="use"></a>

## 🚀 Use

Ask your agent to plan a ticket, for example *"write an implementation plan for PROJ-123"*. It picks
the skill up from its description. You can also start it by name:

| Agent | Command |
|---|---|
| Claude Code | `/implementation-plan PROJ-123` |
| Codex | `$implementation-plan PROJ-123`, or pick it from `/skills` |
| Others | Ask for an implementation plan, or use the agent's skills menu |

<a id="customise"></a>

## 🎛 Customise

**Conventions.** The template assumes the conventions below. Change template §0 if your team's
differ, along with the places that repeat them (see the [FAQ](#faq)).

| | Convention |
|---|---|
| Branch | `feature/<TICKET-ID>-<lowercase-hyphen-description>`, from `origin/develop` |
| Commit | `<TICKET-ID> <Sentence case imperative description>`, under 72 characters, no trailing period |
| Shape | One ticket · one branch · one commit per step · one PR |

**Model roles.** The skill names four roles, not models, so it works in every agent:

| Role | Does | Claude Code | Codex | Antigravity | Any other agent |
|---|---|---|---|---|---|
| **Reviewer** | Plans, decides, reviews normal and risky steps | Latest Fable, else Opus | Strongest model, high reasoning | `pro` | Strongest model it offers |
| **Light reviewer** | Reviews mechanical steps | Latest Opus | Strongest model, medium reasoning | `pro` | The reviewer, or the next strongest |
| **Implementer** | Builds normal steps (standard effort) and risky ones (high) | Latest Sonnet, medium / high effort | A faster model at medium / high reasoning | `flash` | A cheaper capable model |
| **Light implementer** | Builds mechanical steps | Latest Haiku, high effort | The fastest model it offers | `flash` | Its cheapest capable model |

Every step in a plan is tagged `mechanical`, `normal` or `risky`, and the tag decides who builds it
and who reviews it:

| Step tag | Built by | Reviewed by |
|---|---|---|
| `mechanical`: the plan names every file and the exact change | Light implementer | Light reviewer |
| `normal`: needs reading the code to decide how | Implementer, standard effort | Reviewer |
| `risky`: money, permissions, migrations, security, production | Implementer, high effort | Reviewer + second opinion |

A build that fails moves up one level instead of being retried: a failed mechanical or normal step
is rebuilt by the implementer at high effort, and a mechanical step whose diff strays from the plan
goes to the reviewer. Cheap models do the work that needs no judgment, and the strongest model
still checks everything that does.

At the start of a plan the agent picks a real model for each role and records them in the plan's
§0. The rest of the plan uses the role names, so it stays correct if the models change; only the
Session log records which models actually ran each step. To choose your own models, name them in
your request or in your own or your project's `CLAUDE.md`, `AGENTS.md` or `GEMINI.md`; that wins
over the defaults. An agent with no subagents builds each step itself, then reviews it as the
reviewer before committing.

**Lessons.** The skill learns from the plans it finishes. When a plan's last step lands, the
reviewer reads its Session log and writes up to three lessons: a step type that was tagged wrong, a
kind of step the light implementer keeps failing, a Verify line that missed a real bug. General
lessons go in a user-level file (`~/.claude/implementation-plan/lessons.md`, or the equivalent for
your agent), and project-specific traps go in the project's `plans/lessons.md`. The planner reads
both before writing the next plan. The files are capped so they stay cheap to read, and a lesson
never changes the rules by itself: one seen three times is proposed to you as a rule to add. The
user-level file also keeps a Results table (first-pass rate per builder, escalations, takeovers),
so you can see whether the cheaper roles are paying off.

<a id="faq"></a>

## ❓ FAQ

<details>
<summary><b>Does it work without Claude?</b></summary>

Yes. It is a standard [Agent Skill](https://agentskills.io) (`SKILL.md`), so Codex, Antigravity,
Gemini CLI, Cursor, GitHub Copilot and OpenCode can all load it. The model roles adapt to the
agent you run it in.

</details>

<details>
<summary><b>Will it change my code or push anything?</b></summary>

No. The planning run reads your code and writes one Markdown file to your `plans/` repo (creating
that repo the first time; see the next question). It never creates the branch, commits or pushes;
those stay your call.

</details>

<details>
<summary><b>Where does the plan go? Will it end up in my product repo?</b></summary>

In a `plans/` folder that is its own private git repo. If the project has none, the skill creates
one at the project root and keeps it out of your product repo's git with `.git/info/exclude`, so
your `.gitignore` is not touched.

</details>

<details>
<summary><b>My team doesn't use Jira, <code>develop</code> or this commit format.</b></summary>

Change template §0 to match, and replace "Jira" and `develop` where the template repeats them
(its opening paragraph, §1's heading, §9 and the appendix). The skill already picks the integration branch from your
remote (`develop`, else the one your repo names). Ticket codes must look like `KEY-123`. For a different commit format, change §0.2 and the
example messages the template repeats (§0.4, §4, §7, §8, §9 and the appendix).

</details>

<details>
<summary><b>Is it free to use at work?</b></summary>

Yes. It is MIT licensed: use it, change it and share it, in personal or commercial projects.

</details>

## 🤝 Contributing

Ideas, bug reports and pull requests are welcome. [Open an issue](https://github.com/lllmoseslll/claude-implementation-plan-skill/issues)
to say what worked, what didn't, or which agent you'd like supported next.

<div align="center">

**If this saved you a bad plan, a ⭐ helps other people find it.**

</div>

## 🗂 Repository layout

```
.claude-plugin/
├── plugin.json          Claude Code plugin manifest
└── marketplace.json     lets this repo be added as a plugin marketplace
.github/workflows/
└── release.yml          publishes the release zip when a v* tag is pushed
skills/implementation-plan/
├── SKILL.md             the skill's instructions
├── template.md          the plan template; every ">" line is an authoring rule
└── lessons-template.md  the starting shape of a lessons file
```

## 📄 License

[MIT](LICENSE): free to use, change and share.
