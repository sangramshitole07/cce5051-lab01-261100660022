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
TODO
```

**The conflict as Git left it in `events.py` (with the marker lines):**

```text
TODO
```

**`git log --oneline --graph -5` after you pushed the merge:**

```text
TODO
```

**In your own words: why was your push rejected, and why did `git pull` stop with a conflict instead of merging on its own?**
TODO

## Step 4 · A pull request

**Link to your merged pull request:** TODO

**Who reviewed it, and what did they ask for?** TODO

**`git log --oneline --graph -5` on main after `git pull`:**

```text
TODO
```

## Step 5 · A release, and which workflow you used

**`git show v1.0.0 --stat` (first 12 lines are enough):**

```text
TODO
```

**Which workflow did this repository follow today: trunk-based development, GitHub flow or GitFlow? Give two facts from your history that show it.**
TODO

**A team ships a desktop app once every three months, and shops keep using old versions for a year. Which workflow would you choose for them, and why?**
TODO

## Step 6 · Self-check

**Output of `./scripts/check.sh all`:**

```text
TODO
```

---

## If you finished early (optional)

<!-- Delete this section if you did not do it. -->

**Stretch A · main is protected. The error a direct `git push` to main printed:**

```text
TODO
```

**Stretch B · the commit `git revert` made, and why revert suits a branch others already pulled:**
TODO

## Use of AI tools

<!-- Say which tool you used and for what, or write "None". -->
TODO
