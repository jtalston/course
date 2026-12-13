# Agreement map: Git operations for intermediate practitioners and tech leaders

Built from 229 notes on 40 pages (research/notes/a.md to e.md), clustered against research/topics.md. Agreement is counted in distinct pages: M is every page with a note on the theme's main sub-topic (including `Also:` lines), plus any supporting page from another sub-topic; N is the pages that support the theme. A theme with M under 3 is marked thin evidence.

Pages per sub-topic: T01 8, T02 16, T03 3, T04 13, T05 10, T06 7, T07 7, T08 6, T09 3, T10 6, T11 7, T12 11, T13 11, T14 17, T15 12, T16 6.

## TH01 Picture Git as three trees (HEAD, index, working directory) and read `reset` as moving them in a fixed order
- Sub-topic: T01
- Agree: 2 of 8. Notes: d:N1, d:N2, d:N3, d:N4, d:N6, d:N9, a:N1. Urls: https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified https://blog.gitbutler.com/git-autosquash
- Disagree: none found
- Level: foundation
- Best story: none
- Vendor bias: 1 of 2 supporting pages are vendors: GitButler (Git client maker; no pitch beyond footer).

## TH02 Check whether a command is working-directory safe before running it; `reset --hard` is where Git really destroys data
- Sub-topic: T01 (also T07)
- Agree: 2 of 8. Notes: d:N5, d:N7, d:N8, c:N4, c:N5. Urls: https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified https://blog.openreplay.com/recover-lost-commits-git-reflog/
- Disagree: none found
- Level: core
- Best story: Recovering with `git reset --hard <hash>` wipes the uncommitted work in your tree, a second loss on top of the first: https://blog.openreplay.com/recover-lost-commits-git-reflog/
- Vendor bias: 1 of 2 supporting pages are vendors: OpenReplay (unrelated product plug at the end).

## TH03 Recover lost commits by reading the reflog and branching from the entry just before the mistake
- Sub-topic: T07 (also T04, T01)
- Agree: 4 of 7. Notes: a:N27, a:N28, a:N29, c:N1, c:N2, c:N6, d:N16, d:N21, d:N22, d:N23, d:N24, d:N27. Urls: https://www.thisdot.co/blog/git-reflog-a-guide-to-recovering-lost-commits https://blog.openreplay.com/recover-lost-commits-git-reflog/ https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History https://graphite.com/guides/recovering-lost-commits-git-reflog
- Disagree: none on the idea. On method, https://www.thisdot.co/blog/git-reflog-a-guide-to-recovering-lost-commits goes straight to `git reset --hard <hash>`, while https://blog.openreplay.com/recover-lost-commits-git-reflog/ and https://graphite.com/guides/recovering-lost-commits-git-reflog say recover onto a new branch first and inspect.
- Level: core
- Best story: Typed `HEAD~2` instead of `HEAD~1`, three hours of work vanished from `git log`, and the reflog brought it back in two commands: https://blog.openreplay.com/recover-lost-commits-git-reflog/
- Vendor bias: 2 of 4 supporting pages are vendors: OpenReplay (unrelated product plug at the end); Graphite (closing product pitch; steps are plain Git).

## TH04 Use `ORIG_HEAD` for the instant undo of the last reset, merge or rebase, and fall back to the reflog once it is overwritten
- Sub-topic: T07 (also T01)
- Agree: 2 of 7. Notes: a:N2, c:N3. Urls: https://www.thisdot.co/blog/git-reflog-a-guide-to-recovering-lost-commits https://blog.openreplay.com/recover-lost-commits-git-reflog/
- Disagree: none found
- Level: core
- Best story: none
- Vendor bias: 1 of 2 supporting pages are vendors: OpenReplay (unrelated product plug at the end).

## TH05 Know the reflog's limits: it is local, it expires, and it never held uncommitted work, so commit often and hold off on `git gc`
- Sub-topic: T07 (also T01)
- Agree: 4 of 7. Notes: a:N30, c:N5, d:N26, d:N5. Urls: https://www.thisdot.co/blog/git-reflog-a-guide-to-recovering-lost-commits https://blog.openreplay.com/recover-lost-commits-git-reflog/ https://graphite.com/guides/recovering-lost-commits-git-reflog https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified
- Disagree: none found. Figures differ only in detail: https://www.thisdot.co/blog/git-reflog-a-guide-to-recovering-lost-commits gives the 90 day expiry alone; https://blog.openreplay.com/recover-lost-commits-git-reflog/ and https://graphite.com/guides/recovering-lost-commits-git-reflog add 30 days for unreachable entries.
- Level: core
- Best story: none
- Vendor bias: 2 of 4 supporting pages are vendors: OpenReplay (unrelated product plug at the end); Graphite (closing product pitch; steps are plain Git).

## TH06 After a teammate force-pushes over a branch, rescue the old tip from your own remote-tracking reflog
- Sub-topic: T07 (also T06)
- Agree: 2 of 7. Notes: c:N7, d:N25. Urls: https://blog.openreplay.com/recover-lost-commits-git-reflog/ https://graphite.com/guides/recovering-lost-commits-git-reflog
- Disagree: https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History: treat pushed work as final, against https://graphite.com/guides/recovering-lost-commits-git-reflog restoring the old tip by force-pushing it back (Graphite also offers pushing it as a new branch).
- Level: advanced
- Best story: A teammate force-pushes over main; the server has no reflog for you, but `git reflog show origin/main` on your laptop still remembers the old tip: https://graphite.com/guides/recovering-lost-commits-git-reflog
- Vendor bias: 2 of 2 supporting pages are vendors: OpenReplay (unrelated product plug at the end); Graphite (closing product pitch; steps are plain Git).

## TH07 Set `merge.conflictstyle zdiff3` so every conflict shows the common ancestor, not just two sides
- Sub-topic: T10 (also T11)
- Agree: 2 of 6. Notes: d:N28, c:N33. Urls: https://jvns.ca/blog/2024/02/16/popular-git-config-options/ https://git-scm.com/book/en/v2/Git-Tools-Rerere
- Disagree: none found
- Level: core
- Best story: `input.split("\n")` against `text.split("\n\n")` looks unresolvable until the ancestor appears and the answer is obviously both changes: https://jvns.ca/blog/2024/02/16/popular-git-config-options/
- Vendor bias: none; no supporting page sells a product tied to this idea.

