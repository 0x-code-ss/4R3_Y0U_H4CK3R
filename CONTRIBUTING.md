# How to submit

## 1. Get the repo (only the first time)
1. Click **Fork** (top right of this page).
2. On your computer:
```
git clone https://github.com/YOUR-USERNAME/4R3_Y0U_H4CK3R.git
cd 4R3_Y0U_H4CK3R
git remote add upstream https://github.com/opencodeiiita/4R3_Y0U_H4CK3R.git
```

## 2. For every task
```
git checkout main
git pull upstream main
git checkout -b task-03
```
Now add your file (see below). Then:
```
git add .
git commit -m "Task 03"
git push origin task-03
```
Go to your fork on GitHub and click **Compare & pull request**.
**The first line of your PR must be:** `Issue: #` followed by the issue number.

## 3. Where your files go
Everything you make goes in **your own folder**:
```
CONTRIBUTORS/
  your-username/
    your-username.md    <- task 01
    02.md               <- task 02
    03.md               <- task 03 ... and so on
```
Look at `CONTRIBUTORS/octocat/` for an example.

## 4. Your answer code (never send the flag!)
When you find a flag, turn it into your answer code:
```
echo -n 'H4CK3R{the_flag}:your-username' | sha256sum
```
- write your username in **small letters**
- don't forget the `-n`
- copy the long code it prints into your file

Everyone's code is different, so copying someone else's won't work. 😉

Also paste a **screenshot of your terminal** into the PR description (just drag the image in).

## Need help?
Ask on the Discord channel. Ask for **hints**, never answers.
