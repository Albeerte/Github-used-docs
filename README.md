Option 1 — Commit and Push (Simple Update)

Use this if you just improved the project.

1. Stage changes
git add .

2. Commit with version tag in message
git commit -m "Release v2.0 - major improvements"

3. Push to main
git push origin main


Done.
Repository now reflects Version 2 on main.

Option 2 — Proper Versioning with Git Tag (Professional Way)

Use this if you want structured release management.

1. Commit changes
git add .
git commit -m "Prepare release v2.0"

2. Create version tag
git tag -a v2.0 -m "Version 2 release"

3. Push code
git push origin main

4. Push tag
git push origin v2.0


Now GitHub shows a formal release version.

Optional — Create GitHub Release Page

On GitHub:

Go to Releases

Click Draft new release

Select tag v2.0

Add release notes

Publish

This is useful for:

Production apps

Open-source projects

Portfolio work

If You Got "Rejected (fetch first)" Error

That means remote has changes.

Fix it:

git pull origin main --rebase
git push origin main

Professional Workflow Recommendation

If you are building serious projects:

main → production

dev → development

Tag releases (v1.0, v2.0, etc.)

Maintain CHANGELOG.md

Strategic Question

Are you building:

A portfolio project?

A production SaaS?

An open-source framework?

Your versioning strategy should match your long-term objective.

Tell me your project type.
I’ll give you the optimal Git workflow architecture.

give me full documentation of using github push pull ect.
Git & GitHub — Complete Operational Documentation

You use Git to control source code.
You use GitHub to host and collaborate.

This is your structured execution manual.

1. Core Architecture
Git Areas

Working Directory → where you edit files

Staging Area → prepared changes

Local Repository → committed snapshots

Remote Repository → GitHub

Flow:

Edit → Add → Commit → Push → GitHub
GitHub → Pull → Local

2. Initial Setup (One-Time Configuration)
Install Git

https://git-scm.com/downloads

Configure Identity
git config --global user.name "Your Name"
git config --global user.email "your@email.com"


Check:

git config --list

3. Create New Project and Push to GitHub
Step 1 — Initialize Git
git init

Step 2 — Add Files
git add .

Step 3 — Commit
git commit -m "Initial commit"

Step 4 — Connect to GitHub

Create repository on GitHub first.

Then connect:

git remote add origin https://github.com/username/repo.git


Verify:

git remote -v

Step 5 — Push

If first push:

git branch -M main
git push -u origin main


Now project is online.

4. Daily Workflow
Check Status
git status

See Changes
git diff

Add Specific File
git add file.py

Add All Changes
git add .

Commit
git commit -m "Describe what changed"

Push
git push origin main

5. Pull (Sync With GitHub)

Before pushing, always pull:

git pull origin main


If conflict happens:

Edit conflicting file

Remove conflict markers

Then:

git add .
git commit -m "Resolve conflict"
git push origin main

6. Branching (Professional Workflow)
Create Branch
git checkout -b feature-login

Switch Branch
git checkout main

Push Branch
git push origin feature-login

Merge Branch (after review)
git checkout main
git merge feature-login


Then:

git push origin main

7. Clone Existing Repository
git clone https://github.com/username/repo.git


This creates folder with project.

8. Versioning With Tags
Create Tag
git tag -a v1.0 -m "Release version 1.0"

Push Tag
git push origin v1.0

Push All Tags
git push --tags

9. Undo & Recovery
Undo Last Commit (Keep Changes)
git reset --soft HEAD~1

Undo Last Commit (Delete Changes)
git reset --hard HEAD~1

Restore File
git restore file.py

10. Fix Push Rejected Error

If you see:

rejected (fetch first)


Run:

git pull origin main --rebase
git push origin main

11. Git Log & History
View History
git log


Compact view:

git log --oneline


Graph view:

git log --graph --oneline --all

12. Professional Repository Structure

Recommended:

project/
│
├── src/
├── tests/
├── .gitignore
├── README.md
├── requirements.txt
└── CHANGELOG.md

13. .gitignore Example (Python)
__pycache__/
*.pyc
venv/
.env


Create it before first push.

14. SSH Authentication (Recommended)

Generate key:

ssh-keygen -t ed25519 -C "your@email.com"


Add key to GitHub:
Settings → SSH Keys

Test:

ssh -T git@github.com


Use SSH remote:

git remote set-url origin git@github.com:username/repo.git


More secure than HTTPS.

15. Pull Request Workflow (Team Environment)

Create branch

Push branch

Open Pull Request on GitHub

Review

Merge

Enterprise teams never push directly to main.

16. Advanced Commands
Fetch (without merge)
git fetch origin

Rebase
git rebase main

Stash Changes
git stash
git stash pop

17. Strategic Best Practices

You should:

Commit small logical changes

Write clear commit messages

Pull before push

Use branches for features

Tag releases

Never commit secrets

18. Official Documentation

Git Official:
https://git-scm.com/docs

GitHub Docs:
https://docs.github.com/en

Atlassian Git Tutorial:
https://www.atlassian.com/git/tutorials

Pro Git Book (Free):
https://git-scm.com/book/en/v2