## TH08 Turn on `rerere` so a conflict you resolved once resolves itself the next time
- Sub-topic: T10 (also T11, T05)
- Agree: 3 of 6. Notes: c:N29, c:N30, c:N31, c:N32, d:N29, a:N20. Urls: https://git-scm.com/book/en/v2/Git-Tools-Rerere https://jvns.ca/blog/2024/02/16/popular-git-config-options/ https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase
- Disagree: none found; https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase notes it only helps sometimes when a rebase policy makes you resolve similar conflicts repeatedly.
- Level: core
- Best story: The Git project rewinds its integration branch when a topic breaks tests and rerere replays every other resolution: https://git-scm.com/book/en/v2/Git-Tools-Rerere
- Vendor bias: 1 of 3 supporting pages are vendors: Atlassian (sells Bitbucket; light mention, 2013 page).

## TH09 Build and test after every merge, even a clean one, because semantic conflicts never show up as text
- Sub-topic: T10 (also T08, T13)
- Agree: 3 of 7. Notes: e:N19, e:N20, c:N16, b:N34. Urls: https://martinfowler.com/articles/branching-patterns.html https://git-scm.com/docs/git-bisect-lk2009.html https://www.deployhq.com/blog/trunk-based-development-vs-gitflow
- Disagree: none found
- Level: core
- Best story: Scarlett renames a function while Violet adds a call to the old one; the text merges cleanly and the system is wrong: https://martinfowler.com/articles/branching-patterns.html
- Vendor bias: 1 of 3 supporting pages are vendors: DeployHQ (sells deployment tooling; pitches it several times).

## TH10 Stop `git pull` from making accidental merge commits: pick `pull.ff only` or `pull.rebase true`, never both
- Sub-topic: T11 (also T05)
- Agree: 1 of 7. Notes: d:N30. Urls: https://jvns.ca/blog/2024/02/16/popular-git-config-options/
- Disagree: https://jvns.ca/blog/2024/02/16/popular-git-config-options/: the author sets neither, because modern Git already errors on divergence and she prefers to choose each time.
- Level: core
- Best story: none
- Vendor bias: none; no supporting page sells a product tied to this idea.

## TH11 Make pushing predictable: know what `push.default` pushes and set `push.autoSetupRemote true`
- Sub-topic: T11 (also T06)
- Agree: 2 of 7. Notes: d:N32, a:N26. Urls: https://jvns.ca/blog/2024/02/16/popular-git-config-options/ https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase
- Disagree: none found
- Level: core
- Best story: Force pushes with the old matching `push.default` overwrote every same-named branch on the remote, Atlassian's biggest rebase problem: https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase
- Vendor bias: 1 of 2 supporting pages are vendors: Atlassian (sells Bitbucket; light mention, 2013 page).

## TH12 Add a few safety-net settings at a time, globally: `fetch.prune`, `rebase.missingCommitsCheck`, `diff.algorithm histogram`, a global ignore and `includeIf`
- Sub-topic: T11 (also T04, T02)
- Agree: 1 of 7. Notes: d:N31, d:N33, d:N34, d:N35, d:N36, d:N37, d:N38, d:N40. Urls: https://jvns.ca/blog/2024/02/16/popular-git-config-options/
- Disagree: https://jvns.ca/blog/2024/02/16/popular-git-config-options/: `rebase.autostash true` is popular, yet the author is wary because the stash pop can conflict after the rebase.
- Level: core
- Best story: Julia Evans collects about 600 favourite config options and adopts only three, because changing too much at once confuses her: https://jvns.ca/blog/2024/02/16/popular-git-config-options/
- Vendor bias: none; no supporting page sells a product tied to this idea. All evidence is one survey page; agreement here means many respondents, not many pages.

## TH13 Make autosquash the default with `rebase.autosquash true`; it only touches `fixup!`, `squash!` and `amend!` commits
- Sub-topic: T11 (also T04)
- Agree: 3 of 7. Notes: a:N11, c:N10, d:N19. Urls: https://andrewlock.net/smoother-rebases-with-auto-squashing-git-commits https://dev.to/koffeinfrei/the-git-fixup-workflow-386d https://jvns.ca/blog/2024/02/16/popular-git-config-options/
- Disagree: none found
- Level: core
- Best story: none
- Vendor bias: none; no supporting page sells a product tied to this idea.

## TH14 Push rewritten branches with `--force-with-lease`, never bare `--force`, and do not fetch between rewriting and pushing
- Sub-topic: T06 (also T04, T11)
- Agree: 3 of 7. Notes: b:N15, b:N16, b:N17, e:N1, e:N9. Urls: https://andreynautilus.github.io/posts/2024-05-16-git-force-vs-force-with-lease https://stefanjudis.com/today-i-learned/improved-git-workflow-with-fixup-and-autosquash/ https://tempertemper.net/blog/git-rebase-versus-merge
- Disagree: none on the flag; https://andreynautilus.github.io/posts/2024-05-16-git-force-vs-force-with-lease itself shows the lease silently letting an overwrite through after a `git fetch`, so it is a guard, not a guarantee.
- Level: core
- Best story: Mr.Red autosquashes and force-pushes; the lease blocks him from erasing Mr.Green's commit, until he fetches first and the lease waves the overwrite through: https://andreynautilus.github.io/posts/2024-05-16-git-force-vs-force-with-lease
- Vendor bias: none; no supporting page sells a product tied to this idea.

