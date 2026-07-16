# Security Diff Review

> Threat-focused review of security-sensitive changes.

## INIT PROMPT

Copy this prompt into any agentic LLM session that has filesystem access to this repository:

```text
Install the "security-diff-review" skill from this repository for the agent environment in which you are running.

Read this README and plugins/security-diff-review/skills/security-diff-review/SKILL.md first. Treat plugins/security-diff-review/skills/security-diff-review as the canonical skill directory. Detect whether the current environment is Claude Code, Codex, or another agent that supports directory-based skills. Prefer the environment's native plugin or marketplace installation command when available. Otherwise, copy or symlink the canonical skill directory into the documented user skill directory, such as ~/.claude/skills/security-diff-review for Claude Code or ~/.codex/skills/security-diff-review for Codex.

Before making changes, inspect existing installations and preserve user-owned files. Do not overwrite an existing skill without explicit approval. Do not install unrelated components, commit, push, publish, or edit the skill's behavior. After installation, verify that the installed SKILL.md is readable, that its frontmatter name is "security-diff-review", and that the agent can discover the skill. Report the exact installation method and destination path. If this environment cannot install directory-based skills, explain the exact limitation and stop.
```

## What it does

Security Diff Review traces changed trust boundaries and reports concrete, exploitable regressions in authentication, authorization, input handling, secrets, cryptography, infrastructure permissions, and related controls.

## Why it exists

Checklist-only security reviews produce noise. Useful findings need an attacker-controlled input, a reachable operation, a missing control, and a credible impact.

## Capabilities

- Maps identities, roles, assets, trust boundaries, and sensitive data.
- Reads callers and middleware when security depends on surrounding code.
- Prioritizes auth, authorization, injection, file access, SSRF, crypto, permissions, and secret exposure.
- Validates an exploit path and existing mitigations.
- Assigns severity from exploitability and impact.
- Reports a smallest effective fix and proof test.

## What it is not

- An automated penetration test.
- Permission to exploit a live system.
- A secret-dumping scanner.
- A replacement for project-specific threat models or professional review.
- Affiliated with, or a replacement for, the `/security-review` command built into Claude Code.

## Workflow

1. Establish scope and trust boundaries.
2. Trace untrusted input to security-sensitive operations.
3. Investigate high-impact vulnerability classes.
4. Validate exploitability and existing controls.
5. Report findings first with confidence and verification guidance.
6. State reviewed and unreviewed boundaries even when no findings exist.

## Safety model

The skill is read-only and never reproduces secret values. Live exploitation or state-changing tests require separate, explicit authorization.

## Repository layout

```text
.
├── .agents/plugins/marketplace.json       # Codex marketplace
├── .claude-plugin/marketplace.json        # Claude Code marketplace
├── plugins/security-diff-review/
│   ├── .codex-plugin/plugin.json          # Codex plugin
│   ├── .claude-plugin/plugin.json         # Claude Code plugin
│   └── skills/security-diff-review/
│       ├── SKILL.md                       # shared behavior
│       ├── agents/openai.yaml              # Codex UI metadata
│       ├── evals/evals.json
│       └── assets/                         # when bundled
├── AGENTS.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
└── LICENSE
```

The behavioral source of truth is [SKILL.md](plugins/security-diff-review/skills/security-diff-review/SKILL.md). Both Claude Code and Codex load this same file. Codex-specific UI metadata lives in [openai.yaml](plugins/security-diff-review/skills/security-diff-review/agents/openai.yaml).

## Bundled resources

- `evals/evals.json` - tenant isolation, OAuth, and proportional no-finding scenarios.

## Local installation in Codex

From this repository:

```bash
codex plugin marketplace add .
codex plugin add security-diff-review@security-diff-review
```

To remove it later:

```bash
codex plugin remove security-diff-review
codex plugin marketplace remove security-diff-review
```

## Local installation in Claude Code

From this repository:

```bash
claude plugin marketplace add .
claude plugin install security-diff-review@security-diff-review
```

To remove it later:

```bash
claude plugin uninstall security-diff-review@security-diff-review
claude plugin marketplace remove security-diff-review
```

Both local marketplace flows use the same canonical `SKILL.md` and do not require a GitHub remote.

## Installation from GitHub

Codex:

```bash
codex plugin marketplace add enzovalley9/security-diff-review --ref main
codex plugin add security-diff-review@security-diff-review
```

Claude Code:

```bash
claude plugin marketplace add enzovalley9/security-diff-review
claude plugin install security-diff-review@security-diff-review
```

Public repository: <https://github.com/enzovalley9/security-diff-review>

## Manual skill installation

Directory-based agents can use the skill without a marketplace. From the repository root, link it into one or both supported user directories:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
ln -s "$(pwd)/plugins/security-diff-review/skills/security-diff-review" ~/.codex/skills/security-diff-review
ln -s "$(pwd)/plugins/security-diff-review/skills/security-diff-review" ~/.claude/skills/security-diff-review
```

Install only the path needed by the target agent. Use a copy instead of a symlink if the environment cannot follow links, and inspect any existing destination before replacing it.

## Evaluation

Initial review prompts live in [evals/evals.json](plugins/security-diff-review/skills/security-diff-review/evals/evals.json). They cover intended triggers, important safety boundaries, and at least one near-miss or proportionality case.

The eval prompts are included for maintainer review. They have not yet been benchmarked against a baseline, so this draft does not claim an eval score.

## Automated validation

Run the same structural checks used by CI:

```bash
bash scripts/validate.sh
```

The included GitHub Actions workflow validates the Codex and Claude Code marketplace and plugin manifests, shared skill frontmatter, Codex UI metadata, and eval structure, then runs a secret scan.

## Contributing

Before publication or a pull request:

1. Keep examples fictional and organization-neutral.
2. Validate the marketplace JSON and plugin manifest with `jq`.
3. Parse the `SKILL.md` YAML frontmatter.
4. Search for credentials, personal data, private paths, and internal identifiers.
5. Run or review the bundled eval scenarios.
6. Record behavior changes in `CHANGELOG.md`.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
