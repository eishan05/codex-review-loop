---
name: codex-review-loop
description: Automated code review cycle between Claude Code and Codex. Use when the user wants Codex to review code that Claude (or the user) implemented — whether uncommitted local changes, a GitHub PR, or specific files. Triggers on phrases like "codex review", "review loop", "have codex review my code", "codex review my changes", "review this with codex", "code review cycle", or any request to use Codex as a reviewer for code changes. Also use when the user says "review loop" or "review cycle" in a context where Codex has been used before. Do NOT use for one-off Codex tasks like "run codex to refactor X" — that's the codex skill.
---

# Codex Review Loop

An automated review cycle: Claude Code implements fixes, Codex reviews, repeat until clean (max 3 iterations).

## How It Works

This skill orchestrates a back-and-forth between you (Claude Code, the implementer) and Codex (the reviewer). The loop runs like this:

1. Codex reviews the code in read-only mode
2. You parse findings and implement all fixes
3. You resume the same Codex session for re-review
4. Repeat until Codex finds no new issues, or 3 iterations pass

The user stays in the loop — they see findings and fixes at each step — but you auto-fix without waiting for per-item approval, because the goal is speed. The user can always interrupt if they disagree with a fix direction.

## Starting the Loop

### Step 1: Determine What to Review

Ask the user (via `AskUserQuestion`) what Codex should review. Common targets:

| Target | How to point Codex at it |
|---|---|
| Uncommitted local changes | Use the working directory — Codex sees the current file state. Mention in the prompt that the focus is on recent/uncommitted changes. |
| A GitHub PR | Include the PR URL or number in the prompt. Codex can read PR diffs. |
| Specific files | List the file paths in the prompt. |

If the context makes the target obvious (e.g., the user just finished implementing something and says "have codex review"), skip asking — use uncommitted local changes in the current directory.

### Step 2: Model and Effort

Ask the user which model (`gpt-5.4`, `gpt-5.3-codex-spark`, or `gpt-5.3-codex`) and reasoning effort (`xhigh`, `high`, `medium`, or `low`) to use — in a single `AskUserQuestion` with two questions. These are used for the initial review; all subsequent resume calls inherit them automatically.

### Step 3: Optional Review Focus

If the user hasn't specified what to focus on, you can optionally ask. Common focuses:
- General code quality (default — covers correctness, bugs, edge cases, readability)
- Security-focused review
- Performance-focused review
- Architecture / design review

If the user doesn't specify, default to a general review. Don't over-ask — if the user said "review my code" with no qualifiers, just run a general review.

## Running the Loop

### Iteration 1: Initial Review

Run Codex in read-only sandbox mode. Craft a review prompt that:
- Clearly states this is a code review
- Points at the target (directory, files, PR)
- Specifies the focus area (if any)
- Asks Codex to list findings as numbered items with file paths and line references
- Asks Codex to categorize severity (bug, potential issue, style/readability, suggestion)

**Example initial prompt:**
```
Review the code changes in this directory for bugs, correctness issues, edge cases, and code quality problems. List each finding as a numbered item with:
- The file path and line number(s)
- Severity: [BUG] [POTENTIAL ISSUE] [STYLE] [SUGGESTION]
- A clear description of the problem
- A recommended fix

Focus on substantive issues — skip trivial formatting nits unless they hurt readability. Be thorough.
```

**Command:**
```bash
codex exec --skip-git-repo-check -m <MODEL> --config model_reasoning_effort="<EFFORT>" --sandbox read-only "<review prompt>" 2>/dev/null
```

If reviewing a different directory than the current one, add `-C <DIR>`.

### Parse Findings

After Codex returns, extract the numbered findings from its output. Present them to the user as a summary:

```
Codex found N issues (iteration 1/3):

1. [BUG] path/to/file.py:42 — Description...
2. [POTENTIAL ISSUE] path/to/other.py:15 — Description...
3. [STYLE] path/to/thing.js:88 — Description...
```

If Codex found **no issues**, the loop is done. Report success and stop.

### Critical Evaluation Before Fixing

Before implementing fixes, quickly evaluate each finding. Codex can be wrong — it's a colleague, not an authority. If you believe a finding is incorrect:

1. Note your disagreement in the summary shown to the user
2. Skip that fix (don't implement something you believe is wrong)
3. In the next Codex resume, explain why you disagree so Codex can reconsider

This prevents blindly implementing bad suggestions.

### Implement Fixes

For each valid finding, implement the fix directly. Use your normal editing tools (Read, Edit, Write). Work through findings systematically — one at a time, file by file. After all fixes are applied, briefly summarize what you changed:

```
Fixed N issues:
1. [BUG] path/to/file.py:42 — Fixed by doing X
2. [POTENTIAL ISSUE] path/to/other.py:15 — Fixed by doing Y
3. [STYLE] path/to/thing.js:88 — Skipped (disagree — reason)
```

### Iteration 2+: Resume and Re-review

Resume the same Codex session. The resume prompt should:
- Summarize what was fixed (and what was skipped, with reasons)
- Ask Codex to verify the fixes are correct
- Ask Codex to check if the fixes introduced any new issues
- Ask for any remaining findings in the same numbered format

**Resume command:**
```bash
echo "<resume prompt>" | codex exec --skip-git-repo-check resume --last 2>/dev/null
```

**Example resume prompt:**
```
This is Claude (the implementing agent) following up. I've addressed your review findings:

1. [BUG] path/to/file.py:42 — Fixed: <what you did>
2. [POTENTIAL ISSUE] path/to/other.py:15 — Fixed: <what you did>
3. [STYLE] path/to/thing.js:88 — Skipped: I disagree because <reason>

Please:
1. Verify the fixes are correct and don't introduce new problems
2. Reconsider any findings I pushed back on — if you still think they're issues, explain why
3. Report any NEW issues you find, in the same numbered format with severity tags
4. If everything looks good, say "No issues found."
```

Parse the response the same way. If new findings → fix and iterate. If clean → done.

### Convergence and the 3-Iteration Cap

The loop runs for a maximum of **3 iterations**. This prevents:
- Infinite cycles where Codex keeps finding new things from the fixes themselves
- Diminishing returns where findings become increasingly trivial
- Cases where Claude and Codex disagree and keep going back and forth

**If the cap is reached and Codex still has findings**, present the remaining issues to the user:

```
Reached the 3-iteration cap. Codex still reports these issues:

1. [SUGGESTION] path/to/file.py:10 — Description...

These may be low-priority or debatable. Would you like me to address them, or are we good?
```

Use `AskUserQuestion` to let the user decide whether to continue or stop.

## After the Loop

When the loop completes (either clean or capped), give the user a final summary:

```
Review loop complete (N iterations).

Iteration 1: Codex found X issues → fixed Y, skipped Z
Iteration 2: Codex found X issues → fixed Y
Iteration 3: Clean / Still N remaining

Total fixes applied: N
```

Remind the user: "You can resume the Codex session with `codex resume` if you want to discuss any findings further."

## Edge Cases

**Codex returns vague or unactionable feedback**: Ask it to be more specific via resume. Example: "Finding #3 is unclear — can you point to the specific line and explain what the expected vs actual behavior would be?"

**Codex suggests a fix you strongly disagree with**: Don't implement it. Explain your reasoning in the resume prompt. If Codex insists across iterations, flag it to the user as a point of disagreement and let them decide.

**Codex times out or errors**: Report the error and ask the user whether to retry or stop. Don't retry automatically — the same command will likely fail again.

**User interrupts mid-loop**: That's fine. The Codex session persists and can be resumed. The user can say "continue the review loop" to pick up where they left off.