## TH15 Rewrite only history nobody else has; once work is shared, treat it as final
- Sub-topic: T06 (also T04, T05)
- Agree: 4 of 7. Notes: d:N20, a:N25, a:N17, a:N18, b:N13, e:N5, d:N17, d:N18. Urls: https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase https://andreynautilus.github.io/posts/2024-05-16-git-force-vs-force-with-lease https://tempertemper.net/blog/git-rebase-versus-merge
- Disagree: https://blog.gitbutler.com/git-autosquash: folds review feedback into existing commits and force-pushes every round. https://www.deployhq.com/blog/trunk-based-development-vs-gitflow: its migration plan prescribes daily rebases of branches. https://andreynautilus.github.io/posts/2024-05-16-git-force-vs-force-with-lease: force-pushing a feature branch is usually fine because one person owns it. No page defines when a branch counts as shared.
- Level: foundation
- Best story: none
- Vendor bias: 1 of 4 supporting pages are vendors: Atlassian (sells Bitbucket; light mention, 2013 page).

## TH16 Open a worktree, not a stash or a second clone, when you must switch context mid-task
- Sub-topic: T09 (also T01, T08, T12)
- Agree: 3 of 3. Notes: a:N31, a:N32, a:N33, a:N36, b:N18, b:N19, b:N20, b:N23, b:N26. Urls: https://andrewlock.net/working-on-two-git-branches-at-once-with-git-worktree https://linuxize.com/post/git-worktree/ https://blog.codeminer42.com/improve-your-workflow-with-git-worktrees/
- Disagree: none found
- Level: core
- Best story: Hour-long CI cycles drove Andrew Lock to keep a permanent second worktree for the CI branch instead of stashing every hour: https://andrewlock.net/working-on-two-git-branches-at-once-with-git-worktree
- Vendor bias: none; no supporting page sells a product tied to this idea.

## TH17 Follow the worktree rules: one branch per worktree, sibling folders, fresh dependencies, and clean up with `remove` and `prune`
- Sub-topic: T09 (also T01)
- Agree: 3 of 3. Notes: a:N34, a:N35, b:N21, b:N22, b:N24, b:N25. Urls: https://andrewlock.net/working-on-two-git-branches-at-once-with-git-worktree https://blog.codeminer42.com/improve-your-workflow-with-git-worktrees/ https://linuxize.com/post/git-worktree/
- Disagree: https://blog.codeminer42.com/improve-your-workflow-with-git-worktrees/ frames reinstalling dependencies per worktree as the cost ('no free lunch'); https://linuxize.com/post/git-worktree/ frames separate installs as a feature for running tests in parallel.
- Level: core
- Best story: none
- Vendor bias: none; no supporting page sells a product tied to this idea.

## TH18 Make each commit one logical, self-contained change, with tests and cleanup in their own commits
- Sub-topic: T02 (also T03, T08, T14)
- Agree: 5 of 16. Notes: b:N1, b:N2, b:N3, b:N4, b:N5, b:N9, c:N12, c:N14, d:N47, d:N48. Urls: https://www.eficode.com/blog/keep-your-git-commits-clean https://thoughtbot.com/blog/the-art-of-writing-meaningful-git-commit-messages https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp https://git-scm.com/docs/git-bisect-lk2009.html https://google.github.io/eng-practices/review/developer/small-cls.html
- Disagree: https://blog.gitbutler.com/git-autosquash: on GitHub-style teams the branch, not the commit, is the atomic unit, so individual commits matter less.
- Level: foundation
- Best story: The developer who said 'no one cares about history' later dug through it on a screenshare; history is even used in hiring and firing: https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp
- Vendor bias: none; no supporting page sells a product tied to this idea.

## TH19 Split mixed work at staging time with `git add -p` and its patch siblings (`reset -p`, `checkout -p`)
- Sub-topic: T03 (also T02, T04)
- Agree: 4 of 4. Notes: b:N12, b:N9, d:N9, d:N10, d:N15. Urls: https://www.eficode.com/blog/keep-your-git-commits-clean https://thoughtbot.com/blog/the-art-of-writing-meaningful-git-commit-messages https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History
- Disagree: none found
- Level: core
- Best story: none
- Vendor bias: none; no supporting page sells a product tied to this idea. No page walks through the `add -p` prompt itself; see Coverage gaps.

## TH20 Write commit messages and change descriptions that explain why, not just what
- Sub-topic: T02 (also T14, T07)
- Agree: 8 of 16. Notes: d:N41, d:N44, a:N4, a:N5, b:N7, c:N13, c:N6, d:N27, d:N33. Urls: https://google.github.io/eng-practices/review/developer/cl-descriptions.html https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase https://thoughtbot.com/blog/autosquashing-git-commits https://thoughtbot.com/blog/the-art-of-writing-meaningful-git-commit-messages https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp https://blog.openreplay.com/recover-lost-commits-git-reflog/ https://graphite.com/guides/recovering-lost-commits-git-reflog https://jvns.ca/blog/2024/02/16/popular-git-config-options/
- Disagree: none found
- Level: foundation
- Best story: Real Google change descriptions such as 'Fix bug', 'Phase 1.' and 'kill weird URLs.', against a future engineer deciding whether to tear down Chesterton's fence: https://google.github.io/eng-practices/review/developer/cl-descriptions.html
- Vendor bias: 3 of 8 supporting pages are vendors: Atlassian (sells Bitbucket; light mention, 2013 page); OpenReplay (unrelated product plug at the end); Graphite (closing product pitch; steps are plain Git).

## TH21 Use a short imperative subject, a blank line and a wrapped body; ban vague subjects; add type prefixes only if tooling reads them
- Sub-topic: T02 (also T14)
- Agree: 2 of 16. Notes: b:N6, b:N8, b:N10, b:N11, d:N42, d:N43. Urls: https://thoughtbot.com/blog/the-art-of-writing-meaningful-git-commit-messages https://google.github.io/eng-practices/review/developer/cl-descriptions.html
- Disagree: https://thoughtbot.com/blog/the-art-of-writing-meaningful-git-commit-messages defends Conventional Commits prefixes as useful to humans while conceding they read as noise without tooling; https://www.eficode.com/blog/keep-your-git-commits-clean relies on plain messages plus an issue ID.
- Level: foundation
- Best story: 'Fix bug', 'Fix build.', 'Add patch.': real descriptions held up as what not to write: https://google.github.io/eng-practices/review/developer/cl-descriptions.html
- Vendor bias: none; no supporting page sells a product tied to this idea.

