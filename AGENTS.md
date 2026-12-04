# Working on Airtable

Airtable, a Swell integration app: sync Swell orders, customers, products and more to Airtable. See README.md for its layout and local development.

## Releases

This repository is the source of Airtable on the Swell App Store. Swell releases it from main: merging to main is the release.

### Contributing to this repository

- You can always run `swell app push` to try a change: it makes a development version on the store you push to (for Swell's copy, the `swell-apps` store), which doesn't affect versions or releases. Never run `swell app version` or `swell app release` against Swell's copy of the app: Swell makes and releases versions after every merge to main.
- Write release notes in `RELEASE_NOTES.md` at the root of this repo, in the same pull request as the change. Say what changed for merchants, in plain words. Add your lines to what's already there; don't replace another change's notes.
- The first line is the version's short description. The whole file becomes the release notes on the app's Swell App Store page. For example:

  ```
  A cart drawer that shows the total while it updates.

  - **Cart drawer.** Items appear in the cart at once, and only the total and Checkout show they're loading.
  ```

- Swell makes a new version only when `RELEASE_NOTES.md` has notes, then empties the file. A change merchants don't see (comments, tests, internal docs) leaves it empty and makes no new version.
- Swell owns the version number. Don't change `version` in swell.json.

### Running your own copy

If you forked this app to run it on your own store, you release it yourself:

- Push and release with `swell app push`, `swell app version` and `swell app release`, and manage `version` in swell.json.
- `RELEASE_NOTES.md` is only for Swell's releases. Use `swell app version -m` for your own notes.

## Commits and pull requests

- Update to the latest main before you start, so your change goes on top without a merge.
- Name each commit and pull request for what it changes, e.g. "Cart drawer: show the total while it updates".
- No bookkeeping commits ("Merge the release commit", "bump version"). If a merge can't be avoided, its message names the change it brings in.

## Project notes

- **App ID:** airtable
- **Project:** Swell integration app (generic, no extensions) that syncs orders (+ line items), customers, products (+ variants), subscriptions, coupons and categories to Airtable. `functions/record-events.ts` upserts records live (merged on the `Swell ID` column; child rows linked to parent rows). Optional write-back: columns with `writeTo` in `tables.ts` are polled every minute by `functions/pull-edits.ts` (cron, logic in `functions/lib/pull.ts`, state per table in `apps/airtable/pulls`) and written to Swell when they differ. Sync jobs in `apps/airtable/syncs` (`test`, `setup`, `backfill`) run step by step in `functions/sync-run.ts`. Column mappings live in `functions/lib/tables.ts`, the Airtable client and schema logic in `functions/lib/airtable.ts`. Retryable job errors set `waiting` + `date_retry`; `functions/sync-retry.ts` (model schedule) resumes them.
- **Rules:** credentials and options only in `settings/airtable.json`. Every function has vitest unit tests. Keep README.md current.
- **Tools:** Swell skills, Swell CLI. In Git Bash set `MSYS_NO_PATHCONV=1` before `swell api` calls with `/` paths.
