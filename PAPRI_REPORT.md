# Papri report

App: https://github.com/gapeva/applaude
Test #69, 07 December 2026.

## In short

- Health score: 88 out of 100.
- Problems found: 2 (0 must fix now, 2 fix soon, 0 nice to fix).
- Fixed by Papri: 0.
- Still open: 2.

## What Papri changed

Nothing yet. Papri changes your code only after you accept a fix and save it to GitHub.

## Every problem

## 1. Some packages have known security holes (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:3000/
- What happened: 6 packages your app installs have published security problems (worst hole: unknown). Updating them closes the holes.
- Suggested fix: The root requirements.txt listed vulnerable package versions. Updating each to the safe versions listed in the evidence resolves the security issues.
- Files: requirements.txt
- Status: being saved

## 2. The page itself answers 404 (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:3000/
- What happened: GET http://127.0.0.1:3000/ 404
- Suggested fix: The index route returned a 404 because it tried to serve the frontend file using a relative path that didn’t resolve correctly. The path was built relative to the location of main.py, but when the ASGI app ran, the working directory differed, so the file wasn’t found. The fix changes the path cons
- Files: backend/main.py
- Status: suggested, waiting for you

## What to do next

- Fix the 2 serious problems first: open them in Fixes and code and ask Papri for a fix.
- Test again after your next change, so new problems are caught early.

## Ready for more users?

Not yet: serious problems are still open. Fix them before you invite many users.