## TH22 Record each fix with `git commit --fixup <sha>` and fold it in with `git rebase -i --autosquash`
- Sub-topic: T04 (also T02, T06, T11)
- Agree: 7 of 13. Notes: a:N5, a:N10, a:N13, a:N14, b:N13, b:N14, c:N8, c:N9, d:N19, e:N1, e:N2. Urls: https://thoughtbot.com/blog/autosquashing-git-commits https://andrewlock.net/smoother-rebases-with-auto-squashing-git-commits https://blog.gitbutler.com/git-autosquash https://andreynautilus.github.io/posts/2024-05-16-git-force-vs-force-with-lease https://dev.to/koffeinfrei/the-git-fixup-workflow-386d https://jvns.ca/blog/2024/02/16/popular-git-config-options/ https://stefanjudis.com/today-i-learned/improved-git-workflow-with-fixup-and-autosquash/
- Disagree: none on the technique. https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp says split commits as you go so cleanup rebases are rarely needed (mostly complementary).
- Level: core
- Best story: A seven-commit branch of 'it works now' and 'fix linting errors' collapses into three commits another developer cares about: https://dev.to/koffeinfrei/the-git-fixup-workflow-386d
- Vendor bias: 1 of 7 supporting pages are vendors: GitButler (Git client maker; no pitch beyond footer).

## TH23 Know the fixup gotchas: silent `:/text` misses, the `~1` parent, the amend and reword variants, and hosts that block `fixup!` commits
- Sub-topic: T04 (also T01, T16)
- Agree: 4 of 13. Notes: a:N3, a:N8, a:N12, a:N15, c:N11. Urls: https://thoughtbot.com/blog/autosquashing-git-commits https://andrewlock.net/smoother-rebases-with-auto-squashing-git-commits https://blog.gitbutler.com/git-autosquash https://dev.to/koffeinfrei/the-git-fixup-workflow-386d
- Disagree: none found
- Level: advanced
- Best story: A case-sensitive `--fixup :/Base` silently matches nothing and autosquash quietly ignores it: https://andrewlock.net/smoother-rebases-with-auto-squashing-git-commits
- Vendor bias: 1 of 4 supporting pages are vendors: GitButler (Git client maker; no pitch beyond footer).

## TH24 Clean up local commits with interactive rebase, `--amend` or `reset --soft`, reading the todo list oldest first
- Sub-topic: T04 (also T01, T02, T03)
- Agree: 4 of 13. Notes: a:N9, b:N12, d:N4, d:N11, d:N12, d:N13, d:N14, d:N15, d:N16, d:N17. Urls: https://andrewlock.net/smoother-rebases-with-auto-squashing-git-commits https://www.eficode.com/blog/keep-your-git-commits-clean https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History
- Disagree: none found
- Level: core
- Best story: A run of 'oops', 'WIP' and 'forgot this file' commits squashed with one `git reset --soft HEAD~2` 'into a single commit that makes you look really smart': https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified
- Vendor bias: none; no supporting page sells a product tied to this idea.

## TH25 During review, add rework commits instead of rewriting; squash only once review is done
- Sub-topic: T04 (also T05, T15)
- Agree: 2 of 13. Notes: a:N16, a:N18, a:N22. Urls: https://thoughtbot.com/blog/autosquashing-git-commits https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase
- Disagree: https://blog.gitbutler.com/git-autosquash: fold feedback into the existing commits with `--fixup` and force-push each round (see TH26).
- Level: core
- Best story: Atlassian's Stash team: always merge through a pull request, never rebase during one: https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase
- Vendor bias: 1 of 2 supporting pages are vendors: Atlassian (sells Bitbucket; light mention, 2013 page).

## TH26 Fold review feedback straight into the commits it fixes, so each commit stays a readable step of the change
- Sub-topic: T04 (also T14)
- Agree: 4 of 13. Notes: a:N6, a:N14, b:N13, c:N8. Urls: https://andrewlock.net/smoother-rebases-with-auto-squashing-git-commits https://blog.gitbutler.com/git-autosquash https://andreynautilus.github.io/posts/2024-05-16-git-force-vs-force-with-lease https://dev.to/koffeinfrei/the-git-fixup-workflow-386d
- Disagree: https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase: never rebase during a pull request; add rework commits and clean up at the end (see TH25). https://thoughtbot.com/blog/autosquashing-git-commits sits between: squash after review.
- Level: core
- Best story: Review feedback on a two-commit series folded in with `--fixup` and `--autosquash` with no editor opening at all: https://blog.gitbutler.com/git-autosquash
- Vendor bias: 1 of 4 supporting pages are vendors: GitButler (Git client maker; no pitch beyond footer).

## TH27 Choose merge or rebase by what the team values, linear history or branch traceability, and default to merge if rebase is not well understood
- Sub-topic: T05 (also T08, T12, T13)
- Agree: 7 of 10. Notes: a:N19, a:N20, a:N21, a:N23, a:N24, c:N15, c:N16, e:N4, e:N5, e:N6, e:N7, e:N8. Urls: https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase https://blog.jdriven.com/2020/10/Git-rebase-vs-merge https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp https://git-scm.com/docs/git-bisect-lk2009.html https://tempertemper.net/blog/git-rebase-versus-merge https://nvie.com/posts/a-successful-git-branching-model/ https://martinfowler.com/articles/branching-patterns.html
- Disagree: https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase calls always merging the safest default; https://blog.jdriven.com/2020/10/Git-rebase-vs-merge says repeatedly merging in-flight dependency branches is what introduces faulty code. https://nvie.com/posts/a-successful-git-branching-model/ wants `--no-ff` merge commits to group and revert features; https://tempertemper.net/blog/git-rebase-versus-merge rebases to avoid merge clutter. https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp values merge commits read with `--first-parent`; https://git-scm.com/docs/git-bisect-lk2009.html warns merges can hide semantic regressions.
- Level: core
- Best story: Several developers building on an in-progress shared branch contaminate each other by merging it; rebasing keeps the base as one chain: https://blog.jdriven.com/2020/10/Git-rebase-vs-merge
- Vendor bias: 1 of 7 supporting pages are vendors: Atlassian (sells Bitbucket; light mention, 2013 page).

