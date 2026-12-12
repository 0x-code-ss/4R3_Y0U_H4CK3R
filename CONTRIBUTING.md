# Contributing

## Every time
```bash
git clone https://github.com/<your-username>/4R3_Y0U_H4CK3R.git   # your fork
cd 4R3_Y0U_H4CK3R
git remote add upstream https://github.com/opencodeiiita/4R3_Y0U_H4CK3R.git   # once
git pull upstream main                     # get the latest
git checkout -b 03-<your-username>         # one branch per issue
# ... add your file ...
git add CONTRIBUTORS/<your-username>/
git commit -m "Solve 03"
git push -u origin 03-<your-username>
```
Open a pull request. **The first line of the PR description must be:** `Issue: #<GitHub issue number>`

## Where files go
```
CONTRIBUTORS/<username>/<username>.md        your profile (issue 01)
CONTRIBUTORS/<username>/<DOMAIN>/<id>.md     one file per challenge, e.g. 01_LINUX/03.md
```
Domains: `00_START 01_LINUX 02_NETWORKING 03_CRYPTO 04_WEB 05_OSINT 06_FORENSICS 07_REVERSING 08_PWN 09_FINALE`

- Folder name = your exact GitHub username
- File names = two-digit issue id, lowercase `.md` (e.g. `03.md`)
- Templates: `CONTRIBUTORS/_TEMPLATE/` - example: `CONTRIBUTORS/octocat/`

## Submitting a challenge - NEVER commit the flag
```bash
echo -n 'H4CK3R{the_flag_you_found}:your-username-in-lowercase' | sha256sum
```
Copy the 64 characters into `flag_hash`. Don't forget `-n`.
Paste a screenshot of **your** terminal (your username visible) into the PR description.

## Rules
- One issue per PR. Fix review comments in the **same** PR.
- Only change your own folder unless the issue says otherwise.
- First-come issues: comment `/claim`, wait to be assigned, PR within 48 h.
- Be kind. Spam and copying are penalised.
