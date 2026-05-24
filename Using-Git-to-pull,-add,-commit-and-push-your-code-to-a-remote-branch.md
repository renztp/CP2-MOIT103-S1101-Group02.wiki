## Git Workflow: Developing a New Ticket

This guide outlines the standard workflow for working on a new ticket, pushing your changes, updating your branch with the latest main code, and submitting a Pull Request (PR) for review.



## Phase 1: Saving and Pushing Your Work
Once you have finished writing the code for your ticket on your local feature branch, stage your files, commit them with a descriptive message, and push them to GitHub.

```bash
# 1. Stage all changes
git add .

# 2. Record your milestone with a message
git commit -m "feat: implement user authentication for ticket #123"

# 3. Push your branch to the remote server
git push origin your-branch-name
```

## Phase 2: Syncing with Main (Rebasing)
Before opening a Pull Request, you must pull the latest changes from the main branch. We use rebasing to keep our git history clean and linear. This moves your custom changes so they sit cleanly on top of the latest official tree.

Run the following command while inside your feature branch:
```bash
git pull --rebase origin main
```
Note on Conflicts: If another developer edited the same lines of code while you were working, Git will pause here and ask you to resolve any conflicts. Once resolved, run git rebase --continue.

## Phase 3: Marking the Rebase & Pushing
After successfully rebasing, you can optionally append a marker to your history to explicitly show the branch was updated.

1. (Optional) Add an Empty Commit
```bash
git commit --allow-empty -m "chore: rebased with origin main"
```

2. Force Push Your Changes
Because rebasing rewrites your branch's history, Git will warn you that your local branch has diverged from the remote server. This is completely expected. You can safely force-push to update GitHub:
```bash
git push -f origin your-branch-name
```

## Phase 4: Creating the Pull Request (PR)
Now that your code is updated and live on GitHub, it's time to get it reviewed by the team.
1. Open GitHub in your browser and navigate to the project repository.
2. Look for the yellow banner at the top that says "Compare & pull request" for your recently pushed branch (or go to the Pull Requests tab and click New Pull Request).
3. Select your feature branch to merge into main.
4. Fill out the PR template with a clear description of your changes and link it to your ticket number.
5. Assign reviewers from your team to look over your code!