## TH28 Find a regression with `git bisect`: mark one good and one bad commit and let binary search do the rest
- Sub-topic: T08 (also T09)
- Agree: 2 of 6. Notes: c:N17, c:N23, c:N25, e:N10, e:N11, e:N17. Urls: https://git-scm.com/docs/git-bisect-lk2009.html https://stackharbor.com/en/knowledge-base/git-bisect-find-regression/
- Disagree: none found
- Level: foundation
- Best story: A wrong billing total, 214 revisions, about 8 steps, and one commit that rounded tax before summing: https://stackharbor.com/en/knowledge-base/git-bisect-find-regression/
- Vendor bias: 1 of 2 supporting pages are vendors: StackHarbor (ends selling a managed ops service).

## TH29 Automate with `git bisect run` and respect the exit code contract: 0 good, 125 skip, 1 to 127 bad, 128 and up abort
- Sub-topic: T08
- Agree: 3 of 6. Notes: c:N18, c:N19, c:N20, c:N21, c:N22, e:N12, e:N13. Urls: https://git-scm.com/docs/git-bisect-lk2009.html https://docs.acquia.com/tutorial/automating-error-detection-git-bisect-run https://stackharbor.com/en/knowledge-base/git-bisect-find-regression/
- Disagree: none found
- Level: core
- Best story: Ingo Molnar went from days of manual patch bisection to 20 to 30 minute automated kernel bisects with a boot-hang script: https://git-scm.com/docs/git-bisect-lk2009.html
- Vendor bias: 2 of 3 supporting pages are vendors: Acquia (hosting vendor tutorial); StackHarbor (ends selling a managed ops service). Acquia and StackHarbor teach plain Git; the core contract comes from the Git project paper.

## TH30 Treat a bisect result as a strong hint: verify parent and culprit, and expect flaky tests, swapped marks and merge-heavy history to mislead it
- Sub-topic: T08 (also T05, T07)
- Agree: 2 of 6. Notes: c:N16, c:N22, c:N28, e:N14, e:N15, e:N16. Urls: https://git-scm.com/docs/git-bisect-lk2009.html https://stackharbor.com/en/knowledge-base/git-bisect-find-regression/
- Disagree: none found
- Level: advanced
- Best story: none
- Vendor bias: 1 of 2 supporting pages are vendors: StackHarbor (ends selling a managed ops service).

## TH31 Keep every commit that survives healthy and small so bisect works, and make test, bisect, fix a team routine
- Sub-topic: T08 (also T02, T13)
- Agree: 2 of 6. Notes: c:N14, c:N24, c:N26, c:N27, e:N3, e:N18. Urls: https://git-scm.com/docs/git-bisect-lk2009.html https://martinfowler.com/articles/branching-patterns.html
- Disagree: none found
- Level: core
- Best story: Andreas Ericsson's team made 'write a test, bisect run, fix, commit fix plus test' routine and report-to-fix time fell from 142.6 to 16.2 hours (their claim): https://git-scm.com/docs/git-bisect-lk2009.html
- Vendor bias: none; no supporting page sells a product tied to this idea.

## TH32 Choose the branching model from the release model: one production version means trunk-based or GitHub Flow; several supported versions or gated releases mean Git Flow
- Sub-topic: T12 (also T13)
- Agree: 5 of 11. Notes: b:N28, c:N34, c:N36, e:N22, e:N23, e:N24, e:N25, e:N27, e:N28. Urls: https://www.deployhq.com/blog/trunk-based-development-vs-gitflow https://dora.dev/capabilities/trunk-based-development/ https://www.flagsmith.com/blog/trunk-based-development-vs-gitflow https://nvie.com/posts/a-successful-git-branching-model/ https://martinfowler.com/articles/branching-patterns.html
- Disagree: https://dora.dev/capabilities/trunk-based-development/ targets three or fewer active branches and no code freezes for everyone; https://www.flagsmith.com/blog/trunk-based-development-vs-gitflow and https://nvie.com/posts/a-successful-git-branching-model/ keep release branches and approval gates for multi-version and regulated teams. https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp defends multi-commit feature branches landed with merge commits.
- Level: core
- Best story: Git Flow's own author, ten years on, tells web teams not to shoehorn his model in and to use GitHub Flow: https://nvie.com/posts/a-successful-git-branching-model/
- Vendor bias: 2 of 5 supporting pages are vendors: DeployHQ (sells deployment tooling; pitches it several times); Flagsmith (sells feature flags; frames flags as what makes trunk-based work).

## TH33 Learn what each model really is: most teams that say trunk-based run GitHub Flow, and CI on feature branches is not Continuous Integration
- Sub-topic: T12 (also T13)
- Agree: 4 of 11. Notes: b:N27, b:N30, c:N35, e:N21, e:N26, e:N37. Urls: https://www.deployhq.com/blog/trunk-based-development-vs-gitflow https://www.flagsmith.com/blog/trunk-based-development-vs-gitflow https://nvie.com/posts/a-successful-git-branching-model/ https://martinfowler.com/articles/branching-patterns.html
- Disagree: none found
- Level: foundation
- Best story: none
- Vendor bias: 2 of 4 supporting pages are vendors: DeployHQ (sells deployment tooling; pitches it several times); Flagsmith (sells feature flags; frames flags as what makes trunk-based work).

## TH34 Do not get stuck in the middle: half-run Git Flow pays both models' costs, so migrate in planned steps and seed teams with people who have done it
- Sub-topic: T12 (also T13)
- Agree: 3 of 11. Notes: b:N29, b:N31, b:N32, c:N38, e:N29, e:N30, e:N32. Urls: https://www.deployhq.com/blog/trunk-based-development-vs-gitflow https://dora.dev/capabilities/trunk-based-development/ https://martinfowler.com/articles/branching-patterns.html
- Disagree: none on the direction; https://www.deployhq.com/blog/trunk-based-development-vs-gitflow prescribes daily force rebases during migration, which clashes with TH15.
- Level: advanced
- Best story: The team that is 'nominally Gitflow' with weeks-long branches, no CI and no flags, and its one to two quarter way out: https://www.deployhq.com/blog/trunk-based-development-vs-gitflow
- Vendor bias: 1 of 3 supporting pages are vendors: DeployHQ (sells deployment tooling; pitches it several times).

