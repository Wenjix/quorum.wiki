Quorum turns the comments that several AI code reviewers leave on one pull request into a single triage: one comment on the PR that a human can read in a glance and an agent can act on.

## What it does

Several bots review the same PR (Cursor Bugbot, Devin Review, Greptile, Copilot, CodeRabbit). Quorum:

1. **Fetches** their line-anchored comments and drops anything not posted by a Bot-type account.
2. **Clusters** comments that describe the same defect (the model matches; it never judges validity).
3. **Scores** each cluster in code: how many distinct reviewers raised it (the quorum), and from that its **lane**. Two or more reviewers → `agreed`. One reviewer → `solo`.
4. **Triages** each lane with read-only subagents. An `agreed` cluster is presumed real, so it is escalated: find the missing invariant, sweep the repository for sibling sites, write a fix brief naming the one place that fixes them all. A `solo` cluster is proved or killed with evidence.
5. **Keeps one comment** on the PR, updated in place through the plan, validated and fixed states. On top, a human brief with a merge gate line instead of a confidence score. Below, collapsed, an agent layer: the triage protocol and the `quorum/triage@1` JSON.

Every write to that comment goes through one script, `scripts/quorum_ledger.py`, so the comment is always a faithful rendering of its embedded JSON.

## The merge gate

Only critical and major clusters are gate-relevant.

| Gate line | When |
| --- | --- |
| ⏳ Triage pending | Lanes are posted; nothing disposed yet. |
| 🛑 Blocked by N issue(s) | A gate-relevant cluster is unreviewed, or valid without a fixing commit. |
| ✅ Merge gate clear | Every gate-relevant cluster is fixed, dismissed with evidence, or deferred by the owner. |

Dispositions survive pushes and re-clustering (they are matched by review-comment id), and a disposition's own fix commit never marks it stale.

## Install the skill

```bash
mkdir -p .claude/skills && unzip quorum.skill -d .claude/skills   # Claude Code
mkdir -p .cursor/skills && unzip quorum.skill -d .cursor/skills   # Cursor
```

Then, in an agent session on a PR branch: *Use Quorum to triage the bot reviews on this PR.* The full flow is in [SKILL.md](https://github.com/Wenjix/quorum/blob/main/SKILL.md).

Requirements: `gh` (authenticated), `jq`, Python 3.9 or newer. The Node CLI (`quorum synthesize`, `quorum priors`, the optional cloud runner) needs Node 22.13 or newer.

## Agents without the skill

The comment's agent layer carries the protocol and names where to get the scripts:

```bash
mkdir -p quorum && gh api repos/Wenjix/quorum/tarball/v0.3.0 > quorum.tgz \
  && tar -xzf quorum.tgz -C quorum --strip-components=1
python3 quorum/scripts/quorum_ledger.py show OWNER/REPO PR
```

Only comments written by the authenticated account or by a repository owner, member or collaborator are trusted as the ledger, so an outside commenter cannot plant dispositions.

## Priors

`quorum priors OWNER/REPO` reads the ledgers on a repository's past PRs and computes each reviewer's precision there. A fresh priors file is embedded in the next plan as a prior for the solo lane, never as a verdict.

## Read more

- [README](https://github.com/Wenjix/quorum#readme): install, CLI, outputs, safety defaults
- [SKILL.md](https://github.com/Wenjix/quorum/blob/main/SKILL.md): the skill's step-by-step flow
- [Triage protocol](https://github.com/Wenjix/quorum/blob/main/references/triage-protocol.md): what each lane means, as embedded in every comment
- [Design: Quorum as triage director](https://github.com/Wenjix/quorum/blob/main/docs/superpowers/specs/2026-10-28-quorum-triage-director-design.md): intent, evidence from real sessions, goals and anti-goals, decision log
- [Dependency notes](https://github.com/Wenjix/quorum/blob/main/docs/dependencies.md)

## Status

Version 0.3.0 (tag `v0.3.0`). Built for dogfooding; not a hosted GitHub App. The cloud exploration runner (Cursor Cloud or Anthropic backends) still posts its own comment until its results are recorded in the ledger. Planned next: ledger write-back for the runner, trusted logins for GitHub App and Actions tokens, reading owner replies in bot threads into dispositions, counting silent reviewers in the denominator.