# Quality and release checks

This repository publishes audio. Preserve existing links when adding or replacing files.

## Pull requests

Branch from the current default branch. Keep the change focused and add a regression test for a bug fix. Wait for Quality checks and the applicable project checks on the latest commit. Re-run them after resolving conflicts. Investigate failures and skipped jobs before merging.

The workflow checks the diff, workflow syntax, case collisions, file types and sizes. It decodes the first second of each audio track. Review removal warnings against the pages that link here.

## Release and recovery

Open a changed URL after publication and verify playback and seeking. Restore the previous file at the original path with a revert if it fails.

Report the commit, the checks run and any steps that did not run in the pull request. Keep credentials, private fixtures and production data out of test logs and screenshots.