## TH35 Integrate into mainline at least daily; long-lived branches, not branches as such, are the problem
- Sub-topic: T13 (also T05, T10, T12, T14, T15)
- Agree: 5 of 11. Notes: a:N37, a:N38, b:N34, c:N34, c:N39, c:N41, e:N8, e:N26, e:N32, e:N33, e:N34, e:N35, e:N38, e:N39. Urls: https://jimmybogard.com/trunk-based-development-or-pull-requests-why-not-both/ https://www.deployhq.com/blog/trunk-based-development-vs-gitflow https://dora.dev/capabilities/trunk-based-development/ https://martinfowler.com/articles/branching-patterns.html https://martinfowler.com/bliki/FeatureBranch.html
- Disagree: https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp: daily-merge rules are mostly wrong; land coherent multi-commit feature branches with a merge commit and call 'no merge commits on main' balderdash.
- Level: core
- Best story: Teams on six-month deploys brought sleeping bags to work for release crunch: https://jimmybogard.com/trunk-based-development-or-pull-requests-why-not-both/
- Vendor bias: 1 of 5 supporting pages are vendors: DeployHQ (sells deployment tooling; pitches it several times). DORA and Fowler carry most of the weight; Fowler openly prefers Continuous Integration.

## TH36 Hide unfinished work behind a feature flag or a keystone interface so it can merge before it is done
- Sub-topic: T13 (also T12, T15)
- Agree: 4 of 12. Notes: b:N31, b:N32, b:N33, c:N42, e:N36, e:N47. Urls: https://www.deployhq.com/blog/trunk-based-development-vs-gitflow https://www.flagsmith.com/blog/trunk-based-development-vs-gitflow https://martinfowler.com/articles/branching-patterns.html https://martinfowler.com/articles/ship-show-ask.html
- Disagree: https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp: feature flags do not replace feature branches, merge commits or PRs; use both. https://www.flagsmith.com/blog/trunk-based-development-vs-gitflow says flags are what eliminate long-lived branches.
- Level: core
- Best story: Build the insurance smoker-question logic, then add the question to the form on the last day: https://martinfowler.com/articles/branching-patterns.html
- Vendor bias: 2 of 4 supporting pages are vendors: DeployHQ (sells deployment tooling; pitches it several times); Flagsmith (sells feature flags; frames flags as what makes trunk-based work). The two loudest flag advocates (Flagsmith, DeployHQ) sell tooling; Fowler and Ship/Show/Ask support the idea without a product.

## TH37 Keep mainline green: CI on every push, a suite of minutes, and fix or revert a break right away
- Sub-topic: T13 (also T16)
- Agree: 4 of 11. Notes: b:N33, c:N40, c:N44, e:N19, e:N40. Urls: https://www.deployhq.com/blog/trunk-based-development-vs-gitflow https://dora.dev/capabilities/trunk-based-development/ https://www.flagsmith.com/blog/trunk-based-development-vs-gitflow https://martinfowler.com/articles/branching-patterns.html
- Disagree: none found
- Level: core
- Best story: An organisation praised for daily builds whose builds had not compiled for months: https://martinfowler.com/articles/branching-patterns.html
- Vendor bias: 2 of 4 supporting pages are vendors: DeployHQ (sells deployment tooling; pitches it several times); Flagsmith (sells feature flags; frames flags as what makes trunk-based work).

## TH38 Keep changes small and self-contained: around 100 to 200 lines with their tests, refactors landed first
- Sub-topic: T14 (also T02, T13, T15)
- Agree: 9 of 17. Notes: a:N39, b:N3, b:N35, b:N37, b:N38, b:N39, c:N12, c:N43, c:N45, c:N46, d:N45, d:N46, d:N47, d:N48, e:N45. Urls: https://jimmybogard.com/trunk-based-development-or-pull-requests-why-not-both/ https://www.eficode.com/blog/keep-your-git-commits-clean https://kodus.io/en/small-pull-requests-are-a-risk-control-p95-shows-why/ https://www.deployhq.com/blog/trunk-based-development-vs-gitflow https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp https://www.flagsmith.com/blog/trunk-based-development-vs-gitflow https://dora.dev/capabilities/trunk-based-development/ https://google.github.io/eng-practices/review/developer/small-cls.html https://martinfowler.com/articles/ship-show-ask.html
- Disagree: https://sourcery.ai/blog/code-review-timing: across 233 open source repos PR size barely correlates with time to review (big PRs are skimmed, not faster). https://kodus.io/en/small-pull-requests-are-a-risk-control-p95-shows-why/: even sub-50-change PRs have about a 15 day p95, so size alone is not the cure.
- Level: foundation
- Best story: 91,444 PRs: 1000+ change PRs sit about 39 days at p95 (their claim): https://kodus.io/en/small-pull-requests-are-a-risk-control-p95-shows-why/
- Vendor bias: 3 of 9 supporting pages are vendors: Kodus (sells AI code review; data from its own platform); DeployHQ (sells deployment tooling; pitches it several times); Flagsmith (sells feature flags; frames flags as what makes trunk-based work). The size numbers come from vendors measuring their own platforms (Kodus, Sourcery) and a secondhand SmartBear study (Flagsmith); Google eng-practices is the independent anchor.

