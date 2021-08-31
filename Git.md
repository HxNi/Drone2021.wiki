# Initial Setting
Initial Config
```
git config --global user.email "{email}"
git config --global user.name "{Name}"
```

Clone
```
git clone https://github.com/HxNi/Drone2021
```

Remote Connect
```
git remote add origin https://github.com/HxNi/Drone2021
```
# Push & Pull
## Download
Pull (Remote -> Local)
```
git pull origin main
```
`git pull` = `git fetch; git merge`  
`git pull --rebase` = `git fetch; git rebase`
## Upload  
Add (Local Directory -> Local Staging)  
```
git add .
```
Commit (Local Staging -> Local Repository)
```
git commit -m "{message}"
```
Push (Local Repository -> Remote)
```
git push origin main
```