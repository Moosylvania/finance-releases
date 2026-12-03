# Moosylvania Finance

Installers for the Moosylvania Finance desktop app. Download the newest one from the [latest release](../../releases/latest).

| System | File to download |
|---|---|
| macOS, Apple Silicon | the file ending in `_aarch64.dmg` |
| Windows 10 or 11, 64-bit | the file ending in `_x64-setup.exe` |

Ignore the other files in a release. The app uses them to update itself.

The app has no Apple or Microsoft signature, so each system warns you the first time you open it. The steps below get you past the warning.

## Install on macOS

1. Open the `.dmg` and drag Moosylvania Finance to Applications.
2. Open the app from Applications. macOS blocks it and shows a warning. Close the warning.
3. Open System Settings > Privacy & Security and scroll to Security. Next to the line about Moosylvania Finance, click Open Anyway.
4. Enter your login password, then click Open Anyway again.

You do this once. Later launches open with no warning.

### After each update on macOS

The first launch after an update asks for your login password so the app can read its key from the keychain. Enter the password and choose "Always Allow". Expect this prompt once after every update.

## Install on Windows

1. Run the `-setup.exe` file.
2. If a blue "Windows protected your PC" window appears, click More info, then Run anyway.
3. Follow the installer. It installs for your user only and does not ask for an administrator password.

### Smart App Control must be off

Smart App Control blocks unsigned apps and has no way to allow a single app. To check it, open Windows Security > App & browser control > Smart App Control settings. If it is on, the app cannot run on that PC until you turn it off.

## Updates

The app checks for a new version when it opens. When one exists, "Update available" appears in the top bar. Click it, then click "Install and restart". The app never installs an update without that click.

## Removing the app

Uninstalling the app leaves your data and the database key on the machine, so a reinstall continues where you stopped. To remove everything, do every step for your system.

Backups are files you saved yourself, in the folders you chose. Delete them yourself if you no longer want them.

### macOS

1. Quit the app.
2. Drag Moosylvania Finance from Applications to the Trash.
3. In Finder, choose Go > Go to Folder, paste each path below and delete the folder if it exists.
   - `~/Library/Application Support/com.moosylvania.finance` holds the database and its safety copies.
   - `~/Library/Logs/com.moosylvania.finance` holds the log files.
   - `~/Library/Caches/com.moosylvania.finance` and `~/Library/WebKit/com.moosylvania.finance` hold caches.
4. Remove the database key. Open Keychain Access (find it with Spotlight), select the login keychain and search for `com.moosylvania.finance`. Delete the item it finds.
5. Empty the Trash.

### Windows

1. Quit the app.
2. Open Settings > Apps > Installed apps, find Moosylvania Finance and choose Uninstall. Tick "Delete the application data" in the uninstaller.
3. Press Windows + R, paste each path below and delete the folder if it still exists.
   - `%LOCALAPPDATA%\com.moosylvania.finance` holds the database, its safety copies and the log files.
   - `%APPDATA%\com.moosylvania.finance` holds the window size and position.
4. Remove the database key. Open Control Panel > Credential Manager > Windows Credentials. Under Generic Credentials, find the entry whose name contains `com.moosylvania.finance`, expand it and click Remove.

Without the key, nobody can open a leftover copy of the database. A backup file is different. It opens with the passphrase you set when you made it.
