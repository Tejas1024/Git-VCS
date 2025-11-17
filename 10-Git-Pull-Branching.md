# Page 10 – Git Pull & Branching

## 1. Pull
Get latest changes from remote:
git pull origin main
git pull origin master

 
Allow unrelated histories:
git pull origin master --allow-unrelated-histories

 

## 2. Branching
Create separate lines of development for features, fixes, releases. All without disturbing main codebase.

Diagram:
- Master/Main: C1, C2, C3, C4 (stable)
- Feature Branch: a1, a2, a3
- Hotfix Branch: urgent bug fix
- Release Branch: final release prep
