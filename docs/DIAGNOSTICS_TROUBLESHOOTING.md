# Build Diagnostics Troubleshooting Guide

When running the `build.py` script, you may occasionally run into issues where the diagnostic bundle (`diagnostic/build-*.logd`) is not properly generated or causes validation failures in CI.

This guide helps you resolve the most common diagnostic errors.

## 1. Missing `.logd` and `.json` artifacts in PR
**Error:** `This PR must include a script-generated encrypted diagnostic/build-<commit>.logd file.`
**Fix:** You must run `python3 build.py` locally on your final commit before pushing. The script will generate the diagnostic bundle in the `diagnostic/` folder. Add and commit these files. Do **not** manually rename or edit them.

## 2. Empty or corrupted `.logd` file
**Error:** `diagnostic_logd is empty. Run python3 build.py; do not hand-edit JSON.`
**Fix:** The build script requires `encryptly` to pack the logs. Make sure you haven't manually created a fake logd file. Re-run `python3 build.py` and commit the actual output.

## 3. "Commit is not an ancestor of PR head"
**Error:** `diagnostic commit XXX is not an ancestor of PR head`
**Fix:** You generated the diagnostic log, but then you made more commits (e.g. `git commit -am "fix typo"`). The diagnostic log name is tied to the commit hash it was generated on. **Solution:** Run `python3 build.py` again, which will generate a new `.logd` file tied to your latest commit, and commit that new file.

## 4. Oversized diagnostic log
**Error:** The script splits the `.logd` file into multiple parts (`-part001.logd`, `-part002.logd`, etc.).
**Fix:** This is normal if your build output is very large. Ensure you commit **all** the parts generated in the `diagnostic/` folder, not just the first one.

## 5. Cleaning up stale diagnostic bundles
**Error:** Your `diagnostic/` folder is cluttered with old `build-*.logd` files.
**Fix:** Run the built-in cleanup tool: `python3 build.py --clean-diagnostics`. This will safely remove old logs while preserving the required stubs (`build-00000000`).
