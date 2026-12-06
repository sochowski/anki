# Testing the macOS Bluetooth permission

These are notes for testing the one-line change on `macos-bluetooth-permission`
(`permission.bluetooth` in `qt/installer/app/pyproject.toml`) on a real Mac. The
file lives on its own branch, `macos-bluetooth-test`, so it stays out of the PR.

**Status: untested.** Nobody has run these steps yet. Mark each one ✅ or ❌ in
the results table at the end as you go.

## What we want to show

| # | Claim | How |
|---|---|---|
| 1 | Unmodified Anki crashes on the first CoreBluetooth use (no prompt) | Control run, step 8 |
| 2 | With the key, macOS asks instead, and Bluetooth works after Allow | Steps 6–7 |
| 3 | A plain launch with no Bluetooth use shows no prompt | Step 6 |
| 4 | Pressing "Don't Allow" gives an error, not a crash | Step 7b |
| 5 | Card content can't reach Bluetooth (no Web Bluetooth in the web view) | Step 7c |
| 6 | Library validation lets vendored native modules (pyobjc) load | Steps 2 and 7 |

## Rules (for a person or an agent doing this)

- **Post nothing anywhere:** no issues, PRs, comments or forum posts. Aidan writes and posts those.
- **Don't modify `/Applications/Anki.app`.** Work on a copy on the Desktop.
- **Don't touch the real Anki profile.** Always launch with `-b /tmp/anki-bt-base` (a throwaway folder).
- **Only a person can click macOS's Bluetooth prompt.** An agent stops and asks Aidan to click it.
- Clean up at the end (step 9).

## Steps (macOS 13+, Anki 26.09.x from ankiweb.net)

Write down `sw_vers -productVersion`, the Mac's chip (`uname -m`) and the Anki
version (`defaults read /Applications/Anki.app/Contents/Info.plist CFBundleShortVersionString`).

1. **Copy Anki.**
   ```sh
   cp -R /Applications/Anki.app ~/Desktop/AnkiBT.app
   xattr -dr com.apple.quarantine ~/Desktop/AnkiBT.app
   ```
2. **Save Anki's entitlements** and check for library validation:
   ```sh
   codesign -d --entitlements :- /Applications/Anki.app > ~/Desktop/anki-ent.plist
   grep -A1 -E 'disable-library-validation|device\.|audio-input|camera' ~/Desktop/anki-ent.plist
   ```
   Write down whether `com.apple.security.cs.disable-library-validation` is `true`.
   **This matters beyond the test:** without it, the hardened runtime may refuse to
   load pyobjc's native modules from an add-on folder at all (claim 6).
3. **Add the key to the copy only.** Give the copy its own bundle id, so its
   permission entry doesn't land on your real Anki:
   ```sh
   P=~/Desktop/AnkiBT.app/Contents/Info.plist
   plutil -insert NSBluetoothAlwaysUsageDescription -string "Add-ons may connect to Bluetooth devices." "$P"
   plutil -replace CFBundleIdentifier -string net.ankiweb.bttest "$P"
   ```
4. **Re-sign the copy ad hoc** (editing Info.plist breaks Anki's signature):
   ```sh
   codesign --force --deep --sign - --options runtime --entitlements ~/Desktop/anki-ent.plist ~/Desktop/AnkiBT.app
   codesign --verify --verbose ~/Desktop/AnkiBT.app
   ```
5. **Install bleak** for Anki's Python (3.13) in a separate folder:
   ```sh
   uv pip install --python 3.13 --target ~/Desktop/bt-vendor bleak==3.1.0
   ```
   (No uv? Run `brew install uv`, or `curl -LsSf https://astral.sh/uv/install.sh | sh`.)
6. **Launch the copy with `open`**, not from the terminal: a terminal launch
   charges the permission to Terminal instead of Anki.
   ```sh
   open -n ~/Desktop/AnkiBT.app --args -b /tmp/anki-bt-base
   ```
   Skip the first-run screens. Wait about 30 seconds without doing anything.
   **Expected: no Bluetooth prompt** (claim 3).
7. **Open the debug console** (Cmd+Shift+;) and paste:
   ```python
   import sys, os, asyncio
   sys.path.insert(0, os.path.expanduser("~/Desktop/bt-vendor"))
   from bleak import BleakScanner
   print(len(asyncio.run(BleakScanner.discover(timeout=5))))
   ```
   **a. Allow:** macOS asks, "AnkiBT would like to use Bluetooth", with our text.
   Click **Allow**. Expected: a number of devices prints, and the window freezes
   for 5 s, which is fine (claim 2). If the import fails with a code-signature or
   "library load disallowed" error, note it: that's claim 6 failing.

   **b. Don't Allow:** quit the copy, run `tccutil reset BluetoothAlways net.ankiweb.bttest`,
   relaunch it as in step 6, run the snippet again and click **Don't Allow**.
   Expected: an error such as `BleakBluetoothNotAvailableError` in the console,
   and Anki stays open (claim 4).

   **c. Web Bluetooth:** in the same console, run:
   ```python
   mw.web.evalWithCallback("String(typeof navigator.bluetooth)", print)
   ```
   Expected: `undefined` (claim 5). If it prints `object`, stop and note it:
   card content could then try to use Bluetooth, and Anki will want to know.
8. **Control: unmodified Anki.** Quit the copy and run steps 6–7a on the real app
   with the same throwaway folder:
   ```sh
   open -n /Applications/Anki.app --args -b /tmp/anki-bt-base
   ```
   Expected: Anki quits as soon as the scan starts, with no prompt (claim 1).
   Copy the crash reason for the issue:
   ```sh
   ls -t ~/Library/Logs/DiagnosticReports/ | head -3
   grep -h -m3 -i -E "NSBluetoothAlways|privacy-sensitive" ~/Library/Logs/DiagnosticReports/*nki*.ips
   ```
   (Or Console.app → Crash Reports.)
9. **Clean up.**
   ```sh
   tccutil reset BluetoothAlways net.ankiweb.bttest
   rm -rf ~/Desktop/AnkiBT.app ~/Desktop/bt-vendor ~/Desktop/anki-ent.plist /tmp/anki-bt-base
   ```

## Optional: build Anki from the branch

This is the real change end to end, with no Info.plist editing. It's heavy (Xcode,
Homebrew `git` and `rsync`, and the first build takes a long time); see `docs/mac.md`.
```sh
git clone https://github.com/sochowski/anki.git && cd anki
git switch macos-bluetooth-permission
./ninja installer
```
Then find the built `.app` and check `plutil -p …/Contents/Info.plist | grep -i bluetooth`
and `codesign -d --entitlements :- …app`. Repeat steps 6–7 with it. Untested; the
output path and signing may differ.

## Results

| # | Result | Notes (versions, the exact crash line, errors) |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
