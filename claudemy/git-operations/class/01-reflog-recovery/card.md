# Lesson 1. Reflog Recovery

**Listen:** reflog-recovery.mp3 (1:41)
**The idea, in three lines**
- A commit is a snapshot. A branch is a pointer to one commit.
- A reset, a bad rebase or a deleted branch moves the pointer. The commit stays in the repository.
- `git reflog` shows each position of HEAD, so you can find the commit and recover it.

**Impact:** You can use reset and rebase with confidence, because you can recover from most mistakes.

**Who says it:** 4 of 7 sources teach this reflog recovery, and 4 of 7 give the same limits. Two of them recover onto a new branch first. One tutorial moves the real branch directly to the old commit. Tool vendors wrote 2 of the 4 pages. The Pro Git book supports the method.

**The limits**
- The reflog is only in your clone. Git does not push it.
- Entries expire after about 90 days. Entries for unreachable commits expire after about 30 days.
- The reflog cannot recover changes that you did not commit. `git reset --hard` removes those changes permanently.

**Try it** · Quick Win · 10 min
Use a scratch repository. Do not use a real project for this practice.
```
mkdir scratch && cd scratch && git init -b main
git commit --allow-empty -m "start"
git switch -c experiment
echo one > a.txt && git add a.txt && git commit -m "one"
echo two > b.txt && git add b.txt && git commit -m "two"
git switch main
git branch -D experiment
git reflog
git branch rescue <sha-of-commit-two>
git log --oneline rescue
```
1. Find the line `commit: two` in the reflog output.
2. Copy the SHA at the start of that line.
3. Use that SHA in the `git branch rescue` command.
4. Look at the `git log` output. It shows the commits "one" and "two".

**Rule to keep**
When I lose work, I run `git reflog` first, and I recover onto a new branch.

**Skip** · There is no cost and no catch-up. Lesson 2 is the next lesson.

**Go deeper (optional)**
- The HEAD~2 recovery, step by step: https://blog.openreplay.com/recover-lost-commits-git-reflog/
- A rebase that removed two commits, and the recovery: https://www.thisdot.co/blog/git-reflog-a-guide-to-recovering-lost-commits
- Pro Git, how to change history: https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History
