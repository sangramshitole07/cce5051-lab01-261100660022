# Lab 01 · Git in practice: summary

<!--
How to fill this in
- Replace every TODO. `./scripts/check.sh summary` lists the ones you missed.
- Paste REAL output from your terminal inside the ```text blocks. Trim long output, but don't edit it.
- "In your own words" answers: 2 to 4 sentences that explain why, not only what.
- Commit this file as you go, with a message such as: docs(summary): add step 2
-->

- **Name:** Sangram S
- **ID:** 261100660022
- **Repository:** https://github.com/sangramshitole07/cce5051-lab01-261100660022
- **Git version:** 2.53

---

## Step 1 · Commits that tell a story

**`git log --oneline` after step 1:**

afb4bc7 (HEAD -> main, origin/main, origin/HEAD) chore: ignore env files
922ef88 feat(events): add the open source sprint
ee576a1 fix(events): correct the hackathon title
c394083 fix(events): correct the hackathon title
971a65b Initial commit

**`git diff` and `git diff --staged` both showed something different. In your own words, what does each one compare?**
`git diff` compares my working directory changes with the staging area. It shows changes that I have made but not yet staged using `git add`. On the other hand, `git diff --staged` compares the staging area with the last commit (HEAD). It shows the changes that are ready to be included in the next commit.
## Step 2 · A commit hook the whole team shares

**What the hook did with each message** (write *accepted* or *refused*, and the reason it printed):

| Message | Result |
|---|---|
| `added new event` | Refused – does not follow Conventional Commits format |
| `Feat: add an event` | efused – commit type must be lowercase. |
| `feat(events): add a long list of every single event that the cloud club is planning for this term` | single event that the cloud club is planning for this term

Refused – first line has 97 characters, exceeding the 72-character limit. |
| `fix(events): sort events by day` | 

Accepted – follows the required format and is within 72 characters. |

**`git ls-files -s .githooks`:**

```text
100755 1bd66ae228ac77c112a4e138bb0148065907dd3b 0 .githooks/commit-msg
100755 52b8328685658966d1d8ab9d82f68bd1b5d1072b 0 .githooks/pre-commit
```

**In your own words: why does a teammate who clones your repository not get your hooks automatically, and what one command do they need to run?**
Git hooks are normally stored in the .git/hooks directory, which is not included in Git commits. Therefore, when a teammate clones the repository, Git does not automatically install or activate the shared hooks. The hooks are stored in the committed .githooks directory, so the teammate must run git config core.hooksPath .githooks to tell Git to use them.

## Step 3 · A teammate pushes first

**The error `git push` printed when it was rejected:**

```text
My push was rejected because my teammate had already pushed a new commit to GitHub that was not present in my local repository. Git rejected my push to prevent overwriting my teammate's work. After running git pull, Git found that both of us had modified the same line in events.py, so it could not automatically decide which change to keep. I manually resolved the conflict by combining both changes.
```

**The conflict as Git left it in `events.py` (with the marker lines):**

```text
<<<<<<< HEAD
    ("Thu", "Placement talk"),
||||||| 4c819c9
    ("Wed", "Placement talk"),
=======
    ("Wed", "Placement talk","10 am","Room 101"),
>>>>>>> 7222e453464f8f37b54dd6548dbbc010ae2b6d1c
```

**`git log --oneline --graph -5` after you pushed the merge:**

```text
git log --oneline --graph -5
./scripts/check.sh step3
*   cb1dc27 (HEAD -> main, origin/main, origin/HEAD) Merge branch 'main' of https://github.com/sangramshitole07/cce5051-lab01-261100660022
|\  
| * 7222e45 feat(events): add time and room for the placement talk
* | 6498407 fix(events): move the placement talk to thursday
|/  
* 4c819c9 docs(summary): add step 2
* dbea451 build: share git hooks with the team
```

**In your own words: why was your push rejected, and why did `git pull` stop with a conflict instead of merging on its own?**
My push was rejected because my teammate had already pushed a new commit to GitHub that was not present in my local repository. Git rejected my push to prevent overwriting my teammate's changes.

When I ran `git pull`, Git downloaded my teammate's changes and tried to merge them with my local changes. Both of us modified the same line in `events.py`, but with different information. Git could not automatically decide which change to keep, so it stopped and reported a merge conflict. I resolved it manually by keeping Thursday from my change and 10 am and Room 101 from my teammate's change.

## Step 4 · A pull request

**Link to your merged pull request:** https://github.com/sangramshitole07/cce5051-lab01-261100660022/pull/1

**Who reviewed it, and what did they ask for?** 
I reviewed my own pull request because I was working alone. I added a review comment asking to add a docstring explaining what the count function returns. I then added the docstring """Return the number of events.""" to the count function, pushed the new commit, and resolved the review conversation.
**`git log --oneline --graph -5` on main after `git pull`:**

```text
*   a468fa5 (HEAD -> main, origin/main, origin/HEAD) Merge pull request #1 from sangramshitole07/feature/count
|\
| * 0c9dc0a docs(events): explain what count returns
| * f3591cd feat(events): show how many events there are
|/
* f7e2c6e docs(summary): add step 3
*   cb1dc27 Merge branch 'main' of https://github.com/sangramshitole07/cce5051-lab01-261100660022
```

## Step 5 · A release, and which workflow you used

**`git show v1.0.0 --stat` (first 12 lines are enough):**

```text
tag v1.0.0
Tagger: sangram <skshitole10@gmail.com>
Date:   Thu Dec 31 15:38:31 2026 +0000

