# Trade Scout Updater

This optional desktop app installs the addon and checks for new releases
while WoW is closed. **Check now** runs once. **Check hourly for updates**
looks for releases in the background. One approval updates both the addon
and this desktop app.
The updater works with Python and Tkinter alone. No account or extra
Python packages are required.

**Check for a release first.** Open [public releases](https://github.com/fstal/trade-scout-releases/releases).
Under the latest regular release's **Assets**, look for both
`TradeScout-Updater.pyz` and `TradeScout-X.Y.Z-experimental.zip`.
If there are no releases yet, wait for the first one. If only the addon ZIP
is available, [install manually](../README.md#install-the-addon).
Ignore GitHub's source archives. No GitHub account, token or CLI is needed.

Download the helper from that release in your browser. The commands below
assume it is in Downloads. Verify the publisher and filename before running
it. A helper is executable software. If replacing an older helper, follow
[Already managed](#prepare-the-game-folder) first.

## One-time setup

Choose [macOS](#macos) or [Windows](#windows). You need write access to
`_forever_` and its `Interface/AddOns` folder. Use the same computer account
you play WoW with. The commands copy the helper to a permanent folder,
install the addon and create a launcher. Keep the helper and Python in place.

### macOS

1. Install [Python for macOS](https://www.python.org/downloads/macos/) with
   Tkinter. Use a current python.org build with Tk 8.6 or newer. The updater window timed out in
   testing with Apple Python 3.9.6 and Tk 8.5.
2. Open a new **Terminal** window. Run each line in order. Close the small
   Tk test window to continue.

   ```sh
   python3 --version
   python3 -m tkinter
   ```

3. Look for `TradeScout-Updater.pyz` and the experimental addon ZIP.
   **Quit WoW.** If switching from a
   manual install, move `Interface/AddOns/TradeScout` outside AddOns as a
   backup. Leave your saves in `WTF`. Set `client` to your own `_forever_` folder.

   ```sh
   mkdir -p "$HOME/TradeScoutUpdater"
   cd "$HOME/TradeScoutUpdater"
   cp -i "$HOME/Downloads/TradeScout-Updater.pyz" .
   client="/Applications/World of Warcraft/_forever_"
   python3 TradeScout-Updater.pyz "$client" check
   ```

4. Look for `Installed` and a version number or `Already installed`.
   [If you see another message](#troubleshooting), fix it before continuing.
   In the same window, run this last command.

   ```sh
   python3 TradeScout-Updater.pyz "$client" install-window
   ```

5. In Finder, choose **Go → Go to Folder**, enter `~/Applications` and
   open **Trade Scout Updater**. [Choose how to update](#trade-scout-updater-window).

### Windows

1. Install [Python for Windows](https://www.python.org/downloads/windows/)
   with Tkinter, `py` and `pythonw.exe`.
   Use Python 3.9 or newer.
2. Open a new **PowerShell** window. Run each line in order. Close the small
   Tk test window to continue.

   ```powershell
   py -3 --version
   py -3 -m tkinter
   ```

3. Look for `TradeScout-Updater.pyz` and the experimental addon ZIP.
   **Quit WoW.** If switching from a
   manual install, move `Interface/AddOns/TradeScout` outside AddOns as a
   backup. Leave your saves in `WTF`. Set `$client` to your own `_forever_` folder.

   ```powershell
   New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\TradeScoutUpdater"
   Set-Location "$env:LOCALAPPDATA\TradeScoutUpdater"
   Copy-Item "$HOME\Downloads\TradeScout-Updater.pyz" .
   $client = 'C:\Program Files (x86)\World of Warcraft\_forever_'
   py -3 TradeScout-Updater.pyz $client check
   ```

4. Look for `Installed` and a version number or `Already installed`.
   [If you see another message](#troubleshooting), fix it before continuing.
   In the same window, run this last command.

   ```powershell
   py -3 TradeScout-Updater.pyz $client install-window
   ```

5. Open **Start**, search for **Trade Scout Updater** and launch it.
   [Choose how to update](#trade-scout-updater-window).

## Prepare the game folder

- Quit WoW. Find the actual `_forever_` folder containing `Interface/AddOns`.
  Your user needs write access to both folders. The updater rejects linked paths.
- **Switching from manual?** Move only `Interface/AddOns/TradeScout` to a
  backup folder outside AddOns. Leave `WTF` in place. The first check
  preserves your saves. If the install fails, you can put the manual folder
  back in the empty slot.
- **Already managed?** Leave the addon and saves in place. If you have
  a helper older than 0.4.0, quit the updater and replace the old
  `TradeScout-Updater.pyz` at its original path once on each computer.
  Keep a backup of that older helper for a rollback across this transition.
  Open the existing launcher and choose **Check now**. For schedules
  created before 0.3.72, turn hourly checks off and back on once so
  they remember **Later**. New installations can skip this step.

Return to step 3 for [macOS](#macos) or [Windows](#windows).

## Trade Scout Updater window

Turn on **Check hourly for updates** or leave it off and use **Check now**.
Closing the window keeps your choice. Turning the switch off removes the
hourly job. A check already in progress can finish.

The initial setup command installs the addon. For upgrades, both kinds of
check open **Trade Scout update** when WoW is closed and a newer release
is available. The dialog shows the installed and available versions.

- **Update** verifies both files from the same release and installs them
  together. The next check or launch uses the new updater at the same path.
  Your shortcut and hourly schedule still work.
- **Later**, Escape or closing the dialog keeps your installed copy.
  Hourly checks skip that release. Use **Check now** to see it again.

**Last check** shows the local time and result. If it says **No checks yet**,
choose **Check now** with WoW closed. Once installed,
[check that the addon loaded](../README.md#3-check-that-it-loaded).

Paired installations also show **Save sync**. Use **Sync and review** to
[resolve competing settings](#conflicts-interruptions-and-recovery).

## Troubleshooting

| What you see | What to do |
| --- | --- |
| `Unmanaged installation` | Back up the manual copy as shown in [Prepare the game folder](#prepare-the-game-folder), then repeat just the `check` command. |
| `WoW is open` | Quit WoW completely and retry, or wait for the next hourly check. |
| `Managed installation changed` | Keep the local files and investigate what changed before trying again. Avoid copying a manual ZIP over a managed install. |
| Command missing or Tk test fails | Reopen Terminal or PowerShell. Check the Python installation in step 1. |
| No public release or asset available | Check Releases for a published version with both files. A login will not help. |
| GitHub request limit reached | Wait an hour. Other users on your network can share your request allowance. |
| Permission denied | Verify your normal account can write to the game and AddOns folders. |

## Checks, pins and rollback

Reopen the helper folder in Terminal or PowerShell and set the client
variable again as in step 3. Replace `check` in that command with an action
below. Rollback becomes available after a second managed release.
**Rollback also restores older saves for all accounts.** The helper keeps a
private copy of your newer saves.

| Action | Result |
| --- | --- |
| `check` | Installs the first release or prompts before upgrading, skips an unchanged or older version and defers if WoW is open. Run again after a failed download or to resume an interrupted replacement. |
| `pin` | Holds the currently installed managed version until you unpin it. Scheduled checks skip the network. |
| `unpin` | Allows a newer version to be offered again. |
| `rollback` | While WoW is closed, archives current account saves, restores the previous managed addon, cached updater and pre-update saves, and pins that version. Works offline. |
| `install-window` | Adds or refreshes the desktop entry for this client. |
| `schedule` | Registers or replaces the per-user hourly check, using absolute paths to Python, the helper and the client. |

On macOS a LaunchAgent runs once at login and then hourly. It exits after each
check. Errors go to `~/Library/Logs/TradeScout-updater.log`. To stop scheduling,
run `launchctl bootout gui/$(id -u)/com.tradescout.updater` and remove
`~/Library/LaunchAgents/com.tradescout.updater.plist`. [Apple’s launchd job guide](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html)

On Windows Task Scheduler runs `pythonw.exe` hourly under the logged-in user
at limited privilege. The task has no console or tray icon. Inspect its last
result with `schtasks /query /tn "Trade Scout updater" /v /fo list`. Run
`check` in PowerShell to see an error directly. Remove the schedule with
`schtasks /delete /tn "Trade Scout updater"`. [Microsoft’s task scheduling reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-create)

## Release and recovery contract

The updater reads the latest regular release from
[`fstal/trade-scout-releases`](https://github.com/fstal/trade-scout-releases/releases)
over HTTPS. Each online check requests release metadata. A new installation
or upgrade also requests the addon ZIP by asset ID. These anonymous requests
expose your IP address to GitHub. They carry no saves or GitHub credentials.
Only approve upgrades if you trust this publisher. GitHub checksums
can detect changed downloads, but a publisher can still issue a new version.

The updater requires an immutable release tagged `vX.Y.Z`. Both downloads
must match their published size and GitHub SHA-256. The helper is executable
Python code from the release publisher. The updater checks its embedded
addon files against the staged addon and checks Python syntax before switching.
The current installer still enforces the supported addon file list, Forever
interface 16001 and save format 1. An incompatible package may require a new
installer. [GitHub release asset metadata](https://docs.github.com/en/rest/releases/assets)

Keep the hidden `.TradeScout-Updater.pyz.versions` folder beside the updater.
It stores verified copies for interrupted installs and offline rollback.
If replacement fails, keep WoW closed, close other updater windows and use
**Check now** to finish the approved update. A rollback to a build older
than 0.4.0 may need the matching older helper restored manually.

The helper verifies its installed files before changing them. For all accounts it
copies the active TradeScout.lua and any TradeScout.lua.bak byte-for-byte. It checks
the active file's serialized format, save identity version, market version and
journal schema. Existing backup files can contain older or unreadable generations
and are preserved verbatim. Ordinary upgrades only read the saves.

The private local archive lives under `_forever_/.trade-scout-updater/`.
Each transaction has a separate directory. For an update, `addon/` holds
the prior installed files and `snapshot.json` identifies the pre-update
save directory relative to the archive root. Its `files.json` records each
account-relative path and SHA-256. A rollback keeps newer saves, including
accounts created since the update, under its own `recovery/` directory.
Replaying an interrupted rollback takes another snapshot before touching
any saves. Keep this archive private. It can contain full account histories
and grows with updates and rollbacks.

Replacement uses two same-volume directory renames under a process lock.
If the second rename fails, the helper puts the old directory back.
A process killed between renames leaves the old tree in the transaction
directory. The next closed-client check repairs the slot and finishes the
journal before looking for another release. WoW process checks run at
replacement boundaries and before individual save writes. WoW launches
independently, so a process check and a filesystem rename cannot be atomic
with game startup.

## Private save handoff

Finish pending handoffs before changing versions. Approve **Update** once
on each computer. Handoff can pause while the two builds differ. It resumes
when both installations match. If a pending handoff names a newer build
after rollback, return to that release before resuming it. If Python or
the helper moved, rerun `sync-schedule` if you use automatic handoff.

The helper pairs one account per managed Forever installation. Use the
same helper, addon build, Google account and OAuth desktop client on both
machines. Each installation needs its own save writer. If the saves already
diverged after cloning an initialized writer, keep both originals for review.
Those allocations can describe different trades with identical identifiers.

### Set up Google Personal mode once

Use this for **your own computers with one Google account**. Google Personal
mode accepts only the account that created the client. It needs no public
website, brand review or weekly test-user consent. Access can still expire
or be revoked. The addon and release checks work without Google.

**Already paired?** Keep your current client. Personal mode cannot be
converted to or from External or Internal. A new project may not see the
old project's snapshots. Keep the original credentials, saves and backups
until you have verified a migration. Signing in again does not migrate a stream.

1. In a browser, check the Google account in the top right of
   [Personal mode setup](https://console.cloud.google.com/auth/overview/personal).
   Use the account you will use on both computers. Choose a dedicated project
   for Trade Scout if offered. Google creates a project on first setup.
2. Under **Application type**, choose **Desktop app**. Leave the AI agent
   option unchecked. Review the terms and, if you agree, accept and choose
   **Continue**. In **OAuth client created**, choose **Download JSON** before
   closing the dialog. You may not be able to download the full secret again.
3. In the [Google API Library](https://console.cloud.google.com/apis/library/drive.googleapis.com),
   check the project selector at the top. In the same project, choose
   **Enable** for Google Drive API if needed. If you see **Manage**, it's enabled.
4. Keep the JSON private and transfer it securely to your other computer.
   Never send it to another player or put it in a repository or release.
   Each computer signs in separately. Never copy the helper's credentials
   folder between machines.

[Google's Personal mode guide](https://support.google.com/cloud/answer/15544987?hl=en)
· [Account and expiry rules](https://support.google.com/cloud/answer/15549945?hl=en)

### Connect once on each machine

The helper opens your browser and receives the result on a local loopback
address. Choose the creator account and check that the requested Drive access
is limited to [private app data](https://developers.google.com/workspace/drive/api/guides/appdata)
(`drive.appdata`). Cancel if the account or permissions look wrong.
`client_user_mismatch` means you need the creator account.

Use a supported python.org Python with a permanent virtual environment. Install
the optional dependencies into the interpreter that runs the helper. Prefix
the actions below with that interpreter, the path to `TradeScout-Updater.pyz`
and the actual client path. For example, on macOS:

```sh
python3 -m venv ~/trade-scout-env
~/trade-scout-env/bin/python -m pip install 'lupa==2.8' 'google-auth-oauthlib>=1.2,<2'
~/trade-scout-env/bin/python TradeScout-Updater.pyz "$client" sync-auth --oauth-client ~/Downloads/desktop-client.json
~/trade-scout-env/bin/python TradeScout-Updater.pyz "$client" sync-accounts
```

On Windows use `py -3 -m venv "$env:LOCALAPPDATA\TradeScoutEnv"` and
`& "$env:LOCALAPPDATA\TradeScoutEnv\Scripts\python.exe"` as the interpreter.
Pass `$client` for the path defined above. Sign-in stores credentials in the
per-client application data folder under **Trade Scout Updater**. Keep the
desktop client JSON and that local folder private. Repeat `sync-auth` to
renew consent.

For the desktop controls, run `install-window` with that same environment
after installing the sync dependencies. This refreshes an existing shortcut.
The environment needs Tkinter as well as the sync packages.

- macOS — `~/trade-scout-env/bin/python TradeScout-Updater.pyz "$client" install-window`
- Windows — `& "$env:LOCALAPPDATA\TradeScoutEnv\Scripts\python.exe" TradeScout-Updater.pyz $client install-window`

1. With WoW closed, run `sync-accounts` and use the exact account label
   from the output. On the first machine run `sync-pair --account "ACCOUNT"`.
   Keep the returned stream ID for the second machine.
2. Run `sync-preview`. Review the local and remote trade counts, combined
   history by economy, trades unique to one input and proven duplicates.
   The `journal` section names ambiguous evidence. When the journal cannot
   be combined, both histories stay available separately. No approval can
   install an incomplete journal.
3. Apply that exact preview with `sync --approval TOKEN`, using the full
   `approval` value from the preview. Changed inputs produce a new preview.
4. On the second machine run `sync-pair --account "ACCOUNT" --stream ID`,
   then repeat the preview and approval there. Run `sync` on the first
   machine to receive the combined history.
5. On each machine run `sync-schedule` for automatic handoff. The separate
   per-user job checks at login and at one-minute intervals, picking up exits
   and wake on its next check. While WoW is open it skips the handoff.
   `sync-unschedule` removes this job. The updater window's hourly switch
   controls release checks independently. Run `sync` for a manual retry.

### Conflicts, interruptions and recovery

**Sync incomplete** in the addon title means the last handoff had started or
failed when the addon loaded, or the previous logout still awaits handoff.
This covers reopening WoW before the scheduled helper gets a turn. Play can continue with the local save. Close
WoW and run `sync` for the outcome. **Sync needs review** means a preview,
accounting ambiguity or setting needs attention. Use `sync-preview` for
first pairing or accounting issues.
The title returns to its normal appearance at a subsequent clean launch.

### Resolve a Buy or Sell setting

1. Close WoW. In **Trade Scout Updater**, under **Save sync**, choose
   **Sync and review**. This runs a normal sync and shows any disputed settings.
2. Check the item ID, name when available, and setting. Select the value to
   keep. **This computer** and **Other computer** identify the sources when
   known. The count shows how many other settings still need a decision,
   including any you skipped with **Next**.
3. Choose **Apply choice** to save that field. If one side removed the item,
   **Remove item** deletes its entire entry in that tool. The other computer
   receives the decision on its next sync.
4. Repeat for remaining settings or close the window to leave them unresolved.
   If a save changed during review, choose **Sync and review** again.

The command line remains available. Find the item in `choices.buy` or `choices.sell`.
Each field has two ordered alternatives, including the writer, value and
whether the source removed the item. Choose side 1 or 2 for that item's
disputed fields, for example `sync-resolve --choose buy 4306 2 --approval TOKEN`
with the token from the latest preview. Add `--field averageCap` to choose just
one field. A removal choice removes the item. Other
items remain available. Concurrent changes have no proven time order.
The other machine receives the decision on its next handoff.

### Interruptions and recovery

Disconnected work stays in the account save. A timeout, expired consent,
full Drive, different addon build or damaged snapshot leaves an exception.
Restore connectivity or access, free storage or align the builds, then run
`sync`. If a handoff was interrupted across a version change,
resume with the managed addon and helper version named in the error.
The process guard runs again immediately before local replacement.
Drive publications use a reserved successor ID. Only one writer can create
that revision. A stale writer retries against the winner. [Drive pre-generated IDs and conflict responses](https://developers.google.com/workspace/drive/api/guides/create-file#use_pre-generated_ids_to_upload_files)

- **Damaged Drive payload**. On a machine that received or published the
  affected revision, use `sync-history`, then `sync-repair --revision ID`.
  Repair requires local bytes matching the current revision's recorded hash.
  It merges from those verified bytes and publishes a successor.
- **Local recovery** works offline. Run `sync-backups`, choose the full
  backup key and run `sync-restore --approval KEY`.
- **Drive recovery** uses `sync-history` to list retained revisions. Run
  `sync-restore --revision ID` with the selected revision's `id`.
- Recovery preserves the source and displaced save locally, keeps unresolved
  purchase warnings from interrupted handoffs, assigns a fresh writer for
  future trades and requires a fresh preview before publishing. Release
  rollback and pinning use the existing `rollback`, `pin` and `unpin` actions.

If one machine deletes a list or entry while the other edits it, the
deletion wins. The helper keeps both inputs in `sync-backups` for review.
Independent edits to surviving lists still merge.

Local handoff archives are under `_forever_/.trade-scout-updater/handoff/`.
Drive receives the shared data, including journal history. Window placement,
diagnostics and credentials stay local. Each archive targets the last ten
successful snapshots plus the newest per UTC day for 30 days, within a
256 MiB budget for retained payloads. Revision links remain small permanent
records so an offline machine can verify ancestry. Original, disputed and
recovery inputs, the working baseline and pending writes have separate
protection. These can take the local archive over budget. Release rollback
archives remain separate.
