# Notes: `PUT /users/:id`

## Plan
Add `updateUser` to `db/store.js`, add the route in `routes/users.js` (404 for an unknown id, then validation, then update), and add tests for cases the provided ones don't cover. Both fields are required because PUT replaces the user; each must be a non-blank string, values are trimmed, and the email gets a simple `x@y.z` check. The plan was approved without edits.

## Model
Claude Sonnet 5.6. The change is small: one store function and one route, following a pattern already in the code, with the expected behavior spelled out by the provided tests. It needs no large refactor or open-ended design, so I didn't switch to a larger model such as Opus.

## Commits
1. The store function and route, which make up the feature.
2. The extra validation tests, so they can be reviewed separately from the behavior.
3. These notes, written after the review.
4. The fix for malformed JSON found in review, with its test.
5. An update to these notes to record that fix.

## Review
`/code-review` (medium) found no functional bug in the new handler or store function. Its one required fix was this file, which was still missing. I then sent edge-case requests to the app to check the findings. The not-found path and field validation behaved as intended.

Fixed: malformed JSON got Express's HTML error page with a stack trace, so `PUT` did not return a clear error. It now returns 400 with `{ "error": ... }`.

Left unchanged as outside this change:

- `POST /users` validates less strictly than PUT, so it can store a user that PUT would reject.
- Ids such as `0x1` or `1.0` are accepted, the same as on `GET /users/:id`.
