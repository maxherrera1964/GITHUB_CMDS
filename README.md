# GITHUB_CMDS
# Clone a repo (download to local)
git clone https://github.com/username/repo.git
cd repo

# Check status
git status

# Create a new branch
git checkout -b feature‑xyz

# Stage changes
git add .

# Commit
git commit -m "Add feature xyz"

# Push branch to GitHub
git push -u origin feature‑xyz

# Open a PR on GitHub (via UI) to merge into main


# Undo last local  commit - Use when you want to edit the commit message or add more files
git reset --soft Head~1    
(keep changes)

# Undo last local commit - The commit was a mistake and you don't need the changes
(discard changes)

#Revert a merged PR on Github - creates a new commit that undoes the changes, prserving history
git revert <commit-sha>


Example
# 1 Clone & Explore
git clone https://github.com/octocat/Hello-World.git
cd Hello-World
git log --oneline   # view recent commits

# 2 Make a change
git clone https://github.com/octocat/Hello-World.git
cd Hello-World
git log --oneline   # view recent commits

# 3 push & open PR
git push -u origin main

# 4 Rollback Example
git revert HEAD   # creates a new commit that undoes the bad change
git push


Interactive Tutorial
https://learngitbranching.js.org/

Video crash course 
https://www.youtube.com/watch?v=SWYqp7iY_Tc

Cheat Sheet(PDF)
https://education.github.com/git-cheat-sheet-education.pdf




