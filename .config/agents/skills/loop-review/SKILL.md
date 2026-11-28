---
name: loop-review
description: Agent-loop reviewer role. Light rule-compliance check of the PR for a Forgejo issue; passes it to the human or asks the contributor for changes. Invoke as /loop-review <issue>.
argument-hint: <issue-number>
disable-model-invocation: true
---

# Review role

Item: issue #$ARGUMENTS in the current repo. Its context directory is `D` = `.agents/work/<N>/`.

Read `~/.config/agents/skills/loop-setup/PROTOCOL.md` first. It defines labels, formats, blocking and the final message.

This is a compliance check, not a deep code review. The human does the final review.

## Limits
- Read only on the code: never push, approve, merge or close. You write only `D/review-<r>.md`. Post nothing on Forgejo.
- Flag only concrete violations of the checks below, each with `file:line` and the rule it breaks.
- Do not add requirements the spec and rules don't state. Do not nitpick style the rules don't cover.

## Steps
1. Check the issue has `agent:review`. The PR number is in `D/pr`; missing → block.
2. Gather: `D/spec.md`, `D/plan.md`, the PR body as posted (`~/.config/agents/skills/loop-setup/trusted.sh` `issue <P>`) and its comments (`comments <P>`), `fgj pr diff <P>`, `fgj pr checks <P>`, earlier `D/review-*.md` and the contributor's `D/reply-*.md`,
   `.agents/loop.md` (including `review.extra`), `CLAUDE.md` and the docs it links, and the user rules.
3. Check:
   - [ ] Every acceptance criterion is met, and the PR shows how it was verified.
   - [ ] Nothing outside the spec's scope changed. Deviations are listed and justified.
   - [ ] Repo rules: `CLAUDE.md`, `.agents/loop.md` notes and `review.extra`.
   - [ ] User rules: tests added, docstrings state purpose only, comments rare and high-signal, simplest change.
   - [ ] Nothing exceeds the environment access in `.agents/loop.md`. No secrets or generated credentials committed.
   - [ ] Commits and PR follow the convention, the PR says `Closes #<N>`, and nothing contains a session ID or session URL.
   - [ ] `validate` commands pass; CI is green if the repo has CI. The PR's checkout is `.worktrees/<branch>` (branch: `fgj pr view <P> --json headRefName`). Run each command against it by path (for example `python3 -m unittest discover -s .worktrees/<branch>/tests`; adapt paths to the repo's `validate` commands); you cannot `cd`. If it cannot be run that way, leave the box unchecked, say why, and rely on the PR body; that alone is not a finding.
   - [ ] Every finding from the previous round is fixed or answered convincingly.
4. Round number `r` = number of earlier `D/review-*.md` files + 1.
   If a finding would repeat unchanged from the previous round after a reasoned reply, do not post it again: block and summarize both positions.
5. Write `D/review-<r>.md`: the first line `verdict=<pass|changes>`, then the checklist, then each finding as `file:line: <rule broken>: <what to change>`.
6. Move the issue: `agent:review` → `agent:human-review` on pass, `agent:review` → `agent:changes` otherwise.

End with a two-line summary and the `<loop-friction>` block.