## TH39 Give the review queue a named owner and a visible clock; small size alone does not stop PRs rotting
- Sub-topic: T15 (also T13, T14)
- Agree: 5 of 12. Notes: b:N36, b:N37, c:N41, c:N46, e:N42, e:N43, e:N44, e:N45, e:N50. Urls: https://kodus.io/en/small-pull-requests-are-a-risk-control-p95-shows-why/ https://dora.dev/capabilities/trunk-based-development/ https://sourcery.ai/blog/code-review-timing https://martinfowler.com/articles/ship-show-ask.html https://martinfowler.com/articles/branching-patterns.html
- Disagree: https://www.deployhq.com/blog/trunk-based-development-vs-gitflow treats small PRs as the cure for slow review; https://kodus.io/en/small-pull-requests-are-a-risk-control-p95-shows-why/ says the fix is ownership, not size.
- Level: core
- Best story: Even tiny PRs hit about a 15 day p95 because nobody owns the queue (their claim): https://kodus.io/en/small-pull-requests-are-a-risk-control-p95-shows-why/
- Vendor bias: 2 of 5 supporting pages are vendors: Kodus (sells AI code review; data from its own platform); Sourcery (sells AI code review; framing favours AI review). Both data sources (Kodus, Sourcery) sell AI review, which their framing favours.

## TH40 Stack dependent changes as a chain of small PRs, and let `rebase.updateRefs` move the whole stack
- Sub-topic: T14 (also T05, T11)
- Agree: 4 of 17. Notes: a:N23, d:N39, d:N48, d:N49. Urls: https://blog.jdriven.com/2020/10/Git-rebase-vs-merge https://jvns.ca/blog/2024/02/16/popular-git-config-options/ https://google.github.io/eng-practices/review/developer/small-cls.html https://graphite.com/guides/stacked-diffs
- Disagree: https://google.github.io/eng-practices/review/developer/small-cls.html treats stacking as one plain splitting technique; https://graphite.com/guides/stacked-diffs frames manual stacking as complex enough to need its CLI.
- Level: advanced
- Best story: none
- Vendor bias: 1 of 4 supporting pages are vendors: Graphite (sells a stacking CLI; page is largely a pitch).

## TH41 Pick Ship, Show or Ask per change instead of requiring approval on everything
- Sub-topic: T15 (also T12, T16)
- Agree: 4 of 12. Notes: a:N40, c:N37, c:N48, e:N46, e:N47, e:N48, e:N49. Urls: https://jimmybogard.com/trunk-based-development-or-pull-requests-why-not-both/ https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp https://martinfowler.com/articles/ship-show-ask.html https://martinfowler.com/articles/branching-patterns.html
- Disagree: https://dora.dev/capabilities/trunk-based-development/: keep pre-merge review, but make it synchronous. https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/: enforce required approvals by path. https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase: always merge through a reviewed pull request. Ship/Show/Ask itself exempts regulated industries.
- Level: core
- Best story: Kief Morris: imposing pull requests on your own team is like making your family pass airport security to enter your home: https://martinfowler.com/articles/branching-patterns.html
- Vendor bias: none; no supporting page sells a product tied to this idea. Fowler openly prefers Continuous Integration, and both Fowler-site pages share that stance.

## TH42 Where review is required, make it fast: review synchronously, pair, and never let feedback arrive days later
- Sub-topic: T15 (also T14)
- Agree: 6 of 13. Notes: a:N22, a:N40, b:N39, c:N46, c:N47, c:N48, e:N50. Urls: https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase https://jimmybogard.com/trunk-based-development-or-pull-requests-why-not-both/ https://www.deployhq.com/blog/trunk-based-development-vs-gitflow https://dora.dev/capabilities/trunk-based-development/ https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp https://martinfowler.com/articles/branching-patterns.html
- Disagree: https://martinfowler.com/articles/ship-show-ask.html: approval should not be required at all; an approval step is a band-aid for trust.
- Level: core
- Best story: none
- Vendor bias: 2 of 6 supporting pages are vendors: Atlassian (sells Bitbucket; light mention, 2013 page); DeployHQ (sells deployment tooling; pitches it several times).

## TH43 Turn ownership into policy with CODEOWNERS plus required-review rules or rulesets
- Sub-topic: T16 (also T15)
- Agree: 2 of 6. Notes: b:N40, b:N41, d:N50. Urls: https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/ https://graphite.com/guides/code-ownership-best-practices
- Disagree: https://martinfowler.com/articles/ship-show-ask.html: approval should not be a requirement to merge (regulated industries excepted).
- Level: core
- Best story: Every `*.sql` change needs the data platform team and every auth change needs two security approvals: https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/
- Vendor bias: 2 of 2 supporting pages are vendors: GitHub (changelog for its own feature); Graphite (pitches its PR inbox; thin page). Every supporting page is a vendor; no independent page covers CODEOWNERS or rulesets.

## TH44 Let automation enforce the basics: protected branches that require green CI, linters and formatters, and blocks on `fixup!` commits
- Sub-topic: T16 (also T02, T04, T13, T15)
- Agree: 5 of 7. Notes: b:N3, c:N11, c:N40, e:N40, e:N47. Urls: https://www.eficode.com/blog/keep-your-git-commits-clean https://dev.to/koffeinfrei/the-git-fixup-workflow-386d https://dora.dev/capabilities/trunk-based-development/ https://martinfowler.com/articles/branching-patterns.html https://martinfowler.com/articles/ship-show-ask.html
- Disagree: none found
- Level: core
- Best story: none
- Vendor bias: none; no supporting page sells a product tied to this idea.

## The big splits

