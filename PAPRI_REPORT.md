# Papri report

App: https://github.com/gapeva/applaude
Test #69, 07 December 2026.

## In short

- Health score: 88 out of 100.
- Problems found: 2 (0 must fix now, 2 fix soon, 0 nice to fix).
- Fixed by Papri: 1, 0 of them merged into your main branch.
- Still open: 1.

## What Papri changed

- Fixed: Some packages have known security holes.
  - What changed: The root requirements.txt listed vulnerable package versions. Updating each to the safe versions listed in the evidence resolves the security issues.
  - Files changed: requirements.txt
  - Where: branch papri/fixes-test-69-rh4r, pull request 5.
  - Tested: not yet. Press Test this fix.
  - Now: saved on a new branch, with a pull request.

## Every problem

## 1. Some packages have known security holes (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:3000/
- What happened: 6 packages your app installs have published security problems (worst hole: unknown). Updating them closes the holes.
- Suggested fix: The root requirements.txt listed vulnerable package versions. Updating each to the safe versions listed in the evidence resolves the security issues.
- Files: requirements.txt
- Status: saved on a new branch, with a pull request, pull request 5

## 2. The page itself answers 404 (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:3000/
- What happened: GET http://127.0.0.1:3000/ 404
- Suggested fix: The index route returned a 404 because it tried to serve the frontend file using a relative path that didn’t resolve correctly. The path was built relative to the location of main.py, but when the ASGI app ran, the working directory differed, so the file wasn’t found. The fix changes the path cons
- Files: backend/main.py
- Status: being saved

## What to do next

- Fix the 1 serious problem first: open them in Fixes and code and ask Papri for a fix.
- Test the 1 saved fix: press Test this fix.
- Test again after your next change, so new problems are caught early.

## Ready for more users?

Not yet: serious problems are still open. Fix them before you invite many users.
