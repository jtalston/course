# Lesson plan: Git operations (intermediate, practitioner + leader)

12 lessons in three arcs of four. Each lesson has a script of about 2 minutes (about 1:45 at 1.25x), a card, one thing to try and one rule to keep.
Sources: 40 pages, 229 cited notes, 44 themes (research/agreement-map.md). "N of M" means that N of the M pages that covered that ground teach the idea.

**Order:** value per minute, from learning to application. Arc 1 gives skills that you can use on the same day. Arc 2 makes your own work faster to review. Arc 3 is the team operating model, where a leader's decisions have the largest effect.

**Style:** ASD-STE100 writing rules for scripts and cards (references/ste100.md). Audio plays at 1.25x. Each Try it applies to real work, except lesson 1, which uses a scratch repository for safety.

---

## Arc 1. Use it today
*Why this arc:* the fastest return. A safety net and a better configuration change your daily work in the first hour.
*Finish:* you can recover committed work, your Git configuration prevents common mistakes, you never use a plain force push, and you can work on two branches at the same time.

### 1. Reflog Recovery
- **Agree:** 4 of 7 (TH03) on reflog recovery; 4 of 7 (TH05) on its limits. 2 of the 4 supporting pages are vendor tutorials; Pro Git supports the method.
- **Idea:** a branch is a pointer, so a reset, a bad rebase or a deleted branch leaves the commit in the repository. `git reflog` shows each position of HEAD, so you can find the commit and recover it.
- **Why it matters:** fear of lost work keeps people away from rebase and reset.
- **Story:** typed `HEAD~2` instead of `HEAD~1`, and three hours of work went out of `git log` (https://blog.openreplay.com/recover-lost-commits-git-reflog/). A rebase removed two commits; the reflog brought them back (https://www.thisdot.co/blog/git-reflog-a-guide-to-recovering-lost-commits).
- **Limits:** local to your clone; entries expire (90 days, 30 for unreachable); no protection for uncommitted work.
- **Disagree (method):** This Dot moves the real branch with `reset --hard`; OpenReplay and Graphite recover onto a new branch first.
- **Try it:** Quick Win · 10 min. Scratch repository: delete a branch with two commits, then recover it with the reflog.
- **Rule to keep:** when I lose work, I run `git reflog` first, and I recover onto a new branch.

### 2. Safe Defaults
- **Agree:** 3 of 6 (TH08) rerere; 2 of 6 (TH07) zdiff3; 3 of 7 (TH13) autosquash default; 2 of 7 (TH11) `push.autoSetupRemote`. Most settings rest on one page (jvns), with Pro Git for rerere. Thin but consistent; no source argues against them.
- **Idea:** five minutes of global configuration removes common mistakes. zdiff3 shows the common ancestor in a conflict. rerere replays a resolution you made before. `rebase.autoSquash` prepares lesson 7. `push.autoSetupRemote` and `fetch.prune` make push and fetch predictable.
- **Why it matters:** the highest value per minute in the course. You set it once and it helps every day.
- **Story:** the `input.split` conflict that looks impossible until the ancestor shows that the correct result keeps both changes (https://jvns.ca/blog/2024/02/16/popular-git-config-options/). Julia Evans collected about 600 options and adopted only three, so add a few at a time (same page). A clean text merge can still break the system, so build and test after each merge (TH09, 3 of 7; https://martinfowler.com/articles/branching-patterns.html).
- **Disagree:** for `git pull`, jvns sets neither `pull.ff only` nor `pull.rebase true` (TH10, 1 of 7), so the lesson leaves pull behavior as your choice.
- **Try it:** Admin · 5 min. Run five `git config --global` lines, then check them with `git config --global --list`.
- **Rule to keep:** my Git configuration prevents mistakes before I make them.

### 3. Lease, Not Force
- **Agree:** 4 of 7 (TH15) rewrite only unshared history; 3 of 7 (TH14) `--force-with-lease`.
- **Idea:** change history freely while only you have it. When you must replace a pushed branch that is yours, use `--force-with-lease`. It stops the push if the remote changed since your last fetch.
- **Why it matters:** a plain force push can silently delete the commits of a teammate.
- **Story:** Mr. Red and Mr. Green. The lease stops Red from deleting Green's commit, but a `git fetch` before the push lets the overwrite through (https://andreynautilus.github.io/posts/2024-05-16-git-force-vs-force-with-lease).
- **Disagree:** GitButler and DeployHQ force push feature branches as a normal workflow. No source defines exactly when a branch is "shared" (split 8).
- **Try it:** Admin · 3 min. Add the alias `pushf` for `push --force-with-lease` and stop using `--force`.
- **Rule to keep:** pushed to a shared branch means final; my own branch gets a lease, never a plain force.

### 4. Two Worktrees
- **Agree:** 3 of 3 (TH16, TH17). How-to blogs only; few pages but unanimous.
- **Idea:** `git worktree add` checks out a second branch in a sibling folder from the same repository. No stash and no second clone.
- **Why it matters:** an interruption, a review or a hotfix does not destroy your current context.
- **Story:** CI cycles of one hour made Andrew Lock stash and switch every hour, until the CI branch got its own folder (https://andrewlock.net/working-on-two-git-branches-at-once-with-git-worktree). A payment hotfix from a separate worktree (https://linuxize.com/post/git-worktree/).
- **Try it:** Quick Win · 5 min. Add a worktree for a branch that you must review, examine it, then remove it.
- **Rule to keep:** an interruption gets its own worktree, not a stash.

---

## Arc 2. Clean work, fast review
*Why this arc:* reviewers, blame and bisect read your history later. A small habit now saves hours later.
*Finish:* your next PR has commits that a reviewer can read one at a time, and you can find the first bad commit with one command.

### 5. One Change Commits
- **Agree:** 5 of 16 (TH18) one logical change per commit; 4 of 4 (TH19) `git add -p`.
- **Idea:** one logical change per commit. Tests and cleanup go in their own commits. `git add -p` stages part of a file, so mixed work still divides cleanly.
- **Story:** a developer said "no one cares about history", then searched it during a screenshare (https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp).
- **Disagree:** GitButler: on GitHub teams, the branch is the unit, so each commit matters less.
- **Try it:** Quick Win · 10 min. On your next mixed change, stage with `git add -p` and make two commits.
- **Rule to keep:** if the message needs "and", it is two commits.

### 6. Messages Say Why
- **Agree:** 8 of 16 (TH20). No disagreement found.
- **Idea:** the diff shows what changed. The message says why: the problem, the approach and its limits. Use a short imperative subject.
- **Story:** Google's list of bad descriptions: "Fix bug", "Phase 1.", "kill weird URLs." (https://google.github.io/eng-practices/review/developer/cl-descriptions.html).
- **Try it:** Quick Win · 5 min. Write your next commit message with three lines: problem, approach, what is left.
- **Rule to keep:** my commit message explains why, because the diff already shows what.

### 7. Fixup Autosquash
- **Agree:** 7 of 13 (TH22). No disagreement on the method.
- **Idea:** `git commit --fixup <sha>` records a fix for an older commit. `git rebase -i --autosquash` puts it into that commit. With lesson 2's setting, a plain `git rebase -i` does it.
- **Story:** a seven-commit branch of "fix linting" noise becomes three useful commits (https://dev.to/koffeinfrei/the-git-fixup-workflow-386d).
- **Disagree:** Tim Abell prefers to divide commits as you go; complementary, not opposed.
- **Try it:** Deep Focus · 10 min. Before your next push, change one "fix typo" commit into a fixup and autosquash it.
- **Rule to keep:** temporary commits go into their real commits before anyone sees the branch.

### 8. Bisect Run
- **Agree:** 3 of 6 (TH29) `git bisect run`; 2 of 6 (TH28) the basic search; 2 of 6 (TH30) verify the result. 2 of 3 automation pages are vendor tutorials; the Git paper is the primary source.
- **Idea:** mark one good and one bad commit, and Git does a binary search. Give it a test script, and `git bisect run` finds the first bad commit with no more input. Exit 0 is good, 125 is skip, 1 to 127 is bad.
- **Story:** Ingo Molnar: from days of manual search to 20 to 30 minutes. Andreas Ericsson's team: report-to-fix time from 142.6 to 16.2 hours (their claim) (https://git-scm.com/docs/git-bisect-lk2009.html). 214 revisions in about 8 steps (https://stackharbor.com/en/knowledge-base/git-bisect-find-regression/).
- **Try it:** Deep Focus · 15 min. On the next regression, write a check script and run `git bisect run`.
- **Rule to keep:** when something worked before, I bisect before I guess.

---

## Arc 3. The team operating model
*Why this arc:* at team scale, the largest Git improvements are leadership decisions, not commands.
*Finish:* you can name your team's branching model, review policy and their weak point, and propose one change.

### 9. Release Model First
- **Agree:** 5 of 11 (TH32); 3 of 11 (TH34) on the "stuck in the middle" trap.
- **Idea:** the release model selects the branching model. One production version: trunk-based or GitHub Flow. Several supported versions or gated releases: release branches or Git Flow.
- **Story:** Git Flow's author, ten years later, tells web teams to use GitHub Flow (https://nvie.com/posts/a-successful-git-branching-model/). The "nominally Gitflow" team with branches of several weeks and no CI (https://www.deployhq.com/blog/trunk-based-development-vs-gitflow).
- **Disagree:** DORA sets three or fewer active branches for everyone; Flagsmith and nvie keep release branches for versioned products.
- **Try it:** People · 10 min. Write two lines: how many versions you support, and how often you release. Compare with your branching model.
- **Rule to keep:** the release model selects the branching model, not habit.

### 10. Integrate Daily
- **Agree:** 5 of 11 (TH35); 4 of 12 (TH36) on feature flags.
- **Idea:** merge into mainline at least daily. Long-lived branches are the problem, not branches. Put unfinished work behind a flag so it can merge before it is complete.
- **Story:** teams with releases every six months brought sleeping bags to work (https://jimmybogard.com/trunk-based-development-or-pull-requests-why-not-both/). Build the smoker question logic first, and add it to the form on the last day (https://martinfowler.com/articles/branching-patterns.html).
- **Disagree:** Tim Abell calls daily-merge rules "mostly wrong" and says flags do not replace branches. Flagsmith and DeployHQ, which argue for flags, sell tools.
- **Try it:** Admin · 5 min. Count the open branches older than three days. That is your inventory.
- **Rule to keep:** no work of mine stays unmerged for more than two days.

### 11. Small And Owned
- **Agree:** 9 of 17 (TH38) small changes; 5 of 12 (TH39) a named owner for the review queue.
- **Idea:** about 100 to 200 lines with tests is a good change size. Large changes get skimmed. Small size alone does not stop delay: the review queue needs an owner.
- **Story:** in 91,444 PRs, changes over 1000 lines waited about 39 days at p95, and even changes under 50 lines waited about 15 days when nobody owned the queue (their claim; vendor data) (https://kodus.io/en/small-pull-requests-are-a-risk-control-p95-shows-why/).
- **Disagree:** Sourcery's data: PR size barely changes review time (vendor).
- **Try it:** People · 10 min. Name this week's review owner, and agree a same-day first response.
- **Rule to keep:** I keep changes small, and the review queue has a named owner.

### 12. Review By Risk
- **Agree:** 4 of 12 (TH41) Ship/Show/Ask, against 6 of 13 (TH42) who keep required review but make it fast. This is a split, taught as a decision. Automation: 5 of 7 (TH44). CODEOWNERS and rulesets: 2 of 6 (TH43), vendors only.
- **Idea:** match review to risk. Ship: merge now. Show: merge, then ask for comments. Ask: wait for review. Let CI, linters and branch protection do the routine checks. Require approval on sensitive paths.
- **Story:** Kief Morris: imposing pull requests on your own team is like airport security to enter your own home (https://martinfowler.com/articles/branching-patterns.html). Every SQL change needs the data platform team (https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/).
- **Try it:** People · 15 min. Sort your last 10 merged PRs into Ship, Show or Ask. Count how many needed to wait.
- **Rule to keep:** review effort follows risk; automation does the routine checks.

---

## Splits (decisions, not lessons)
1. **Rewrite during review or not.** Atlassian: add rework commits. GitButler: fold feedback in and force push. thoughtbot: squash after review. *Decide by:* has anyone else fetched the branch?
2. **Merge commits or linear history.** Atlassian, nvie, Abell: merge commits and `--first-parent`. jdriven, tempertemper, the bisect paper: rebase. *Decide by:* do you revert whole features more, or bisect to single commits more?
3. **Daily trunk integration or coherent feature branches.** DORA, Fowler: hours to a day. Abell: mostly wrong. *Decide by:* measure branch age and merge pain first.
4. **Do feature flags replace branches.** Flagsmith, DeployHQ (both sell tools): yes. Abell: no. *Decide by:* flags for release control, branches for review.
5. **Required review or Ship/Show/Ask.** Fowler: approval not required. DORA: keep it, make it synchronous. GitHub, Atlassian: enforce it. *Decide by:* regulation and trust; require review on risky paths, not everywhere.
6. **Does small size fix slow review.** Google, DeployHQ: yes. Kodus, Sourcery (review vendors): ownership matters more. *Decide by:* small for quality, an owner for speed.
7. **Release branches by default.** nvie, Flagsmith: yes. Fowler, DORA: not for one production version.
8. **When a branch counts as shared.** Pro Git: pushed means final. Others force push feature branches. No source sets the line; a team agreement must.

## Coverage gaps
- No source covers: `--force-if-includes`; `git revert` (and `-m 1` for merges); recovery of a dropped stash; `restore` and `switch`; merge queues, required status checks in practice, signed commits; squash vs rebase vs merge buttons as a policy; AI coding agents and review load.
- Thin: worktrees (3 pages), configuration (mostly one page), CODEOWNERS and rulesets (vendors only), `git add -p` (no walk-through of its prompts).

## Delivery
12 MP3s at 1.25x plus cards; `apply-checklist.md`, every Try it in order as one runbook; `playbook.md` with the 12 rules and an effort ledger; one combined cards file. Text is committed to git; MP3s and zips are sent in chat.