1. **Rewrite during review or not.** Atlassian says never rebase during a pull request; add rework commits and clean up only when review is done (https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase). GitButler folds every round of feedback into the original commits with `--fixup` and force-pushes (https://blog.gitbutler.com/git-autosquash). thoughtbot sits between, squashing to one to three commits after review (https://thoughtbot.com/blog/autosquashing-git-commits). It turns on what the reviewer reads: the diff between review rounds (rework commits) or a clean commit narrative (fixup). Themes TH25, TH26.

2. **Merge commits or linear history.** For merge: Atlassian calls it the safest default for teams new to rebase (https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase); Git Flow uses `--no-ff` to group and revert features (https://nvie.com/posts/a-successful-git-branching-model/); Abell reads merged history with `--first-parent` (https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp). For rebase: jdriven says repeated merging of in-flight dependency branches contaminates them (https://blog.jdriven.com/2020/10/Git-rebase-vs-merge); tempertemper wants scanable history (https://tempertemper.net/blog/git-rebase-versus-merge); the bisect paper says merges can hide semantic regressions (https://git-scm.com/docs/git-bisect-lk2009.html). It turns on whether the team values traceability of branches or a readable, bisectable line, and how well it knows rebase. Theme TH27.

3. **Daily trunk integration or coherent feature branches.** DORA and Fowler want branches of hours to a day, merged to trunk at least daily (https://dora.dev/capabilities/trunk-based-development/, https://martinfowler.com/articles/branching-patterns.html, https://martinfowler.com/bliki/FeatureBranch.html); Bogard agrees short PR branches fit (https://jimmybogard.com/trunk-based-development-or-pull-requests-why-not-both/). Abell calls the strict reading mostly wrong and lands multi-commit features with merge commits (https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp). It turns on whether "integration" is measured by branch age or by how coherent each landed change is. Themes TH35, TH32.

4. **Do feature flags replace branches.** Flagsmith and DeployHQ say flags are what make long-lived branches unnecessary (https://www.flagsmith.com/blog/trunk-based-development-vs-gitflow, https://www.deployhq.com/blog/trunk-based-development-vs-gitflow); Abell says flags do not replace branches, merge commits or PRs (https://dev.to/timabell/trunk-based-mainline-development-is-mostly-wrong-1bgp). Both pages on the replace side sell tooling. Theme TH36.

5. **Required review or Ship/Show/Ask.** Ship/Show/Ask says approval should not be required to merge and that two-reviewer rules signal a trust problem (https://martinfowler.com/articles/ship-show-ask.html, https://martinfowler.com/articles/branching-patterns.html). DORA keeps pre-merge review but makes it synchronous (https://dora.dev/capabilities/trunk-based-development/); GitHub's required reviewer rule enforces approvals by path (https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/); Atlassian merges everything through a reviewed PR (https://www.atlassian.com/blog/git/git-team-workflows-merge-or-rebase). It turns on trust, team structure and regulation: Ship/Show/Ask itself exempts regulated industries. Themes TH41, TH42, TH43.

6. **Does small size fix slow review.** Google and DeployHQ treat small changes as the cure (https://google.github.io/eng-practices/review/developer/small-cls.html, https://www.deployhq.com/blog/trunk-based-development-vs-gitflow); Kodus finds tiny PRs still rot without a queue owner (https://kodus.io/en/small-pull-requests-are-a-risk-control-p95-shows-why/) and Sourcery finds size barely predicts review time, only depth (https://sourcery.ai/blog/code-review-timing). Both data sources are review-tool vendors measuring their own platforms. Themes TH38, TH39.

7. **Release branches by default.** Git Flow makes them standard (https://nvie.com/posts/a-successful-git-branching-model/) and Flagsmith keeps them for multi-version and regulated teams (https://www.flagsmith.com/blog/trunk-based-development-vs-gitflow); Fowler says most of the best single-production teams skip them (https://martinfowler.com/articles/branching-patterns.html) and DORA targets three or fewer active branches (https://dora.dev/capabilities/trunk-based-development/). Driessen's 2020 note concedes the point for web apps. It turns on the release model, which is why TH32 makes that the deciding question.

8. **When does a branch count as shared.** Pro Git says treat pushed work as final (https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History); andreynautilus calls force-pushing a one-owner feature branch usually safe, then shows a collaborator losing work (https://andreynautilus.github.io/posts/2024-05-16-git-force-vs-force-with-lease); DeployHQ prescribes daily rebases (https://www.deployhq.com/blog/trunk-based-development-vs-gitflow); GitButler force-pushes each review round (https://blog.gitbutler.com/git-autosquash). No page draws the line. Theme TH15.

## Coverage gaps

- **T03 Precision staging (3 pages) is thin in substance.** Every page names `git add -p` but none walks through its prompt (y, n, s for split, e for edit hunk), staging part of a new file (`git add -N` first), or `git stash -p`. A learner would expect a hands-on walkthrough; the lesson will need to supply it from Git's own docs.
- **T09 Worktrees (3 pages).** Enough for the basics, but nothing on worktrees for running several coding agents or reviews in parallel, IDE behaviour across worktrees, or per-worktree config.
- **T11 Config.** Almost all config evidence comes from one survey page (https://jvns.ca/blog/2024/02/16/popular-git-config-options/); `pull` options, `push.autoSetupRemote` and `fetch.prune` each rest on that page alone. Nothing covers how a team shares recommended config (a checked-in script, `include.path`), or hooks and the pre-commit framework as a team guardrail.
- **T06 Shared-history safety.** No page mentions `--force-if-includes`, the flag that closes the fetch-then-push hole in `--force-with-lease` (TH14). A learner would expect it next to the lease trap.
- **T07 Recovery.** Nothing on recovering a dropped stash, on `git revert` (including reverting a merge with `-m 1`) as the shared-history undo, or on the modern `git restore` and `git switch` replacements for the risky `checkout` forms.
- **T16 Guardrails (6 pages, all vendors on CODEOWNERS and rulesets).** No independent source on rulesets versus classic branch protection, merge queues, required status checks in practice, signed commits, or GitLab and Bitbucket equivalents. Only GitHub's changelog covers rulesets at all.
- **T05 hosting merge buttons.** No page compares squash-merge, rebase-merge and merge-commit buttons as a repository policy, which is the form the merge versus rebase decision usually takes for a team today.
- **T14 PR descriptions and stacking.** PR description guidance comes only from Google's CL page; stacking from Google and one vendor. No source covers PR templates or draft PRs as a workflow.
- **AI-assisted development.** Only one anecdote (2 to 5x more commits with coding agents, https://sourcery.ai/blog/code-review-timing) touches how agents change review load, branch counts or worktree use.
- **No theme has M under 3**, but TH10 (pull options), TH11 (push options), TH12 (safety-net config) and TH43 (CODEOWNERS) each rest on one to three supporting pages, so their agreement is narrow even though M is 6 or 7. TH16 and TH17 (worktrees) sit right at M of 3.
