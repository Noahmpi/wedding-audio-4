# Quality and release checks

This repository publishes audio. Preserve existing links when adding or replacing files.

## Pull requests

Branch from the current default branch. Keep the change focused and add a regression test for a bug fix. Wait for Quality checks and the applicable project checks on the latest commit. Re-run them after resolving conflicts. Investigate failures and skipped jobs before merging.

The workflow checks the diff, workflow syntax, case collisions, file types and sizes. It checks for a positive duration and decodes every audio track from start to finish. Removing a published file path fails the check. Keep a compatible copy at the original URL.

## Release and recovery

Open a changed URL after publication and verify playback and seeking. Restore the previous file at the original path with a revert if it fails.

Report the commit, the checks run and any steps that did not run in the pull request. Keep credentials, private fixtures and production data out of test logs and screenshots.

## Review requirements

- Demonstrate the changed behavior with a reproducible regression test. Check a normal result, a boundary and a failure. A bug fix should fail against the old code. Include the test path and command in the pull request.
- Run the project's applicable type, lint, unused code, duplication, test and production build checks. Investigate any missing tool or empty suite. Check the production artifact size independently of the source limit. Keep failures visible.
- Exercise affected screens at phone and desktop widths. Verify interaction, loading, empty and error states. Use local fixtures for external services. For data changes, verify access boundaries and forward migrations against a disposable database.
- The automated change review rejects newly focused or disabled tests, constant assertions, blanket suppressions and changes to published migrations. Keep existing coverage when refactoring. Record the release check and rollback procedure before merging.

Review focus for this project

Check full track decoding, positive duration and stable published URLs.
