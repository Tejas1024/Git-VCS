# Page 9 – Commit, Remote Repo, Push

## 1. Commit
Save staged changes into local repo:
git commit -m "Added login feature"

 

## 2. View Commit History
git log
git log --oneline

 

## 3. Connect Local ↔ Remote Repo
Connect:
git remote add origin https://github.com/user/repo.git

 
Check:
git remote -v

 
Remove:
git remote remove origin

 

## 4. Push to Remote
Upload commits:
git push origin main

 
or
git push origin master