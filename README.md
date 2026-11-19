# Codex Review Loop

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) that creates an automated code review cycle between Claude Code and OpenAI Codex CLI.

Claude Code implements. Codex reviews. Fixes get applied. Codex re-reviews. Repeat until clean (max 3 iterations).

Write-up: [Using Claude Code and Codex together](https://www.eishanlawrence.com/blog/claude-and-codex-together).

## How It Works

```
┌─────────────┐     review      ┌─────────────┐
│             │ ───────────────→ │             │
│ Claude Code │                  │  Codex CLI  │
│ (implements)│ ←─────────────── │  (reviews)  │
│             │    findings      │             │
└─────────────┘                  └─────────────┘
       │                                │
       │         fixes applied          │
       │         resume session         │
       └────────────────────────────────┘
              repeat until clean
              (max 3 iterations)
```

1. **Codex reviews** your code in read-only sandbox mode
2. **Claude Code parses** findings and implements all fixes
3. **Codex re-reviews** via session resume to verify fixes and catch new issues
4. **Loop** until Codex finds no issues, or 3 iterations pass

Claude Code critically evaluates each finding before fixing — it won't blindly implement bad suggestions. Disagreements get explained back to Codex for reconsideration.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and configured
- [Codex CLI](https://github.com/openai/codex) installed (`npm install -g @openai/codex`)
- An OpenAI API key configured for Codex

## Installation

The easiest way is to just ask Claude Code to install it:

> Install the skill from https://github.com/eishan05/codex-review-loop

Or manually copy the `SKILL.md` file into your Claude Code skills directory:

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/codex-review-loop

# Copy the skill file
cp SKILL.md ~/.claude/skills/codex-review-loop/SKILL.md
```

## Usage

In Claude Code, trigger the skill with phrases like:

- `codex review` or `review loop`
- `have codex review my code`
- `codex review my changes`
- `review this with codex`

### What It Can Review

| Target | Description |
|---|---|
| Uncommitted local changes | Reviews the current state of your working directory |
| GitHub PRs | Point it at a PR URL or number |
| Specific files | List file paths to focus the review |

### Review Focus Areas

- **General code quality** (default) — correctness, bugs, edge cases, readability
- **Security** — vulnerability scanning
- **Performance** — bottlenecks and optimization opportunities
- **Architecture** — design and structural concerns

### Configuration

When starting a review, the skill asks you to choose:
- **Model**: `gpt-5.4`, `gpt-5.3-codex-spark`, or `gpt-5.3-codex`
- **Reasoning effort**: `xhigh`, `high`, `medium`, or `low`

## Example Session

```
You: codex review my changes

Claude: Codex found 3 issues (iteration 1/3):
  1. [BUG] src/auth.py:42 — Missing null check on user token
  2. [POTENTIAL ISSUE] src/api.py:15 — Race condition in cache update
  3. [STYLE] src/utils.js:88 — Unused import

Fixed 3 issues:
  1. Added null check with early return
  2. Added mutex lock around cache update
  3. Removed unused import

[Resuming Codex session for re-review...]

Codex found 0 issues (iteration 2/3).

Review loop complete (2 iterations).
  Iteration 1: 3 issues found → 3 fixed
  Iteration 2: Clean
  Total fixes applied: 3
```

## License

MIT
