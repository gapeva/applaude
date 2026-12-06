# Papri report

App: https://github.com/gapeva/applaude
Test #67, 06 December 2026.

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
- Suggested fix: All listed packages in requirements.txt are already pinned to the safe versions indicated in the evidence, so no changes are needed.
- Status: no fix could be suggested

## 2. The page itself answers 404 (major)

- How urgent: fix soon.
- Page: http://127.0.0.1:3000/
- What happened: GET http://127.0.0.1:3000/ 404
- Suggested fix: The root route was duplicated with a health route decorator, causing FastAPI to register the wrong handler for ‘/’, leading to a 404. The fix removes the duplicate ‘/health’ decorator from the index handler and defines a separate health endpoint.
- Files: backend/main.py
- Status: being saved

## What to do next

- Fix the 2 serious problems first: open them in Fixes and code and ask Papri for a fix.
- Test again after your next change, so new problems are caught early.

## Ready for more users?

Not yet: serious problems are still open. Fix them before you invite many users.
