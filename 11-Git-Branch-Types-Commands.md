# Page 11 – Types of Branches & Commands

## Types
- Main/Master: base branch, stable code
- Feature: new feature development
- Hotfix: urgent bug fixes
- Release: for releases, final testing

## Branch Commands
List branches:
git branch

text
Create branch:
git branch feature-login

text
Switch branch:
git switch feature-login

 
Create and switch:
git checkout -b feature-login

 
Push branch:
git push origin feature-login

 
Pull branch:
git pull origin main

 
List remote:
git branch -r

 
List all:
git branch -a

 
Delete local:
git branch -d feature-login

 
Delete remote:
git push origin -d feature-login

 
Rename:
git branch -m oldname newname

 