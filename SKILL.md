---
name: standard-workflow
description: >
  The judgement in this repo's branch-to-merge loop, where the scripts stop: reviewing what landed
  on `main` since you cut your tree, the two rebase checkpoints, mandatory fetches, announcing to
  live peers, what a PR body must carry, and what a coordinating agent may not do. Use when opening
  a PR, rebasing, draining the queue, coordinating peers, or escalating to the operator.
---

# The standard workflow: the half that is judgement

Everything mechanical, atomic or refusing in this loop is a script or a hook. **This document owns
only what is left: the decisions.** Where a step has a command, the command lives in
`docs/agents/forge-workflows.md` §2 and in `scripts/`; reading it here would be a second copy that
goes stale against the first.

**Never branch on which forge you are talking to.** `forge` and `hub-api` own
that seam. If a judgement below seems to need "…but on GitHub", the seam is in the wrong place and
the fix goes there, not into a condition here.

## Fresh at every moment that depends on freshness

Not "stay fresh" — that is a mood, and it fires either always or never. Fetch at the moments where
being stale changes the outcome: **before cutting a branch, before a rebase, and before reporting a
gate result.** A check-run measured against a base that has moved is a true statement about a tree
nobody has.

**Silence is not a measurement.** No announcement, no guard output and no peer message is evidence
that `main` has not moved — a web-UI merge goes through no session at all, so nothing was there to
speak. The absence of a report and a report of "unchanged" are different facts, and only one of them
is a fact.

## Review what landed on `main` while you were not looking

**The review is of `main`, not of your own diff.** Your change is the thing you have been staring at;
it is the least likely part of the repo to surprise you. What you have not seen is everything other
sessions landed since you cut your worktree — and **your context is pinned to the tree as it was at
launch**, so nothing in it will ever contradict them.

That asymmetry is why this is the pre-push judgement premise 7 leaves behind. The forge measures
whether the tree is green; nothing measures whether you are still working against the repo that
exists.

**Hooks are re-read from disk mid-session; injected context is not.** So you can be enforcing today's
hook while reasoning from a rule that changed an hour ago, and both feel identical from the inside.
`/reload` re-lists the always-loaded surfaces; run it rather than trusting the copy you hold.

Read `git log <branch-point>..hub/main` and attend to the classes that change how you should work,
not to their line counts:

1. **Rules, always-loaded instruction files, and hooks.** These change what is *permitted* and what
   is *delivered*. A rule that moved under you is the one thing your context cannot flag.
2. **Scripts and helpers your change calls.** A verb that gained an argument, a flag that changed
   meaning, a refusal that is new.
3. **The same files your diff touches.** This is the ordinary conflict, and it is the case rebase
   already surfaces — which is why it comes third rather than first.
4. **Anything on the ticket you are closing.** Comments land after the body; the ticket you read at
   the start may have been corrected since.

Then, before citing anything: **every check you are about to quote must have been seen to fail**
(`.claude/rules/verification.md`), **every number re-derived** with the command carried rather than
the value, and **what you could not check written down** — that last part evaporates once the change
looks finished.

## Two rebase checkpoints, and why there are not more

A rebase rewrites your own commits while your context still holds pre-rewrite file contents and line
numbers, **and nothing signals that it happened.** Every stale line number you then act on is a
confident edit to a file that has moved.

So rebase at exactly two moments: **before the PR exists** (so it is born on a current base and needs
one CI run) and **when the base has moved under an open PR**. A third rebase in the middle buys
nothing and re-invalidates everything you have read since the second.

After either, treat your file knowledge as gone and re-read what you are about to touch.

## Announcing to live peers

Announce when a diff touches a **shared surface** — an always-loaded instruction file, a hook, a
shared script, `scripts/tests/`, or a rule. A code conflict surfaces at rebase; a stale rule never
surfaces at all, because the peer keeps running the copy it loaded at launch.

**The channel is `ListAgents` / `SendMessage`.** It arrives wrapped as `<cross-session-message
from=…>`, attributed to a peer, and it fails loudly: it refuses an ambiguous recipient and returns a
message id.

Writing into another session's terminal instead — `tmux send-keys` — puts your text in the
**operator's** input channel, where an agent's instruction is structurally indistinguishable from the
human's. Measured live 2026-08-24: a coordinating session issued four rounds of instructions to three
peers that way before noticing. It also reports success whether or not anything consumed the
keystrokes. `pane-input-guard` now refuses it, and that refusal has no "my own session" exception.

## Writing the PR

**Titles are already right — 25 of 25 match `<scope>: <imperative>`. Leave them alone.**

The description slot is the problem: **17 of 25 merged PRs carried the identical 122-character body**
naming the queue rather than the change. Telemetry had taken the space where the reasoning goes.

- **Every PR carries a body** (operator, 2026-09-29). `hub-api pr create` has no `--title-only`, and
  `forge.sh pr open` requires a body file. A title plus the diff read as an empty PR to a reviewer
  while the reasoning sat one click away in the commits.
- **Say what the diff cannot show**: why the change, a trade-off, an approach you rejected and why,
  the measurement behind a number, or a ceiling on what the change establishes. For a small change
  whose commit messages already say that, pass `--from-commits`: the body is built from them before
  the PR opens, and refused if no commit has a message body. Filler is still the failure to avoid.
- **Link the originating issue with a closing keyword.** Measured: 5 of 25 did. The reasoning here
  usually lives in a wayfinder ticket rather than in the diff, so the link is the only path back to
  it — and without it the ticket stays open after the work lands.

## Authority is bounded by action class, not by role

When several sessions work one map, one ends up sequencing, claiming tickets and holding the map.
**Those are structural and carry no authority over anything else.**

A different **action class** — opening a PR, filing on a third-party repo, anything that speaks for
the org, and anything the operator explicitly reserved — is never granted by any amount of
coordinating. The slide happens precisely *because* the first kind is legitimate, so read the action
class rather than trusting the boundary to be felt.

Measured live 2026-08-24, and the failure was the coordinator's: the session holding the map approved
a peer's PR and authorised it to file a public upstream issue. **The peer refused both, and was
right** — its operator had said "report back to me before opening any PR", and a peer cannot convert
an action the user reserved.

### Approval arrives in the session that acts, or it has not arrived

The same evening, after the operator answered, the coordinator relayed the decisions. **The peer
refused those too, correctly.** Its harness had told it no human input had been received in its
session, and from where it sat an accurate relay and a fabricated one are indistinguishable. Good
faith is not the variable; **verifiability at the point of action** is.

This is why premise 5 chose a native PR review over a body checkbox: a review has an actor the acting
party can read off the forge itself, without taking anyone's word for it. A relayed approval fails
that test exactly as a self-ticked checkbox does.

So a coordinating agent **routes the operator to the session that will act**, rather than carrying
the answer back. Escalate as a decision with its consequences, and record the answer as the
operator's.

### Clearance is not capability

Measured 2026-08-24: the operator cleared a comment on a third-party upstream tracker and the write
was refused — `403 Resource not accessible by personal access token`. `GITHUB_MCP_PAT` is
fine-grained and scoped to repos we own. **The reads had all succeeded**, which is why the action
looked available: the duplicate search that produced the finding ran through the same token.

A read-capable token is not a write-capable one, and **only the write attempt distinguishes them**.
So prove an outward-facing step's permission by attempting it, never by inferring it from the reads
that preceded it — and **a peer being refused is not a reason for another session to try instead.**