Release 1.0.0

commit c0602b9d9efa306b23c0c59fe9bb7030e4637715 (HEAD -> main, tag: v1.0.0, origin/main, origin/HEAD)
Author: sangram <skshitole10@gmail.com>
Date:   Thu Dec 31 13:31:24 2026 +0000

    docs(summary): add step 4

 LAB01-SUMMARY.md | 14 ++++++++++----
```

**Which workflow did this repository follow today: trunk-based development, GitHub flow or GitFlow? Give two facts from your history that show it.**
We followed GitHub flow. First, we created a short-lived feature branch named feature/count instead of developing the feature directly on main. Second, we created Pull Request #1, reviewed the code, added a documentation fix in a second commit, and merged the pull request into main.

**A team ships a desktop app once every three months, and shops keep using old versions for a year. Which workflow would you choose for them, and why?**
I would choose GitFlow because the desktop application has planned releases every three months and multiple older versions need to be supported. Separate release branches make it easier to maintain older versions and provide bug fixes without affecting the latest development work.

## Step 6 · Self-check

**Output of `./scripts/check.sh all`:**

```text

== Setup
  [PASS] this folder is a Git repository with a GitHub remote named origin
  [PASS] user.name and user.email are set
  [PASS] git pull is set to merge (pull.rebase false)
== Step 1 · Commits that tell a story
  [PASS] the typo is fixed: events.py says Hackathon kick-off
  [PASS] a fix commit and a feat commit exist
  [PASS] .gitignore lists .env
  [PASS] .env was never committed
== Step 2 · A commit hook the whole team shares
  [PASS] core.hooksPath is .githooks
  [PASS] .githooks/commit-msg is committed as executable (100755)
  [PASS] .githooks/pre-commit is committed as executable (100755)
  [PASS] .gitattributes forces LF line endings for the hooks
  [PASS] README.md tells teammates to run git config core.hooksPath .githooks
  [PASS] commit-msg refuses: added new event
  [PASS] commit-msg refuses a subject longer than 72 characters
  [PASS] commit-msg accepts: fix(events): sort events by day
  [PASS] commit-msg accepts Git's own merge messages
  [PASS] pre-commit refuses a staged .env file
== Step 3 · A teammate pushes first
  [PASS] main has a merge commit that joined two changes to events.py
  [PASS] events.py has no conflict markers left
  [PASS] the resolved line keeps both changes: Thu and Room 101
  [PASS] python3 events.py still runs
== Step 4 · A pull request
  [PASS] main has the merge commit from your pull request
  [PASS] a pull request had at least two commits (your change and the review fix)
  [PASS] events.py has a count function with a docstring
  [PASS] main is the only local branch left
  [PASS] no deleted GitHub branches are still listed (git fetch --prune)
== Step 5 · A release
  [PASS] the tag v1.0.0 exists and is annotated
  [PASS] v1.0.0 is on a commit of main
  [PASS] v1.0.0 is pushed to GitHub
== Whole history
  [PASS] every commit message follows the rules (Git's own Merge/Revert messages are allowed)
  [PASS] nothing left uncommitted
  [PASS] main on GitHub is the same as your main (everything pushed)
== LAB01-SUMMARY.md
  [PASS] no TODO left

33 passed, 0 failed
```

---

## If you finished early (optional)

<!-- Delete this section if you did not do it. -->

**Stretch A · main is protected. The error a direct `git push` to main printed:**

```text

```

**Stretch B · the commit `git revert` made, and why revert suits a branch others already pulled:**
- Found the original commit: `922ef88` (`feat(events): add the open source sprint`).
- Created branch: `fix/cancel-sprint`.
- Reverted the commit using `git revert`.
- Revert commit: `a114d05`.
- Added the reason: `The sprint was cancelled.`
- Verified that the Saturday event was removed and the count became 3 events.
- Pushed the branch and merged PR #2 into `main`.
- Deleted the remote and local feature branch.

## Use of AI tools

<!-- Say which tool you used and for what, or write "None". -->
ChatGPT was used to understand the lab instructions, explain Git commands, troubleshoot Git configuration and merge conflicts, and help complete the LAB01-SUMMARY.md documentation. I executed the commands, performed the practical exercises, and verified the results myself.
