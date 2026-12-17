# Git_Commands
02) mkdir BranchExperiment
cd BranchExperiment
git init
echo "# Branch Experiment" > README.md
git add README.md
git commit -m "Initial commit"
git branch -M master
git branch feature-branch
git checkout feature-branch
echo "This is a new feature" > feature.txt
git add feature.txt
git commit -m "Add feature"
git checkout master
git merge feature-branch
git branch
git log --oneline --all

03) mkdir GitStashLab
cd GitStashLab
git init
git branch
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
echo "Welcome to Git Stash Lab" > index.html
git status
git add index.html
git commit -m "Initial commit"
git switch -c feature-branch
git branch
echo "This is my temporary feature" >> index.html
git status
git stash push -u -m "My temporary changes"
git status
git stash list
git switch master
git branch
git switch feature-branch
git stash apply
git status
cat index.html
git stash list

05)git clone https://github.com/username/GitCollaborationLab.git
cd GitCollaborationLab
git remote -v
git branch
git checkout -b feature
echo "Local changes by Student A" > student.txt
git add student.txt
git commit -m "Added student information"
git fetch origin
git branch -r
git checkout feature
git rebase origin/main
git status
git log --oneline --graph --all
git push -u origin feature

06) mkdir gitlab
cd gitlab
mkdir exp6
cd exp6
git init
git branch
git status
echo "first line from main branch" >> main.txt
cat main.txt
git add main.txt
git status
git commit -m "initial commit on main branch"
git branch
git branch feature-branch
git branch
git checkout feature-branch
git branch
echo "first line in feature branch" >> feature.txt
git add feature.txt
git commit -m "added feature.txt to feature branch"
git status
git log
git switch master
git merge -m "merge feature branch to master branch" feature-branch

07) pwd
mkdir exp07
cd exp07
git init
git branch
echo "first line in first file" >> first.txt
git add first.txt
git commit -m "first commit in master branch"
git branch
git tag v1.0
git tag
echo "this is new feature added to application" >> second.txt
git add second.txt
git commit -m "this is second commit in master"
git tag v1.1
git tag
echo "this is third file" >> third.txt
git add third.txt
git commit -m "its third commit in master"
git tag v1.2
git tag
git tag -d v1.2
git tag
git show v1.0
git remote add origin https://github.com/YOUR-USERNAME/exp07.git
git push -u origin master

08) mkdir cherrypicklab
cd cherrypicklab
git init
git config user.name "BEC"
git config user.email "BEC@gmail.com"
echo "Initial Project" >> project.txt
git add project.txt
git commit -m "Initial commit"
git switch -c source-branch
echo "Feature A" >> project.txt
git add project.txt
git commit -m "Add feature A"
echo "Feature B" >> project.txt
git add project.txt
git commit -m "Add feature B"
echo "Feature C" >> project.txt
git add project.txt
git commit -m "Add feature C"
git log --oneline
git switch master
git log --oneline
git cherry-pick <commit-hash-1>..<commit-hash-2>
git log --oneline --graph --all
git show --no-patch <new-commit-hash>
git log -1 <new-commit-hash>
git show --oneline <new-commit-hash>

09) mkdir cherrypicklab
cd cherrypicklab
git init
git config user.name "BEC"
git config user.email "BEC@gmail.com"
echo "Initial Project" >> project.txt
git add project.txt
git commit -m "Initial commit"
git switch -c source-branch
echo "Feature A" >> project.txt
git add project.txt
git commit -m "Add feature A"
echo "Feature B" >> project.txt
git add project.txt
git commit -m "Add feature B"
echo "Feature C" >> project.txt
git add project.txt
git commit -m "Add feature C"
git log --oneline
git switch master
git log --oneline
git cherry-pick <commit-hash-1>^..<commit-hash-2>
git log --oneline --graph --all
git show --no-patch <commit-ID>
git log -1 <commit-ID>
git show --oneline <commit-ID>
git show --no-patch --format=fuller <commit-ID>
git log -1 --oneline <commit-ID>
git show -s --format="%H%n%an%n%ae%n%ad%n%s" <commit-ID>
git show <commit-ID>
git show --stat <commit-ID>
git show --pretty=raw <commit-ID>
git diff <commit-ID>^ <commit-ID>
git log --oneline

10) mkdir gitauthorlab
cd gitauthorlab
git init
git config user.name "JohnDoe"
git config user.email "johndoe@example.com"
git config user.name
git config user.email
echo "Git History Analysis" >> project.txt
git add project.txt
git commit -m "Initial project setup"
pwd
echo "Learning Git Commands" >> project.txt
git add project.txt
git commit -m "Add git"
echo "Understanding git history" >> project.txt
git add project.txt
git commit -m "Add git history details"
git log --oneline
git log --author="JohnDoe"
git log --since="2026-01-01" --until="2026-01-01"
git log --since="2025-01-01" --until="2026-01-01"
git log --since="2025-01-01" --until="2027-01-01"

11) mkdir gitauthorlab
cd gitauthorlab
git init
git config user.name "JohnDoe"
git config user.email "johndoe@example.com"
git config user.name
git config user.email
echo "Git History Analysis" >> project.txt
git add project.txt
git commit -m "Initial project setup"
pwd
echo "Learning Git commands" >> project.txt
git add project.txt
git commit -m "Add git"
echo "understanding git history" >> project.txt
git add project.txt
git commit -m "Add git history details"
git log --oneline
git log --author="JohnDoe"
git log --since="2026-01-01" --until="2026-01-01"
git log --since="2025-01-01" --until="2026-01-01"
git log --since="2025-01-01" --until="2027-01-01"
git log -S "Git"
git log -S "Git" -p

12) mkdir studentmanagement
cd studentmanagement
git init
touch student.txt
echo "Name : Rahul" >> student.txt
echo "USN : 123" >> student.txt
echo "Department : ISE" >> student.txt
git status
git add student.txt
git commit -m "Initial student details"
cat student.txt
echo "Department : CSE" >> student.txt
cat student.txt
git add student.txt
git commit -m "update student department"
git log --oneline
git show <initial-commit-hash>
git show <second-commit-hash>
git revert <second-commit-hash>
cat student.txt
