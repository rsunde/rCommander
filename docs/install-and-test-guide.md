# rCommander test guide

This guide walks you through installing rCommander, setting it up, trying every feature,
updating it and removing it again.

Go through it from top to bottom.

Tick each box when the step worked.
When something does not work, write a short note under the step: what you did and what you saw.

&nbsp;

Your name: ______________________

Date: ______________________

Computer: ______________________

rCommander version: ______________________

&nbsp;

---

## Part 1 — Install on Windows

&nbsp;

There are two ways to install on Windows: the **setup program** (recommended, no PowerShell) or **by hand** in
PowerShell (Steps 1.1 to 1.3). Both end at Step 1.4. Linux and macOS have no setup program and don't need one at the
moment: on Linux `setup.sh` does it with one command (Part 6), and macOS is not supported yet.

Uninstalling never removes your settings, favourites, folder looks, themes, scripts and layouts. Only
**Also delete my data** in the setup program, or `-Purge`, deletes them, and it asks first.

&nbsp;

### With the setup program (recommended)

The setup program is new, so it is worth testing a bit, but it should work fine. Part 15 has the full list of checks.

1. **Get the files.** From the [Releases page](https://github.com/rsunde/rCommander/releases/latest), download
   `rCommander-Setup.exe`, `rCommander-<version>.zip` and `SHA256SUMS` into one new, empty folder, for example
   `Downloads\rCommander`. Don't unzip anything: the setup program does that.
2. **Start it.** Double-click `rCommander-Setup.exe`. Windows will probably say "Windows protected your PC" (the
   program is new and not signed): choose **More info**, then **Run anyway**. If Smart App Control is on (Windows Security ▸ App & browser control), Windows blocks rCommander outright, with no **Run anyway**: it only lets signed programs through, and rCommander is not signed (a signing certificate costs more each year than rCommander ever will). Turning Smart App Control off is your call; on most Windows versions it cannot be turned back on without reinstalling Windows.
   - [ ] The zip is listed with its version and "checksum OK".
3. **Already installed?** If an older rCommander is on this PC, the setup program says so and offers **Update**,
   **Repair**, **Connect your computers** and **Uninstall**. Choose **Update**; there is no need to uninstall first.
4. **Choose and install.** Tick **Let my other computers reach this one** if you want to use rCommander from your
   phone or your other computers (this is the same as `-Lan`, explained in Step 1.3). Keep **Start rCommander when I
   sign in to Windows** ticked. Read **What will happen**, then press **Install**.
   - [ ] With the first box ticked, Windows asks for permission once (for the firewall rules). Answer **Yes**.
   - [ ] Every step ticks off, and no console window appears.
   - [ ] The last screen lists what was changed, and an rCommander icon appeared by the clock.
5. **Connect your computers.** With the first box ticked, **Next: connect your computers** helps you share the key
   between your computers (on the first one choose **This is my first computer**). You can also press
   **Close setup** and do it later in rCommander, see Step 2.3.

Then go on with Step 1.4.

&nbsp;

### By hand in PowerShell

### Step 1.1 — Remove an old version (skip if rCommander was never installed)

Open **PowerShell as administrator**:
press the Windows key, type `PowerShell`, right-click it, choose **Run as administrator**.

Paste this and press Enter:

```powershell
& "$env:LOCALAPPDATA\Programs\rCommander\current\setup.ps1" uninstall
```

This keeps your settings, favourites and folder looks. To start completely fresh instead, add `-Purge` and type
`DELETE` when it asks: that deletes them too.

- [ ] It finished without red error text.
- [ ] The rCommander icon by the clock is gone.

&nbsp;

### Step 1.2 — Get the files

Download two files from the [Releases page](https://github.com/rsunde/rCommander/releases/latest):

- `rCommander-<version>.zip`
- `SHA256SUMS`

Put both in a new, empty folder, for example `Downloads\rCommander`.

Right-click the zip and choose **Extract All…**, then **Extract**.

- [ ] There is now a folder `rCommander-<version>` next to the zip.

&nbsp;

### Step 1.3 — Install

In the PowerShell window (still as administrator), go to the extracted folder:

```powershell
cd "$HOME\Downloads\rCommander\rCommander-<version>"
```

Then install:

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1 install -Lan
```

`-Lan` lets you use rCommander from your phone and your other computers at home.
Leave it out if you only want it on this computer.

**What `-Lan` changes on your computer, and why**

Without `-Lan`, rCommander only answers this computer itself.
Nothing on your network can reach it.

To be reachable from other devices, three things have to change:

1. **rCommander listens on your network.**
   It starts accepting connections from other devices, not just from this computer.

2. **A shared key is created.**
   This is a long random password that your own rCommander computers use to talk to each other.
   It is stored in rCommander's settings file (`settings.json` in its data folder) and is never shown.
   You copy it to your other computers later (Step 2.3).

3. **Two Windows Firewall rules are added.**
   Windows blocks incoming connections by default, so without these rules nothing gets through.
   You can see them in *Windows Defender Firewall ▸ Advanced settings ▸ Inbound Rules*, group **rCommander**:

   - **rCommander agent (TCP 8223)**: lets browsers and your other computers open rCommander.
   - **rCommander discovery (UDP 9713)**: lets your rCommander computers find each other automatically.

   Both rules apply to **Private** networks only (your home network), never to Public ones
   (a café, a hotel, an airport).
   Uninstalling removes them again.

This is why the install has to run as administrator: only an administrator may add firewall rules.

**It stays safe.** Nothing can be opened from another device without your owner password (Step 2.1),
a guest password, or the shared key.

**If other devices cannot connect:** Windows may have marked your home network as *Public*.
Change it in Windows *Settings ▸ Network & internet ▸ Wi-Fi or Ethernet ▸ (your network) ▸
Network profile type ▸ Private network*.
Settings ▸ Connections in rCommander (Step 2.2) also warns you about this.

If it asks to install the .NET runtime, answer **yes**.

- [ ] The last lines say **rCommander is running** and show an address.
- [ ] An rCommander icon appeared by the clock.

&nbsp;

### Step 1.4 — Open it

Click the rCommander icon by the clock and choose **Open**.

- [ ] rCommander opens in your browser.
- [ ] You can see your drives and folders.
- [ ] **Help ▸ About** shows the version you installed.

&nbsp;

---

## Part 2 — Set it up

Open **Settings**: press `Ctrl+Shift+P`, type `Settings`, press Enter.

&nbsp;

### Step 2.1 — Choose a password

You need this to use rCommander from your phone or another computer.

Go to **Settings ▸ Machine** and set the **owner password** (at least 12 characters).

- [ ] It was saved.

&nbsp;

### Step 2.2 — Check what is missing

Go to **Settings ▸ Connections**.

Every line should be green.
A line that is not green explains what is missing and has a button to fix it.

Press the buttons and follow what they say.

- [ ] Every line is green, or you wrote down which one stayed red.

&nbsp;

### Step 2.3 — Connect a second computer (optional)

With two or more computers, each one shows the others' drives in its panes,
and you can copy files straight from one computer to another.

**Honest note:** rCommander has so far been tested with two computers (a Windows PC and a Linux server).
More should work the same way but has not been tried; if you connect three or more, please report how it went.

**What gets copied between the computers: only the shared key.**
All your rCommander computers must have the same key; that is how they recognise each other.
Nothing else is copied: each computer keeps its own owner password, guest password, shared folders
and settings. Your bookmarks and layout follow you anyway.

&nbsp;

#### 2.3.1 — Install on the second computer

On the second computer, do Part 1 with `-Lan`, exactly as on the first
(on Linux: Part 6 with `--lan`).

On Windows that install creates a key of its own. You replace it with the first computer's key below.

On Linux `--lan` asks **Is this the first rCommander machine, or are you adding it to machines that already run
rCommander? [first/join]**. Do 2.3.2 first, then answer **join** and paste the key (nothing shows as you type).
Then 2.3.3 is already done: skip to 2.3.4.

- [ ] A key shorter than 32 characters (paste only half of it) is refused and asked again.
- [ ] Run the same install again: it says this machine already has a shared key and keeps it, and names
  `--key-file` for replacing it. It does not ask first/join again.

Also do Step 2.1 there (its own owner password, for signing in from your phone).

- [ ] rCommander runs on the second computer.

&nbsp;

#### 2.3.2 — Copy the key from the first computer

Sit at the **first** computer. This only works in a browser on that computer itself,
not from your phone or another computer.

Go to **Settings ▸ Connections**, find the line **Shared key**, and press **Reveal key…**.
Confirm the warning.

Press **Copy**.

Get the key to the second computer in a way only you can see, for example:

- type or paste it into your password manager, or
- save it in a text file on a USB stick.

Delete that copy once you are done. Anyone with the key can control your rCommander computers.

Press **Hide**.

- [ ] You have the key ready for the second computer.

&nbsp;

#### 2.3.3 — Paste the key on the second computer

On the **second** computer, go to **Settings ▸ Connections**, find **Shared key**,
and press **Use the key from another machine**.

Paste the key and save.

The page now asks for a restart. Press **Restart**. rCommander comes back after a few seconds.

- [ ] The Shared key line is green.

&nbsp;

#### 2.3.4 — Check that they see each other

Wait about 15 seconds.

- [ ] On both computers, **Settings ▸ Connections ▸ Other machines** names the other computer as online.
- [ ] The line **Reachable from other machines** names the other computer with a ✓.
- [ ] In a pane, the machine switcher in the pane header lists the other computer. Open one of its drives.
- [ ] Copy a file from the other computer into a folder here.

**If they do not find each other:**

- Check both networks are *Private* (see "If other devices cannot connect" in Step 1.3).
- Check both keys are the same: paste the key again on the second computer. When they differ, **Settings ▸
  Connections ▸ Other machines** on the second computer says so in plain words ("<first computer> rejected this
  machine's key: the keys differ") with a **Use the key from <first computer>** button that takes the key right there.
- If the computers are on different networks (for example wired and Wi-Fi on separate routers),
  automatic discovery cannot cross. Add the other computer by hand on each side:
  **Settings ▸ Machine ▸ Network ▸ Peers** ▸ add `http://<other computer's name or address>:8223`,
  save, and restart.

**A third computer** works the same way: install with `-Lan`, paste the same key.

&nbsp;

### Step 2.4 — Connect your speakers (optional, needs Music Assistant)

Go to **Settings ▸ Connections ▸ Music Assistant**.

Type the name or address of the computer that runs Music Assistant, and press **Find**.

Open Music Assistant with the link, create a **long-lived token** in your profile there, and copy it.

Paste the token in rCommander and press **Save and test**.

- [ ] It says **connected** and shows your speakers.

&nbsp;

### Step 2.5 — Install the helper programs

Open **Tools ▸ Tools…**.

Press **Install** next to **ffmpeg** (for videos) and **mpv** (for playing music on this computer).

- [ ] Both show as installed.

&nbsp;

---

## Part 3 — Try everything

Use the mouse for everything: menus, buttons and right-click.

Write ✅ when it worked, ❌ when it did not (with a note), ➖ when you skipped it.

&nbsp;

### 3.1 — Moving around

- [ ] Open a drive and some folders, go back and up.
- [ ] Split the window into two panes (right-click a tab).
- [ ] Open several tabs, close one with the middle mouse button.
- [ ] Switch views from the **View** menu: details, thumbnails, folder tree, disk usage.
- [ ] Reload the browser page. You are back where you were.

&nbsp;

### 3.2 — Searching

- [ ] Search for a file name on the whole computer. Results appear right away.
- [ ] Create a file in Windows Explorer. It shows up in rCommander by itself.

&nbsp;

### 3.3 — Working with files

After each of these, press **Ctrl+Z** and check that it was undone.

- [ ] Create a folder and a file.
- [ ] Rename a file.
- [ ] Rename several files at once (**File ▸ Multi-rename**).
- [ ] Copy and move files between the two panes.
- [ ] Copy a file onto one with the same name. It asks what to do.
- [ ] Delete a file. It goes to the recycle bin.
- [ ] Drag files from one pane to the other.
- [ ] Drag a file from Windows Explorer into rCommander.
- [ ] Copy something large. Open the task panel, pause, resume, cancel.

&nbsp;

### 3.4 — Zip files

- [ ] Open a .zip like a folder and open a file inside it.
- [ ] Copy a file into a .zip.
- [ ] Pack a folder into a new zip.
- [ ] Unpack a zip.

&nbsp;

### 3.5 — Looking at files

Select a file and press **Enter**.

- [ ] A text file (with colours).
- [ ] A photo.
- [ ] A PDF.
- [ ] A song.
- [ ] A video (.mp4 and .mkv). Picture and sound play, and jumping ahead works.
- [ ] An e-book (.epub). Close it and open it again: it continues where you stopped.
- [ ] The side panel (inspector) shows details of the selected file.

&nbsp;

### 3.6 — Speakers

- [ ] Right-click a song ▸ **Play on…** ▸ pick a speaker. It plays.
- [ ] Pause, next song and volume work from the bar at the bottom.

&nbsp;

### 3.7 — Extras

- [ ] Convert a video (**File ▸ Convert**).
- [ ] Make a checksum file for a folder, then open it. It says all files are OK.
- [ ] Find duplicate files (disk usage view ▸ **Duplicates**).
- [ ] Compare two folders (right-click ▸ **Synchronize with target pane…**).

&nbsp;

### 3.8 — From your phone or another computer

Use the address shown at the end of Step 1.3, for example `http://<computer name>:8223`.

- [ ] The sign-in page appears and your owner password works.
- [ ] You can browse folders and play a video.
- [ ] **Settings ▸ User ▸ Devices** on the main computer lists the phone. Press **Revoke**: the phone is signed out.

&nbsp;

### 3.9 — Restart

- [ ] Click the icon by the clock ▸ **Restart**. rCommander comes back by itself.
- [ ] **The tray agent gets back up after a crash** (installed with the logon task, so not with `--no-autostart`).
  Open PowerShell and end the tray agent the hard way, as a crash would:
  `Get-CimInstance Win32_Process -Filter "Name='dotnet.exe'" | Where-Object { $_.CommandLine -like '*rCommander.Api.dll*' -and $_.CommandLine -notlike '*supervise*' } | ForEach-Object { Stop-Process -Id $_.ProcessId -Force }`
  Within 15 seconds `http://localhost:8223` answers again (reload the page) and the tray icon shows it running.
  Do it three times in a row: it comes back every time.
- [ ] Click the icon by the clock ▸ **Stop**. rCommander stays stopped (it does not come back by itself). Start it again from the same menu.
- [ ] Restart Windows. After signing in, rCommander runs again without you doing anything.

&nbsp;

---

## Part 4 — Update

Download the newer zip and `SHA256SUMS` from the [Releases page](https://github.com/rsunde/rCommander/releases/latest).

&nbsp;

### Step 4.1 — Install the update

Before you start, make a bookmark in rCommander so you can check it survives.

Extract the new zip like in Step 1.2, go to its folder in PowerShell (as administrator), and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1 update
```

- [ ] It finished without red error text.
- [ ] **Help ▸ About** shows the new version.
- [ ] Your bookmark, settings and password are still there.

&nbsp;

### Step 4.1b — Update from inside rCommander

You need an install that is at least one release behind the newest one. These steps start from the older version; install it first with Part 1 if needed. Do each case that fits your machine.

**Windows, logon tasks not elevated (the default install).**

- [ ] The top bar shows an **Update** chip within a day, or right away after **Help ▸ Check for updates…**.
- [ ] The dialog lists every release newer than yours, newest first, with what changed.
- [ ] Click **Update**. The task panel shows the download, the check and then "restarting". No window stays open.
- [ ] After less than a minute the page reloads on its own and **Help ▸ About** shows the new version.
- [ ] Your bookmarks, settings and password are still there, and the tray icon is back (once, not twice).

**Windows, installed with `--elevated`.** Repeat the cases above.

- [ ] The update works without a UAC prompt, and the agent and tray come back elevated.
- [ ] Sign in to Windows as a user who is not an administrator, if you have one, and open rCommander. If it refuses and shows a command to run in an administrator PowerShell, run that command and check the version.

**Windows, installed with `-NoAutostart`.**

- [ ] The update works, and afterwards the agent is running but no logon task exists (check with `setup.ps1 status`).

**Linux, user install (`bash setup.sh`).**

- [ ] The update works the same way, and `setup.sh status` shows the new version.
- [ ] After the update the agent still runs when you close the terminal you started it from.

**Linux, `--system` install.**

- [ ] The dialog shows no Update button, only a `sudo` command. Copying it and running it in a terminal updates the install.

**Folders with spaces in their names.** The update hands over to a one-shot task on Windows (`conhost.exe --headless powershell.exe`) and to `systemd-run --user` on Linux; whether they pass paths with spaces through intact has not been tried yet. Use a fresh test install for this case and uninstall it after (`uninstall` with the same folder options).

- [ ] Windows: install the older version with both folders containing a space:
  `powershell -ExecutionPolicy Bypass -File .\setup.ps1 -InstallDir 'C:\rc test\program files' -DataDir 'C:\rc test\data folder'`.
  Update from inside rCommander. The page reloads on the new version, `setup.ps1 status` shows it,
  `C:\rc test\data folder\updates\<new version>.log.exit` holds `0`, and the scheduled task `rCommander Update` is gone.
- [ ] Linux: `RC_DATA_ROOT="$HOME/rc test/data root" bash setup.sh install --install-dir "$HOME/rc test/program files"` (there is no data folder option; keep `RC_DATA_ROOT` exported in that shell for later `status`/`uninstall` runs).
  Update from inside rCommander. The page reloads on the new version, `setup.sh status` shows it, and
  `$HOME/rc test/data root/rCommander/updates/<new version>.log.exit` holds `0`.

**Skip this version.**

- [ ] Click **Skip this version** in the dialog: the chip goes away. A newer release than the skipped one shows the chip again.

**What's new after the update.**

- [ ] The first time you open rCommander after an update, a notice shows what changed since the version you had before. It does not show again.
- [ ] **Help ▸ What's new** shows the notes of the running version at any time.

**Refusals.**

- [ ] Start two updates quickly (two browser tabs): the second says one is already running.
- [ ] Turn the network off before clicking Update: the task fails with a clear message and the old version keeps running.

**Update all, with a second machine.** Both machines must be on the older version and see each other (Part 2.3).

- [ ] **Help ▸ About ▸ System** lists both machines with their versions, and marks an older one.
- [ ] Click **Update all**: the other machine updates first, then this one. The task panel follows each, and the page reloads when this machine is on the new version.

&nbsp;

### Step 4.1c — A failed task is still readable after the update

Do this on the update from Step 4.1b, or on any restart of the agent.

- [ ] Before updating, make a task fail (copy a file into a folder you have no permission to write to, or to a full disk). Note its name.
- [ ] After the update or restart, open the task panel. The failed task is still listed with its error, and its console shows what it printed.
- [ ] **Export log** on it contains the console, the error and a timeline.

### Step 4.1d — Update from 0.1.8 without the .NET 11 runtime

0.1.9 runs on .NET 11; 0.1.8 ran on .NET 10. Use a machine on 0.1.8 that has only the .NET 10 runtime
(`dotnet --list-runtimes` shows no `Microsoft.AspNetCore.App 11.x`).

- [ ] Click **Update** to 0.1.9. The task fails within a minute and its message says the .NET 11 runtime
  (Microsoft.AspNetCore.App 11 or later) is not installed and names the command that installs it.
- [ ] rCommander is still running 0.1.8 (Help ▸ About), nothing restarted, and the install folder has no new `current`.
- [ ] Install the runtime with the command shown, then click **Update** again: it goes through, and Help ▸ About
  shows 0.1.9.
- [ ] Linux: `bash setup.sh status` from the 0.1.9 folder says `MISSING: Microsoft.AspNetCore.App 11 or later …` before
  the runtime is installed, and the path of `dotnet` after.

### Step 4.2 — Go back to the old version

Run the old version's setup (it is in your install folder; the default one is shown):

```powershell
& "$env:LOCALAPPDATA\Programs\rCommander\<old version>\setup.ps1" update
```

- [ ] **Help ▸ About** shows the old version again, and your things are still there.

Then repeat Step 4.1 to get the new version back.

You can also go back from inside rCommander:

- [ ] **Help ▸ Check for updates…** offers **Go back to <old version>**. After you click it, the old version is running again and your things are still there. If the old version is 0.1.3 or older, rCommander refuses and shows the command to run by hand (as above).

&nbsp;

---

## Part 5 — Uninstall

&nbsp;

### Step 5.1 — Remove the program, keep your data

Uninstalling never removes your settings, favourites, folder looks, themes, scripts and layouts: they stay in the data folder, and the next install picks them up again. Only **Also delete my data** in the setup program, or `-Purge` / `--purge`, deletes them, and it asks first.

```powershell
& "$env:LOCALAPPDATA\Programs\rCommander\current\setup.ps1" uninstall
```

- [ ] The icon by the clock is gone.
- [ ] Opening the rCommander address in the browser no longer works.

&nbsp;

### Step 5.2 — Install again

Repeat Step 1.3.

- [ ] Your settings, favourites and folder looks are back.

&nbsp;

### Step 5.3 — Remove everything

```powershell
& "$env:LOCALAPPDATA\Programs\rCommander\current\setup.ps1" uninstall -Purge
```

Type `DELETE` when asked. This is the only step that deletes your settings, favourites and folder looks.

- [ ] Nothing of rCommander is left (no icon, the address does not open).

&nbsp;

---

## Part 6 — Linux

The same zip works on Linux. On a desktop whose panel shows tray icons (KDE, Xfce, Cinnamon, Hyprland with Waybar,
GNOME with the AppIndicator extension) the install also puts an rCommander icon by the clock; elsewhere you use
rCommander in the browser or the app window.

This is the first time rCommander is installed on Linux, so please write down anything odd.

&nbsp;

### Step 6.1 — Install

Put the zip and `SHA256SUMS` in a new folder, open a terminal there, and run:

```bash
unzip rCommander-<version>.zip
bash rCommander-<version>/setup.sh install --lan
```

It asks whether this is the first rCommander machine or one joining machines that already run it. On your first
rCommander computer answer **first**: it makes a new shared key and says where to see it later
(**Settings ▸ Connections ▸ Reveal**). To join, see Step 2.3.1.

- [ ] `bash rCommander-<version>/setup.sh install --lan < /dev/null` (no terminal) stops before changing anything and
  names `--new-fleet` and `--key-file`.

If it asks to install the .NET runtime, answer **yes**.

On Linux, `--lan` does the same as on Windows (Step 1.3) with two differences:
LAN mode and the shared key are stored in `~/.local/share/rCommander/settings.json`, readable only by you
(so Settings ▸ Connections can change them later), and the firewall is changed only after you say so.
If your computer runs a firewall (ufw or firewalld), the install lists the two ports it wants to open
(TCP 8223 and UDP 9713, for your home network only) and the commands, then asks **Open these ports now?**.
Answer **y** and type your password when sudo asks.

- [ ] The last lines say **rCommander is running** and name the address it answers on (`http://localhost:8223/`, and in LAN mode the computer's name and LAN addresses).
- [ ] On a desktop with tray icons, the rCommander icon appears by the clock and is started again after you sign out and in. On GNOME without the AppIndicator extension the install says how to turn it on. `--no-tray` leaves the icon out.
- [ ] `http://localhost:8223` opens rCommander in the browser.
- [ ] With ufw or firewalld active: the firewall step says **open and checked: 2 rule(s)**, and
  `sudo firewall-cmd --list-rich-rules` (firewalld) or `sudo ufw status` (ufw) lists 8223/tcp and 9713/udp,
  each only from your home network (for example `192.168.1.0/24`), never open to everyone.
  Another machine on your network opens `http://<this computer's name>:8223`.
- [ ] Without a firewall it says **no active firewall found**. With only nftables or iptables it prints the commands and changes nothing.
- [ ] On Omarchy: the install says **Add the Omarchy web app rCommander**. SUPER + SPACE, type `rCommander`:
  it is listed with the rCommander icon, and opens rCommander in its own window (no browser tabs or address bar).
  Not on Omarchy: no such step, only the address.

&nbsp;

### Step 6.2 — Set up and try everything

- [ ] Part 2 (set up).
- [ ] Part 3 (try everything). Deleted files go to the desktop's Trash.
- [ ] Restart the computer and sign in. Write down whether rCommander runs again by itself.

**Restart without re-reading the disk (catch-up).** On a disk formatted ext4, btrfs, xfs, f2fs, zfs or bcachefs:

- [ ] After the first full index, stop rCommander (`systemctl --user stop rcommander-agent`; a `--system` install: `sudo systemctl stop rcommander-agent`), make a new file in some folder, and grow another file in place without touching its folder, for example `truncate -s +1M <some existing file>`. Start it again (`systemctl --user start rcommander-agent`).
- [ ] The index status shows **Catching up on changed folders**, then **Checking file sizes and dates**, then up to date. It never says it is walking the whole disk.
- [ ] Afterwards the new file is found by search, and the grown file shows its new size.
- [ ] On a USB stick (FAT or exFAT) the same restart re-reads the whole stick, as before: those file systems don't reliably mark changed folders.

**Candidate, not switched on yet: NTFS through ntfs3** (a disk shared with Windows). Before we trust it, check by hand on a test folder of the shared disk: note `stat -c '%z %y' <folder>`, boot Windows, add, delete and rename a file in that folder, boot Linux again, and run the same `stat`. Write down whether both times moved. Until you say so, an NTFS disk keeps re-reading itself after a restart.

&nbsp;

### Step 6.3 — Update and uninstall

Update with the newer zip:

```bash
bash rCommander-<newer version>/setup.sh update
```

Uninstall, keeping your data (settings, favourites, folder looks and the rest stay; only `--purge` deletes them):

```bash
bash ~/.local/opt/rCommander/current/setup.sh uninstall
```

Remove everything:

```bash
bash ~/.local/opt/rCommander/current/setup.sh uninstall --purge
```

- [ ] Each of these finished without errors.
- [ ] The update did not ask about the firewall again (the ports were still open).
- [ ] The uninstall said **closed and checked** for the firewall, and the two ports are gone from
  `sudo firewall-cmd --list-rich-rules` / `sudo ufw status`.
- [ ] On Omarchy: the update did not add the web app back if you had removed it, and after the uninstall
  rCommander is gone from SUPER + SPACE.

&nbsp;

---

## Part 7 — Machine colours and the flagship

Needs two machines with rCommander 0.1.5 on the same network, LAN mode on with the same shared key (call them machine A and machine B), and ideally a third machine still on 0.1.4 (machine C).

1. Open rCommander on machine A and look at Help > About > System (one card per machine). - [ ] Both machines are listed, each with a coloured mark beside its name.
2. Open rCommander on machine B. - [ ] Both machines show the same two colours as on machine A, within about 10 seconds. - [ ] The two colours differ.
3. Open a pane on each machine in turn. - [ ] A thin stripe in the machine's colour runs along the top of the pane. - [ ] Hovering a mark shows the machine's name and its colour name.
4. Settings > Appearance > Machine colours: choose "Marks only", then "Off", then back to the default. - [ ] The stripe goes first, then the marks; the names stay.
5. On machine A, right-click machine B in the machine picker, choose Change colours... and pick a free colour. - [ ] Within about 10 seconds machine B has the new colour on both machines.
6. Change colours again and pick the colour machine A has. - [ ] The dialog offers Swap or Pick another. Choose Swap. - [ ] The two machines have traded colours on both screens.
7. Make machine A the flagship (Help > About > System > Make this the flagship; on a machine that is not the flagship the button may read "Take the flag from ..." once another machine holds it). - [ ] A flag appears before machine A's name on both machines.
8. On machine B choose Take the flag from machine A and confirm. - [ ] The flag moves to machine B on both machines.
9. Split: disconnect machine B from the network (unplug or turn off Wi-Fi). On machine A make A the flagship; on machine B make B the flagship. Reconnect machine B. - [ ] Within about a minute both machines agree on one flagship, the one set last. - [ ] The machine that lost the flag shows one notice saying the other took the flag while you were apart.
10. If machine C (0.1.4) is available, start it on the same network. - [ ] Machines A and B list machine C and give it a colour within about a minute. - [ ] Machine C keeps working normally (browse, copy). - [ ] After updating machine C to 0.1.5 it shows the same colour.
11. Shut machine B down. On machine A open Help > About > System. - [ ] Machine B is shown as offline with Forget machine.
12. Choose Forget machine for machine B. - [ ] Its card is gone and its colour is free.
13. Start machine B again. - [ ] It comes back with a colour of its own within about 20 seconds.
14. While machine B is running, forget it from machine A (right-click its mark > Forget machine). - [ ] Machine B takes a colour again within about 20 seconds and is never left without one.

&nbsp;

---

## Part 8 — The dock: moving and resizing panels

Needs rCommander 0.1.5 open in a desktop browser, signed in as the owner. A second browser (or a private window) signed in as the owner is used in step 9, and a guest sign-in in step 10.

1. Open View > Panels and show the Inspector, Tasks and Playback panels. - [ ] Each one appears and its entry is checked.
2. Drag the Inspector by its header to the left edge of the window. - [ ] A highlight shows a left-edge target while you drag. - [ ] After you drop, the Inspector sits on the left. Repeat for the right, top and bottom edges; it follows each time.
3. Drag the Tasks panel onto the Inspector's header. - [ ] The highlight shows a tab insert marker. - [ ] Both panels share the zone as tabs; dragging a tab out again splits them apart.
4. Drag the Playback panel onto the lower half of the zone. - [ ] It stacks beneath the others. - [ ] The boundary between stacks moves when dragged, with the arrow keys, and resets on double-click.
5. Drag a panel to the middle of the window away from every edge. - [ ] It becomes a floating window. - [ ] Move it by its header and resize it by its edges and corners; it cannot be dragged fully off-screen.
6. Drag a panel by its header onto a pane's tab bar. - [ ] It becomes a tab beside the file tabs. - [ ] Drag that tab back to a side; it returns to the dock. - [ ] Right-click the panel's tab: the menu offers move, float, collapse and hide.
7. Resize a side by dragging its inner edge, then double-click the edge. - [ ] The size changes while you drag. - [ ] Double-click returns it to the default size. - [ ] A side cannot be made wider than about 70 % of the window.
8. Collapse a side and a single stack (the collapse button on the header). - [ ] Each becomes a labelled strip, tall at the left and right, wide at the top and bottom. - [ ] Clicking a strip opens it again. - [ ] With a job running, the collapsed task strip shows its progress.
9. Start dragging a panel, then switch to another window with Alt+Tab and back. - [ ] The drag has ended, the panel stayed where it was and nothing is stuck. Press Esc during another drag. - [ ] The drag is cancelled and nothing moves.
10. Reload the page. - [ ] Every panel is where you left it, with the same sizes. Open the same session in the second browser. - [ ] It shows the same layout, and a move in one browser shows up in the other within a couple of seconds.
11. Run Move panel to… from the command palette with the keyboard only. - [ ] The dialog lists the places and moves the focused panel. - [ ] F6 moves the focus from one open panel to the next.
12. Open the personality picker (**View ▸ Personality ▸ Choose a personality…**), arrange the panels with one floating window and one folded stack, save a personality, change the layout, then apply the saved personality. - [ ] The saved arrangement comes back, the floating window included (place, size, folded or not) and the folded stack still folded.
13. Sign in as a guest in another window. - [ ] The owner-only panels (Tasks, Undo history, Script console, Playback, Scripts and Tools) are not offered, in View > Panels or the activity bar. - [ ] The guest can still move and resize the panels it has, and its layout stays in that browser only.

&nbsp;

---

## Part 9 — Open files in their apps

Needs rCommander 0.1.5 signed in as the owner in a browser on the same computer as the agent. Steps 1-4 use a Windows computer with an install made with the elevated option; steps 5-8 also need a second machine running rCommander (machine B) and a phone or another computer (step 7 also an SMB share on machine B); steps 9-10 need a Linux computer. Report problems as described under Reporting.

1. Select a `.txt` file and press Shift+Enter, then do the same with a `.docx` file. - [ ] Each opens in the app Windows has registered for it, on your screen. - [ ] In Task Manager > Details, add the "Elevated" column: the app shows **No**.
2. Open a `.jpg`, a `.json` and a `.txt` with Shift+Enter, with the agent started by `just run` and by the logon task. - [ ] Each app appears in front of the browser, not behind it (if it is behind, say so and send the agent log line starting `Open:`). - [ ] It appears at once (no 10-second wait, no "Explorer did not answer" error). - [ ] The File menu and the item context menu offer no "Open with..." (taken out 2026-11-10: Windows does not show its app chooser for the background agent). Press Shift+Enter on a file whose type has no app (for example a `.nfo` on a fresh Windows). - [ ] A message says "No app is registered for .nfo files on <this machine>.", nothing opens, and no Windows error or dialog appears. - [ ] The agent log line reads `Open NoApp ...`.
3. Select a `.ps1` file and press Shift+Enter. - [ ] A dialog says the file is a script and that opening it runs it. - [ ] Cancel opens nothing. - [ ] Run opens it.
4. Select an image and press Enter. - [ ] It opens in the built-in viewer. Select a file the viewer cannot show (for example a `.xlsx`) and press Enter. - [ ] It opens in its app, not as a download. Set Settings > Files and lists > Enter on a file to "Always the system app" and press Enter on the image. - [ ] It opens in its app. Set the choice back.
5. On a phone or another computer, open rCommander from this machine's address and sign in as the owner; select a file and choose Open with default app from the context menu. - [ ] The message says the app would open on the machine's screen, not on this device, and offers Download. - [ ] Download saves the file. - [ ] Nothing opens on the machine's own screen. Press Enter on a file the viewer cannot show. - [ ] It downloads.
6. On the machine from step 1, browse to a file on machine B in a folder that no SMB share of machine B covers, and open it with Shift+Enter. - [ ] It opens in the app, and a toast says it opened a copy, says why (no network share on machine B reaches the file), that changes stay in the copy, and that sharing the folder over SMB avoids copies. Edit the file in the app and save. - [ ] The toast's Copy back starts a copy to machine B, and the normal overwrite question appears.
7. Network shares first. Pick a folder on machine B that its file server shares over SMB under the folder's own name although machine B's rCommander does not list it under Settings ▸ Machine ▸ Sharing (for example Samba running in a container), so that `\\<machine B>\<share>` opens in Explorer. In rCommander, open `\\<machine B>` in a pane. - [ ] The shares Explorer shows are listed (a note says machine B's agent announces none). Browse to a file inside that folder by machine B's own path (not the `\\` one) and press Shift+Enter. - [ ] It opens in the app directly, no copy is made, and a toast says "Opened over SMB: \\<machine B>\<share>\…". - [ ] **Copy full path** on that file gives the same `\\` path. If Windows refuses to list machine B's shares, map the share to a drive letter instead (`net use Z: \\<machine B>\<share>`) and repeat: - [ ] it opens through the mapped drive (toast "Opened through the network mount: Z:\…"). - [ ] A file whose copy on the share differs in size or time from machine B's own is never opened from the share: it opens as a copy whose toast says the share's file differs.
8. Open Tools > Opened copies... - [ ] The copy is listed with its source machine, when it was opened and "changed". - [ ] Open again, Show folder and Copy back work. - [ ] Remove fails with a message while the app still has the file open, and works after you close it.
9. On a Linux desktop with the user-service install, open a `.txt` file with Shift+Enter. - [ ] It opens in the registered app. - [ ] Right-click ▸ **Open with…** lists the apps for its type (more in Part 22 step 19). - [ ] A file with the executable bit asks first, like step 3. If machine B's share is mounted here (`mount -t cifs` or an NFS mount of the same folder), open a file of machine B inside it with Shift+Enter: - [ ] it opens from the mount, without a copy.
10. On a Linux machine without a desktop (a server, or a system-wide install), press Shift+Enter on a file. - [ ] The toast says "No desktop on this machine". Now reach that machine's rCommander through an SSH tunnel to its loopback port and press Shift+Enter again. - [ ] The browser counts as local (the tunnel arrives on loopback), so it gets the same "No desktop" answer; on a machine with a desktop the app would start on that machine's own screen, not on yours.
11. Open the agent's log after the steps above. - [ ] There is one `Open` line for every attempt, refused ones included, naming the result, the path, the route (`route=announced`, `discovered`, `mounted`, or `none` for a local file or a copy) and where the request came from.
12. **A video the viewer cannot play, in mpv or VLC.** Install mpv (Tools ▸ mpv) or VLC on the computer, with the agent installed with the elevated option on Windows. Open a video the browser cannot play (for example an HEVC 10-bit `.mkv` in Firefox) in the viewer. - [ ] The player area says "This file can't play here (…)" naming the codec, asks "Play it in mpv?" (or VLC) and offers a button per installed player. - [ ] The button starts the player on your screen, in front of the browser, playing that file; in Task Manager > Details with the "Elevated" column the player shows **No** (never checked on a real Windows machine). - [ ] A file whose name starts with `-` (rename a copy to `-test.mkv`) plays too and is not read as an option, in mpv and in VLC. - [ ] Right-click the video in a pane: "Play in mpv" (or VLC) is there and works. Tick "Always use … for files that can't play here", close the viewer and open the video again. - [ ] The player starts at once, without asking. Untick it in Settings ▸ Viewer. On a phone or another computer signed in as the owner, open the same video. - [ ] Only the message shows, no player button. With neither player installed (uninstall rCommander's mpv in Tools; on Linux also remove the system's mpv, e.g. `pacman -R mpv`): - [ ] the message names the codec, shows what installing mpv downloads (licence, GitHub host, size) and offers "Install mpv". - [ ] "Install mpv" shows "Installing: downloading …" with a percentage, then the video starts in mpv without another click; Tools lists mpv as installed by rCommander (Windows: from mpv-player/mpv, the `mingw32-full` zip; Linux: from pkgforge-dev/mpv-AppImage). - [ ] Linux: no dialog or terminal asks about yt-dlp or updates, neither at the install nor when mpv plays (start it twice). - [ ] Linux: with a system mpv installed again, Tools ▸ mpv shows the system's copy, not rCommander's. - [ ] Windows: Tools shows the managed mpv with version 0.42.0 or later (this proves `mpv.exe --version` reaches the probe; never checked on a real Windows machine). On a machine rCommander has no mpv build for (ARM): - [ ] the message says how to install mpv or VLC, and Copy puts that text on the clipboard. - [ ] Settings ▸ Machine ▸ Tools lists VLC as found when it is installed (on Windows this is not verified: write down whether it shows a version).

&nbsp;

---

## Part 10 — Honest status

Needs rCommander 0.1.5 on two machines in LAN mode (machine A on Windows, machine B on Linux, called the peer below), signed in as the owner in a browser on A, and the tray running on A. Step 9 needs a Windows install whose agent the setup script's logon task started. Report problems as described under Reporting.

1. Open the machine picker on A. - [ ] Both machines are online (green). - [ ] The pane header and Help > About > System agree.
2. On the peer, block the agent's TCP port: on Windows disable the firewall rule `rCommander agent (TCP 8223)`, on Linux run `sudo ufw deny 8223/tcp`. - [ ] Within 10 seconds the peer shows "unreachable: does not answer (timeout)" or "refuses connections on port ...", not online. - [ ] The tray icon turns amber and its Machines submenu names the peer and the reason. - [ ] A pane showing a folder on the peer shows the error. Remove the block. - [ ] The peer is online again within 10 seconds and the tray icon is back to normal.
3. Start a copy to the peer, then unplug the peer's network cable or turn off its Wi-Fi. - [ ] Within 20 seconds the peer reads "offline - last seen ...". - [ ] The task panel shows "no contact with <peer> since ..." and the job's speed leaves the combined rate. Plug the network back in. - [ ] The job carries on and the message goes away.
4. On the peer set a different `Agent:SharedKey` and restart it. - [ ] A's list shows "rejects this machine's key (the shared keys differ)". Put the original key back. - [ ] It is online again.
5. With the web page open on A, choose Stop agent in the tray menu. - [ ] A banner says "agent not answering since ...", every other machine reads "unknown" in amber with a dimmed mark, the tray icon is red and its tooltip says "agent not answering since ...". - [ ] The tray menu shows the last known machines, jobs and drives marked "as of ...". Start the agent. - [ ] The banner says the agent is back, then goes away.
6. On Linux run `sudo sysctl fs.inotify.max_user_watches=1024` and restart the agent. - [ ] The index dot is not green and its popup says "No live updates on ... - re-checked ...". - [ ] A pane on `/home` says "live" (own watcher) or "read hh:mm - not watched" with the reason, never plain "live" without changes arriving. - [ ] Search below `/` says "from index (re-checked ...)"; Search the disk finds a file you created a moment ago. Restore the limit and restart the agent. - [ ] The dot turns green again.
7. Open Settings > Connections. - [ ] "Reachable" shows "checked ... ago". Leave the page open for 11 minutes and reopen it. - [ ] The check has run again.
8. With Music Assistant connected, cut the network of the machine that runs it. - [ ] Within 40 seconds the speaker picker and Connections show it as unreachable, not connected. Reconnect it. - [ ] Players come back.
9. Start the tray on Windows after the setup script's logon task started the agent. - [ ] "Restart agent" is enabled. - [ ] Choosing it restarts the agent and the web page reconnects. - [ ] Open the tray menu and leave it open while you stop and start the agent from another window. Does the open menu repaint with the new text, or only on the next open? This is not verified in code: write down what you see.
10. Start a copy job, close the web page, and open the tray menu. - [ ] The Jobs submenu lists the job with its progress. - [ ] Clicking it opens the web page on that job in the task panel.
11. **Folder sizes on a drive without live updates.** On the Linux peer, take away the live change feed as in step 6 (`sudo sysctl fs.inotify.max_user_watches=1024`, restart the tray agent) and wait until its index dot says "re-checked ...". On A, open a folder on the peer that holds a subfolder with a few large files, and note the subfolder's size. - [ ] The pane's chip never reads plain "live": it reads "live · sizes ... old" (or "indexed · verifying…" for a moment first), and its tooltip says the folder sizes are not live, why (this drive has no live change feed, with the reason) and when the drive is checked again. - [ ] The subfolder's size is in italics, and its tooltip says "Folder sizes are not live" and the time they are from. Open the subfolder in a second pane and delete some of the large files there (or in a terminal on the peer, then click the chip to refresh). - [ ] Within a few seconds the parent pane's size for the subfolder goes down by what you deleted. - [ ] The chip still does not read plain "live". Restore the limit (`sudo sysctl fs.inotify.max_user_watches=2097152`) and restart the tray agent. - [ ] Once its first walk has finished, the chip reads "live" again and the sizes are no longer in italics.

## Part 11 — Logs, problem reports and storage

Needs rCommander 0.1.5 signed in as the owner in a browser on the same computer. None of this has been tried on a real computer before, so be exact and write down what you see. Steps 7 to 9 need a spare folder on another disk or partition. Report problems as described under Reporting.

1. Open **Settings ▸ Machine ▸ Logs**. - [ ] The log level, how long to keep files, the total size limit and the console size per task are there. - [ ] **Open logs folder** moves the focused pane to the `logs` folder inside your data folder, and it holds a file named `agent-` and today's date.
2. Choose **Help ▸ Open logs folder**. - [ ] The focused pane goes to the same folder. Stop the agent (tray ▸ Stop agent) and choose **Open logs folder** in the tray menu. - [ ] The tray opens the folder in the system file manager, with the agent stopped. Start the agent again.
3. Choose **Help ▸ Report a problem...**. Type "test" in the box. - [ ] The window shows "Nothing is sent by rCommander" before any button. - [ ] After Build, a list of files with sizes appears (`summary.txt`, `setup.txt`, `agent.log`, `config.txt`, at least). - [ ] Click each file: its text shows, and your folder names, computer names and addresses appear as things like `d1`, `machine-1`, `ip-1`. - [ ] Look for your user name, a computer name and a password or key anywhere in the files. Write down any you find, even a single word.
4. Untick **Mask paths, names and addresses** and look again. - [ ] The real names show, but passwords and keys still read `***`. Tick it again.
5. Click **Save bundle...**. - [ ] A zip named `rcommander-report-` with the date and time downloads. - [ ] Open it: the files are the ones you previewed. Click **Open GitHub issue**: - [ ] A new GitHub page opens with the form filled in, and "Diagnostics bundle" says to drag the zip into the box. Close it without sending.
6. Make a task fail, right-click it. - [ ] **Report this...** is there, and the window offers "This job". Build it. - [ ] `job.log` holds the console and the error. Then stop the agent from Task Manager or with `kill -9` (not the tray), start it again and reload the page. - [ ] A message says rCommander stopped unexpectedly last time and offers **Report...**. - [ ] **Report...** builds a bundle that covers the minutes before the stop. - [ ] The message does not come back after you dismissed it and reloaded.
7. Open **Settings ▸ Storage**. - [ ] The data folder, where that choice comes from and the free space are shown. - [ ] Every row says whether it can be rebuilt, is history or is yours, and the sizes add up to about the folder size in your file manager. - [ ] Click Clean on the thumbnail row: the text before the click says what goes and what stays, and afterwards "Freed ..." appears. - [ ] The Yours rows have no Clean button.
8. **Move the data, Windows.** Click **Move...**, enter an empty folder on another drive. - [ ] It refuses a folder that is not empty or has too little free space. - [ ] The commands stop the agent, wait for it, copy with robocopy, check the result and run `setup.ps1 update -DataDir`. Run them in PowerShell. - [ ] The agent comes back, **Settings ▸ Storage** shows the new folder, and your bookmarks, settings and the failed task from step 6 are still there. - [ ] Make the copy fail (fill the target or unplug it) and run again: the commands stop before the setup step and the old folder is untouched. Move the data back the same way.
9. **Move the data, Linux user install.** Same as step 8. - [ ] The commands stop the agent, wait until its port is free, copy with `cp -a` and run `setup.sh update` with `Agent__DataDirectory` set. - [ ] Afterwards the agent runs on the new folder and the old one is unchanged. On a `--system` install: - [ ] **Move...** shows no commands and explains that the folder is fixed and how to move it by hand.
10. In **Settings ▸ Storage** set a budget a little below the total of the History and Rebuildable rows. - [ ] Within about 10 minutes the page lists "Recent cleans" saying what was cleared and how much, and the total comes down. - [ ] Today's log file and your recent tasks are still there. Set the budget back to 0.

&nbsp;

---

## Part 12 — New in 0.1.6

Needs rCommander 0.1.6 signed in as the owner. Steps 1 to 4 and 8 need two machines in LAN mode with the same shared key (machine A, where your browser runs, and machine B); step 1 is best done while machine B still runs 0.1.5. Report problems as described under Reporting.

1. **Update every machine.** Open **Help ▸ About ▸ System**. - [ ] Each machine shows its version and when it last checked for a new release. - [ ] **Check now** on a machine changes that time. - [ ] A machine that was never checked or cannot be reached reads as unknown, never as up to date. Click **Update all**. - [ ] Every machine checks first, then the other machines update before this one, and the page comes back on the new version.
2. **Roll back one machine.** On machine B's card click **Roll back**. - [ ] It asks first. - [ ] Machine B comes back on its previous version and the card says so. Update it again from its own card. - [ ] A machine that cannot be updated with one click (for example a Linux system install) shows why and the command to run by hand, instead of a button.
3. **Machine properties.** Right-click machine B in a pane header, in the machine picker and in the folder tree, and choose **Properties...**. - [ ] Each time **Help ▸ About ▸ System** opens on machine B's card. - [ ] With machine B stopped, the card says why it is not online.
4. **Jobs on other machines in the tray.** Start a large copy on machine B (from the browser, with machine B as the target). Open the tray menu on machine A ▸ **Jobs**. - [ ] The job is listed under a line with machine B's name. - [ ] Clicking it opens rCommander with the task panel on that job. - [ ] With machine B stopped, the tray says machine B's jobs could not be read, instead of showing nothing.
5. **Opened copies.** Open a file from machine B with **Shift+Enter**, close the app, and open the same file again. - [ ] The second open is quick: the copy on this computer is reused, not downloaded again. Edit and save the copy, then open the file again. - [ ] A fresh copy opens and your edited one is kept. Open **Tools ▸ Opened copies...**. - [ ] It shows how many copies there are and how much space they take. - [ ] **Remove all unchanged** removes only the copies you did not edit. - [ ] **Remove all, losing changes** asks once, names how many edited copies go, and then removes them. In **Settings ▸ Storage**: - [ ] the "Opened copies" row's Clean removes unchanged copies only.
6. **Open in the default app on Windows.** Repeat Part 9 step 2. - [ ] Each app comes to the front. - [ ] A file type with no app says so, with no Windows error. - [ ] No "Open with..." entry is offered anywhere.
7. **Folder sizes and the index dot.** Hover a folder's size in a file list, then in the thumbnail grid. - [ ] The tooltip says where the number comes from and how old it is, for example "From the index, as of 14:03 (3 min ago)". - [ ] It mentions the index still building only while it really is. On Windows, look at the index status dot after the first check of `C:\`. - [ ] It does not stay blue because of folders such as `C:\Windows\CSC` or System Volume Information. Click the dot, untick that drive and tick it again. - [ ] A real "partial" warning (folders you yourself cannot open), if there was one, is still shown afterwards.
8. **SMB shares and network paths.** On machine B open **Settings ▸ Machine ▸ Sharing** and add a share that its file server really serves (name, folder, read-only). On machine A, in a pane on machine B inside that folder, choose **Copy full path** on a file. - [ ] The clipboard holds a path starting with two backslashes and machine B's name. - [ ] **Shift+Enter** on a file there opens it in place, without copying the whole file first. - [ ] Outside a shared folder, Copy full path gives machine B's own path.
9. **Dialogs.** Open **Help ▸ About**, then a copy dialog (**F5** in the Total Commander layout). - [ ] They are bigger than in 0.1.5 and never larger than the window. - [ ] Dragging the grip in the bottom-right corner resizes them, and Alt+arrow keys do too (Shift+Alt for bigger steps). - [ ] Close and reopen: the size is kept for that dialog. - [ ] In the Columns dialog (right-click the column header ▸ **Column sets…**), Alt+↑/↓ moves a column and does not resize the dialog. - [ ] The copy dialog shows each machine's colour mark beside the source and the target, dimmed for a machine that is not online.
10. **Multi-rename.** Mark a few files and open multi-rename. - [ ] The preview's Old name and New name columns can be dragged wider or narrower, and double-click fits them. - [ ] Names stay on one line, with the full name on hover. - [ ] "Changed only" hides the rows that do not change.
11. **Speakers (needs Music Assistant).** In **Settings ▸ Connections**, give Music Assistant a wrong token and save. - [ ] The speaker picker and Settings keep saying the token was refused, with the time it was first refused, for a few minutes; they never switch to "not reachable" in between. Put the right token back.

&nbsp;

---

## Part 13 — New in 0.1.7

Needs rCommander 0.1.7 signed in as the owner, in Chrome or Edge. Steps 3 to 6, 10, 15 to 18, 26 and 31 need two machines in LAN mode with the same shared key (machine A, where your browser runs, and machine B). rCommander across several machines has only ever been tested with two, so these steps use two; with more machines, write down what you see. Step 32 needs Music Assistant. Report problems as described under Reporting.

1. **Install it as an app.** On machine A open rCommander at `http://localhost:8223` (the default port; use yours if you changed it). Choose **Help ▸ Install rCommander as an app...**. - [ ] The dialog says "Install rCommander as an app" with an **Install** button, or "Install from the browser" if the browser keeps its own offer in the address bar. Install it (the button, or the install icon at the right of the address bar). - [ ] rCommander opens in its own window, without the browser's tabs and address bar. - [ ] The Start menu (Windows) or the app launcher (Linux) lists "rCommander" with the rCommander icon. - [ ] In the app window, **Help ▸ Install rCommander as an app...** says "rCommander is running as an app." Close the window and start it from the Start menu. - [ ] It opens where you left off.
2. **Only localhost installs.** On machine A open rCommander at machine B's LAN address (for example `http://192.168.1.20:8223`). Choose **Help ▸ Install rCommander as an app...**. - [ ] The dialog says "This address cannot install apps", names that address, and tells you to open `http://localhost:<port>` on that computer instead. In Firefox: - [ ] the dialog says "This browser cannot install apps" and suggests Chrome or Edge.
3. **A request for a machine that is switched off.** Open a pane on machine B and show a folder with a test file in it. Stop the agent on machine B (or switch the machine off) and wait until its mark in the pane header is dimmed. Rename the test file in that pane. - [ ] A toast says machine B "is offline. Held: it will be sent when ... is back." with a **Cancel** button. - [ ] The task panel shows the rename as "waiting for machine B". - [ ] The row of the file is not dimmed or locked. Start machine B's agent again. - [ ] Within a few seconds the row reads "checking…", then "sent, running on machine B", then the job ends Completed. - [ ] The file is renamed once on machine B (refresh the pane), not twice.
4. **The order is kept.** With machine B stopped again, create a new folder there, then copy a file from machine A into that new folder (two requests). - [ ] The second one reads "waiting for machine B (1 ahead)". Start machine B. - [ ] The folder is made first, then the copy lands in it.
5. **The files changed meanwhile.** With machine B stopped, rename another test file there. On machine B itself, while its agent is stopped, edit and save that file (or replace it). Start machine B's agent. - [ ] Before sending, rCommander asks: "Since you asked, on machine B: ... changed (...). Send it anyway?". Answer **No**. - [ ] The job ends Cancelled with "Not sent: the files on machine B changed." - [ ] The file on machine B is not renamed. Repeat and answer **Yes**: - [ ] the rename runs once.
6. **Cancel and restart.** Hold one more request for stopped machine B, then cancel it from the toast or the task panel. - [ ] It ends Cancelled and nothing happens on machine B when it comes back. Hold another one, restart the agent on machine A (tray ▸ Restart agent), then start machine B. - [ ] The held request is still in the task panel after the restart and is sent once when machine B is back. - [ ] **Settings ▸ Storage** lists "Held requests for machines that are off" with no Clean button.
7. **Updates with the app window open.** Repeat Part 4 with the app window from step 1 open. - [ ] After the update the app window shows the new version (Help ▸ About) without reinstalling the app.
8. **Favourites: the star.** Open a folder, for example `D:\Photos`. - [ ] The pane header shows an empty star after the drive button. Right-click the star and choose **Add this folder**. - [ ] The star fills, and it stays filled in every pane that shows this folder. If you used bookmarks in 0.1.6: - [ ] they are all there as favourites, and m or ' with a letter still jumps to them. Right-click the star again and choose **Remove this folder**. - [ ] The star is empty again.
9. **Favourites: menu, groups and keys.** Add three or four folders as favourites. Click the star (or press **Ctrl+D** with the Total Commander keys). - [ ] The favourites menu lists them, each with a key (1-9, then a-z); pressing that key opens the folder. Open **Configure...** (in the menu, or **Go ▸ Favourites**). Add a group, move two favourites into it (drag, or **Move to**), add a separator, rename one to `&Holiday`, and use **Alt+↑/↓** to reorder. - [ ] The menu shows the group as a submenu, a line where the separator is, and H as the key of Holiday. - [ ] A group inside a group inside a group works; a fourth level is not offered. Give one favourite a second folder (and machine) for the other pane, then choose it from the menu. - [ ] Both panes go to their folders, and the entry shows ⇄. - [ ] The favourites panel (**View ▸ Panels ▸ Favourites**) shows the same tree.
10. **A favourite on a machine that is switched off (two machines).** Add a folder on machine B as a favourite, then stop the tray agent on machine B. Open the favourites menu. - [ ] That favourite is dimmed and its tooltip says why. - [ ] Choosing it shows a message at once instead of waiting. Start machine B again. - [ ] The favourite works again.
11. **Recent folders.** Visit a few folders, then open the favourites menu ▸ **Recent folders**, and **Go ▸ Recent folders**. - [ ] The folder the pane is in now is not listed in either. - [ ] **History** in the favourites menu lists this pane's back list, newest first, with the current folder marked.
12. **Settings, one section at a time.** Open Settings and click a section on the left (for example Files and lists). - [ ] Only that section is shown. Click **All** at the top. - [ ] Every section is shown, and the left side follows as you scroll. Pick a section, close Settings and open it again. - [ ] It opens on that section. Type a word in the search box. - [ ] Matches from every section show, grouped by section; clearing the search goes back to the section you picked.
13. **Simple and Advanced settings.** In **Settings ▸ Machine**, look at the list with **Show advanced settings** off. - [ ] Everyday options only: on/off switches, drives, LAN mode, passwords and the like. Turn **Show advanced settings** on. - [ ] Limits, intervals, caches and tool overrides appear, each with an "Advanced" tag, a faint tint behind the row and the same colour on the switch, readable in a light and a dark theme. Change one advanced value and turn the switch off. - [ ] That row stays in sight, tagged "Advanced · changed". - [ ] A search for an advanced setting finds it with the switch off.
14. **Storage words.** Open **Settings ▸ Storage**. - [ ] The rows read in plain words, such as "Search index", "Files unpacked from archives", "Copies between machines", "Task output", "Tray agent log" and "Sessions and signed-in browsers". - [ ] Your own data names favourites and folder looks.
15. **Search every machine (two machines).** Click **Search** in the toolbar (or press **Ctrl+Alt+F**; **Alt+F7** in the Total Commander keys). Type part of a file name that exists on both machines. - [ ] Results appear while you type, newest first, each with its machine's colour mark. - [ ] The chips (Photos, Videos, Music, Documents, Archives, This week, This year, Over 100 MB, Over 1 GB, Files only) narrow the list and change the text in the box to match; clicking a machine chip leaves that machine out. Open **Syntax** and click a few examples. - [ ] They are put into the box: try `"a phrase"`, `holiday or summer`, `-draft`, `/^IMG_\d+/`, `size:>10mb`, `modified:2024`, `ext:jpg,heic`, `path:photos`. - [ ] An unknown word such as `colour:red` shows an error and searches nothing. This has not been tried on real machines before: be exact about what you see.
16. **Search results as a file list (two machines).** Press **Enter** (or **Open in pane**). - [ ] The pane shows the results with a Machine column after Folder, and the header says "Fleet search: ..." with the count. - [ ] Sort, mark, rename and trash work as in any folder. Press **Enter** on a photo. - [ ] It opens in the viewer, and the arrow keys step through the other results, also those on the other machine. Press **Enter** on a folder hit. - [ ] That folder opens on its machine. Right-click a file hit and choose **Show in its folder** (also **Go ▸ Show in its folder**). - [ ] The pane goes to the folder that holds it. - [ ] **Edit search** brings the box back with your text. Leave the results. - [ ] The pane has its own sort back.
17. **Machines that were not searched (two machines).** Stop the tray agent on machine B and search again. - [ ] The top of the box and the pane header name machine B and say it is offline (with since when), never just showing fewer results. With machine B running 0.1.6, if you still have it: - [ ] it says machine B "needs an update to search". With the index switched off on machine B: - [ ] it says so.
18. **Copy results from two machines into one folder (two machines).** Make two files with the same name, one on each machine (for example `notes.txt`), and one more file that is only on machine B. Search for them, mark the results from both machines, open an empty folder on machine A in the other pane and press **F5** (Copy). - [ ] A dialog lists each clashing name with both sides (machine, size, date) and says nothing is asked later. - [ ] **The same for all** sets every row; each row can also be set on its own. - [ ] With two files of the same size and time, "Skip identical ones" sends one of them only. Start it. - [ ] One job in the task panel copies from both machines, and every file lands directly in the folder, by the choices you made. - [ ] Undo removes them again.
19. **The Sort button.** Switch a pane to the thumbnail grid, then to Miller columns. - [ ] The status bar shows how the list is sorted, for example "Sort: Modified ↓". Click it. - [ ] It offers the same choices as the column headers in Details, including a secondary sort, and the list follows.
20. **Thumbnail zoom.** In the thumbnail grid drag the slider in the status bar. - [ ] The thumbnails grow and shrink from 64 to 512 px; S, M, L and XL are marks on the slider. Hold **Ctrl** and turn the mouse wheel over the grid. - [ ] It zooms too, and the page itself does not zoom.
21. **Folder looks: save one.** Open a folder of photos, for example `D:\Photos`, and set it up: thumbnail grid, a large zoom, sorted by Modified newest first. Choose **View ▸ Folder look ▸ Save this folder's look...**. Name it "Photos", choose this folder with its subfolders, mark the list mode Locked and the sort Initial, and save. - [ ] A chip in the pane header says "Photos". Go to a folder outside `D:\Photos`. - [ ] The pane is back to how it was before, with its own list mode and sort. Go back into `D:\Photos` and into one of its subfolders. - [ ] The look is applied in both.
22. **Folder looks: Initial and Locked.** In `D:\Photos` change the sort. - [ ] It changes at once (Initial) and lasts until you leave the folder. Switch to the Details view. - [ ] Because the list mode is Locked, a question appears at the chip: **Change for this folder**, **Just for now**, **Cancel**. **Cancel** keeps the grid; **Just for now** switches until you leave; **Change for this folder** switches and keeps it for the folder from now on. - [ ] A locked sort shows a lock beside the sort arrow in the column header.
23. **Folder looks: the chip, the icon and editing.** Go to a folder without a look. - [ ] A faint palette icon sits in the pane header. Click it. - [ ] It offers your saved looks (pick "Photos" to give it to this folder) and **Save this folder's look...**. Back in `D:\Photos`, change the zoom, then click the chip ▸ **Edit...**. - [ ] The dialog starts from what the pane shows now, with "saved: ..." beside each value that differs (click it to keep the saved one). - [ ] The button says **Update**, and **Save as new** keeps "Photos" and makes a new look. Click the chip ▸ **Back to the pane's own settings for now**. - [ ] The pane shows its own settings, and the chip offers **Apply the look again**. The chip ▸ **Use another look** switches to another saved look. The chip ▸ **Remove from this folder**. - [ ] The chip is gone and the pane keeps its own settings. **Settings ▸ Files and lists ▸ Folder looks** lists the looks with the folders that use them, and deletes a look after a second click.
24. **The index badge.** Look at a pane's header while the index is healthy. - [ ] Next to the machine button there is no badge, and the free space in the status bar never moves. Turn a drive's index off in the index popover, or pause the index (**View ▸ Indexing**). - [ ] A small badge appears next to the machine button; its tooltip says what is wrong, and a click opens the per-drive popover. Turn it on again. - [ ] The badge goes away once the index is ready. On Windows, with an elevated install, create and remove a temporary folder from PowerShell (`mkdir C:\rc-temp-test; rmdir C:\rc-temp-test`). - [ ] The index does not start re-reading the whole drive (no checking badge for minutes).
25. **Folders the index cannot read (Windows).** Make a test folder, for example `D:\rc-locked`, and in its Properties ▸ Security deny your own account "List folder contents". Restart the tray agent (tray ▸ Restart agent) and wait for the index check to finish. - [ ] The index popover names `D:\rc-locked` and says access is denied. - [ ] **Skip this folder** asks first, then leaves it out of the index and search, and the warning goes away. Before you skip it, turn the drive off and on in the popover: - [ ] the warning stays until the folder can be read or is skipped. If a drive has a damaged folder: - [ ] the popover says it is damaged and shows `chkdsk X: /f` (with that drive's letter) and a **Copy** button that copies the command. Remove the deny rule and the test folder afterwards, and take its entry out of the index excludes in **Settings ▸ Machine** (search for "exclude").
26. **Update checks shared between machines (two machines).** Open rCommander on machine A, or open the tray menu there. Then open **Help ▸ Check for updates** and **Help ▸ About ▸ System** on machine A and on machine B. - [ ] Both say "latest x.y.z (checked by <machine> N min ago)", naming the machine that checked, and the tray's Updates submenu says the same. - [ ] Opening the tray menu again within 15 minutes does not check again (the time stays). - [ ] When a machine's own check shows something else than another machine reported, it shows its own result plus "<machine> reported x.y.z, not confirmed here". - [ ] A machine still installs only a release it checked itself. Only tested with two computers so far.
27. **What's new.** Choose **Help ▸ What's new**. - [ ] Every version is listed, newest first, all the way back to 0.1.0, not only the version you run.
28. **Help ▸ About.** Open **Help ▸ About**. - [ ] It is taller than in 0.1.6 and never larger than the window. - [ ] Its first page links to the releases, the changelog, the wiki (quick tour, script cookbook), this install and test guide, bug reports, known issues and Discussions; each link opens the right page. - [ ] The buttons **What's new**, **Keyboard shortcuts** and **Report a problem** open those.
29. **The top bar and toolbars stay one line.** Make the browser window narrower step by step. - [ ] The top bar and every toolbar stay on one line: labels turn into icons first, then parts move into a **»** button at the end of the bar. - [ ] The **»** menu lists them, works with ↑ ↓ and Enter, and Esc closes it. Widen the window again. - [ ] The parts and their labels come back. Right-click a part and choose **Always show**. - [ ] It stays on the bar when narrowing (until even the pinned parts do not fit). Right-click another and choose to keep it always in the » menu. - [ ] It is only in the menu. **Show all by room again** in the toolbar's right-click menu undoes both.
30. **Default app in front, and a type with no app.** Repeat Part 9 step 2. - [ ] Each app comes to the front of the browser. - [ ] A file type with no app says "No app is registered for ...", with no Windows error or dialog. - [ ] No "Open with..." is offered.
31. **Another machine's file through its shares (two machines).** Repeat Part 9 steps 6 and 7. - [ ] A file in a folder machine B's file server shares (also a share its rCommander does not list, such as Samba in a container, or a drive you mapped to it) opens in place, and the toast says which way it went. - [ ] **Copy full path** gives the same `\\` path. - [ ] A copy is made only when no share reaches the file or the file on the share differs, and the message says why.
32. **Now playing on a Music Assistant speaker.** Play a folder of music on a Music Assistant speaker from rCommander. - [ ] The now-playing bar and **Playback** panel show the song that plays. In Music Assistant itself, add another song to that speaker's queue and play it (or start a radio there). - [ ] Within a few seconds rCommander shows that song, marked "added in Music Assistant", and no song in rCommander's own queue is shown as current. - [ ] The title never stays on an old song while the progress bar keeps moving. Skip back to one of rCommander's songs in Music Assistant. - [ ] rCommander marks that song as current again.
33. **Free space per drive.** Click a pane's drive button (or press Alt+F1). - [ ] Every drive shows a bar and "N free of M" under its name, and the same numbers as the status bar for the drive you are on. - [ ] A drive with less than a tenth free has a red bar. - [ ] Hovering a drive shows how much of it is used.
34. **Drives and machines apart.** - [ ] The drive button lists only drives, never machines. Click the machine button (in a narrow pane, or when the machines do not fit). - [ ] It lists only machines. With more than nine machines (only if you have them) the list starts short (this machine, the one shown, the ones online) with **Show all N machines** below it, and typing part of any name finds that machine.
35. **A pane header with many machines.** Make a pane narrow, or split until panes are small. - [ ] The row of machines folds into one machine button before it pushes anything away: the drive button, the star, the path and the filter stay in view. Make the pane wide again. - [ ] The row comes back.
36. **Settings ▸ Connections and Storage.** Open each with this machine chosen. - [ ] The machine list names this machine; it is never an empty box.
37. **Music started in Music Assistant on a group (needs Music Assistant with a speaker group).** In the Music Assistant app, start music on a group of speakers (not from rCommander). Open the **Playback** panel. - [ ] Music started in the MA app on a group shows in rCommander with the right track and position; pause, next and volume work. In detail: - [ ] one section for the group, "on <group> with <speaker>, <speaker>, …", and no section of its own for any speaker in the group. - [ ] The title and artist are the track MA plays, and the time matches MA's app within a few seconds (never stuck at the end of the track). - [ ] Play/pause pauses and resumes every speaker of the group; next and previous change the track in MA. - [ ] The volume slider moves the group's volume in MA (all speakers together). - [ ] A seek in MA's app moves rCommander's time within a few seconds. - [ ] In **Play on…**, a speaker of the group says "in <group>". - [ ] Take one speaker out of the group in MA: within a few seconds it is gone from "with …" and the picker no longer says it is in the group.

&nbsp;

---
&nbsp;

---

## Part 14 — Wallpapers

Needs a build with wallpapers, signed in as the owner. Step 5 needs a laptop on battery; step 6 needs a second browser signed in as a guest. The script on top and the script editor are in Part 19. Report problems as described under Reporting.

1. **Pick one.** Open **Help ▸ About** and click **Choose a wallpaper…** (or **View ▸ Wallpaper ▸ Wallpaper settings…**). - [ ] The Wallpaper row starts with None, then The Long Walk, Slow Drift, Fireflies, Aurora and the rest, each with a preview. - [ ] Clicking one turns the wallpaper on behind the window and the panes turn see-through. - [ ] Press **Ctrl+Alt+B**: everything is solid again and nothing animates. Press it again: it comes back.
2. **Live wallpapers.** Pick The Long Walk. - [ ] The sky matches your local time of day and the clouds drift very slowly. Pick Fireflies and Slow Drift. - [ ] They move gently and take their colours from your theme. In the browser's developer tools, Performance tab, the page is idle between frames.
3. **Your own picture and video.** Click **Add a picture or video…** (or drop a file on the box around it) with a photo. - [ ] A wallpaper with its name appears under your own and is shown. - [ ] A text file or SVG is refused with a message naming the allowed types. Add a short MP4. - [ ] It plays muted and loops; with the tab in the background it pauses.
4. **Depth and readability.** Press **Ctrl+Alt+Shift+B** repeatedly. - [ ] A toast says "Depth: Flat", "Depth: Glass", "Depth: Focus" in turn. - [ ] In Focus the pane you click stays clearer than the others. Pick a very bright photo with a light-on-dark theme. - [ ] Text stays easy to read; a surface that had to be made more solid says "Raised to ... % so text stays readable" under **More**.
5. **Battery and reduced motion (laptop).** Unplug the laptop with a live wallpaper on. - [ ] It stops moving (one frame) and the blur turns off. Turn on "reduce motion" in the operating system. - [ ] A live wallpaper shows one still frame.
6. **A guest.** Sign in as a guest in another browser. - [ ] The dialog shows None and the built-ins only: no **Add a picture or video…**, no **New script…**, no **Open a wallpaper file…**. - [ ] On a live wallpaper the button reads **Show script** and opens the text read-only, with no Save. - [ ] Ctrl+Alt+B works there too.
7. **Share one.** Under **More** click **Export to a file…**, then **Open a wallpaper file…** with that file. - [ ] A `.rcwall.json` is saved, and opening it adds the wallpaper with its picture.

## Part 15 — Windows installer

Windows only. `rCommander-Setup.exe` is new. So far it has been tried on one Windows 11 PC: dry runs (`--dry-run --debug`, nothing changed), a real repair, and its Connect screen. A real first install, update and uninstall through the exe have not been tried yet. It is worth testing a bit, but it should work fine; go step by step, start with step 1, and report anything odd as described under Reporting. Step 6 needs a second computer.

1. **Dry run first.** Put `rCommander-Setup.exe`, `rCommander-<version>.zip` and `SHA256SUMS` in one folder. Before running anything, write down what is on the PC now: whether the folders `%LOCALAPPDATA%\Programs\rCommander` and `%LOCALAPPDATA%\rCommander` exist, the output of `schtasks /Query /TN "rCommander Agent"`, the output of `Get-NetFirewallRule -Group rCommander`, and whether Installed apps lists rCommander. Then open PowerShell in that folder, run `.\rCommander-Setup.exe --dry-run --debug`, go through the screens and press Install. - [ ] The steps tick off and say nothing was changed. - [ ] Afterwards your written-down list is exactly the same: no new folder, task, firewall rule or Installed apps entry. - [ ] No console window appeared and no `%TEMP%\rCommander-setup-*` folder is left.
2. **The start screen.** Double-click the exe with no arguments. - [ ] Windows may show "Windows protected your PC" (the exe is not signed): choose **More info**, then **Run anyway**. Note what you saw. On a PC with Smart App Control on, note that it was blocked and stop here: that is expected while rCommander is unsigned. - [ ] The zip is listed with its size and "checksum OK". - [ ] "What will happen" names the program folder, the data folder, the two logon tasks, the two firewall rules and the Installed apps entry, with real paths.
3. **Install.** Keep both checkboxes ticked and press **Install**. - [ ] Windows asks for permission once, for the firewall, and no console or PowerShell window shows up at any point, including while that question is open. - [ ] Each step ticks off and the last one removes the temporary folder. - [ ] The done screen lists what changed and nothing that did not happen.
4. **What it really did.** - [ ] `%LOCALAPPDATA%\Programs\rCommander\<version>` exists and `current` points to it. - [ ] The tray icon is by the clock and <http://localhost:8223> opens. - [ ] **Settings ▸ Apps ▸ Installed apps** lists rCommander with its version. - [ ] A copy of the setup program sits in `%LOCALAPPDATA%\Programs\rCommander`. - [ ] The zip and `SHA256SUMS` you downloaded are untouched.
5. **Connect, first computer.** Press **Next: connect your computers** and choose **This is my first computer**. - [ ] A key is shown with **Copy** and **Save to a file…**. - [ ] The key shows nowhere else: not in the step list, the log or a saved summary. - [ ] The checklist ticks only what is true now (LAN mode, firewall rules, key set); "another computer reached" says none yet.
6. **Connect, second computer.** Install there as in steps 2 and 3, then choose **I already use rCommander on another computer** and paste the key. - [ ] A key shorter than 32 characters is refused in plain words. - [ ] With LAN mode off on this computer before, the Connect screen shows **LAN mode is on** after the restart (Join turns it on, as the first computer's choice does), and it restarted once. - [ ] The first computer shows as connected within about a minute. Paste a wrong key once: it says "different key". Run the exe again on a computer that is already connected and choose **Connect your computers**: - [ ] it says it is already connected and names the other computer, with no choice to make; **Use a different key…** shows the two choices.
7. **Run it again.** Double-click the exe once more. - [ ] It says rCommander is already installed, with version, running state, LAN mode and folder. - [ ] With only the same zip next to it, Update is not offered; **Repair** and **Connect your computers** are.
8. **Update.** Put a newer zip next to the exe, run it and choose **Update**. - [ ] Settings, favourites and index are still there, and the old version stays as the one to go back to. - [ ] **Installed apps** shows the new version.
9. **Repair.** Delete the `rCommander Tray` logon task (Task Scheduler), run the exe and choose **Repair**. - [ ] The task is back and the tray icon starts.
10. **Uninstall, keeping data.** In **Installed apps** choose rCommander ▸ **Uninstall** (try **Modify** once as well). - [ ] The window lists what will go, with sizes, and says the .NET runtime stays. - [ ] "Also delete my data" is unticked; leave it. - [ ] After a later install your settings, favourites and folder looks are all back. - [ ] Afterwards the program folder, logon tasks, firewall rules and Installed apps entry are gone, `%LOCALAPPDATA%\rCommander` is still there, and no window flashed up. - [ ] The summary says the setup itself is removed when you close the window; after closing, the setup copy and the program folder are gone within a few seconds.
11. **Uninstall, deleting data.** Install again, then uninstall with the data box ticked. - [ ] The window named the data folder and its size and said it cannot be undone, and the folder is gone afterwards.
12. **Cancel and failure.** Start an install and press **Cancel** while a step before "stopping rCommander" runs. - [ ] Nothing was stopped or switched and the temporary folder is gone. Optional: with winget missing and the .NET 11 runtime missing, the runtime step fails in plain words with buttons to try again or open the download page.
13. **Say no, twice open, odd folders.** Uninstall first. (a) Install with LAN on and answer **No** when Windows asks about the firewall. - [ ] The install still finishes: the firewall row says permission was declined and the rules were not added, the done screen lists it under Not done, and the saved summary says so too. - [ ] On the Connect screen **Add the rules** asks again and adds them. (b) With the setup window open, double-click the exe again. - [ ] A small message says rCommander Setup is already open; no second window. (c) Before installing, press **Change folders…** and type a folder that already holds files (for example your Downloads folder), then a relative name such as `Apps`. - [ ] The first becomes `<that folder>\rCommander` and the screen says so before Install; the relative name is refused in plain words.

## Part 16 — Phones, tablets and e-readers

Needs a phone, tablet or e-reader that offers file transfer (MTP) over USB, and a cable. So far this has been tried with one e-reader, a Supernote Nomad, on Linux with KDE: browsing, opening files, copying both ways, overwriting, new folder, rename and delete. Linux without KDE, Windows and every other device have not been tried, so those reports are the most useful ones. Delete on a device is permanent (there is no recycle bin there), so work in a test folder. Report problems as described under Reporting.

1. **The device is a drive.** Plug it in, unlock it and allow file transfer. Open the drive picker. - [ ] A Devices group shows the device under its own name, one drive per storage, with its size and free space. - [ ] Inside it, the header says "MTP device · not indexed · no undo".
2. **Browse.** Open a few folders. - [ ] Names, sizes and dates match what the device or your system's file manager shows.
3. **Copy from the device.** Copy a folder from the device to a disk. - [ ] Every file arrives with the device's date, and no file ending in `.rcpart` is left behind.
4. **Copy to the device.** In a test folder on the device, copy a file of about 50 MB onto it, then copy it again and choose to overwrite. - [ ] It appears on the device, and no `.rcpart` file is left. - [ ] After the overwrite there is one file, the new one.
5. **New folder, rename, delete.** Make a folder, rename it, rename a file in it, then delete the folder. - [ ] Delete offers to delete permanently and says there is no recycle bin. - [ ] The device shows the result.
6. **Viewer and thumbnails.** - [ ] A PDF or picture on the device opens in the viewer, and pictures get thumbnails. - [ ] A file above 256 MB does not open in the viewer and says to copy it to a disk first.
7. **Pull the cable.** While a large file copies onto the device, pull the cable. - [ ] The task fails within a few seconds and says the device is gone. - [ ] After plugging it back in, a leftover `.rcpart` file on the device can be deleted. Do the same while copying from the device: - [ ] no half-written file is left on the disk under the real name.
8. **Another program has it.** Open the device in your system's file manager first, then in rCommander. - [ ] On Linux with KDE both work at the same time. - [ ] Elsewhere, rCommander names the program that holds the device and offers Retry; after you close that program, Retry opens it. - [ ] About 30 seconds after you last used the device in rCommander, or at once with **Release device** in the drive's right-click menu, the other program can have it again.
9. **From another computer.** On another of your computers, open this computer's device in rCommander. - [ ] It lists and browses. - [ ] Copy a folder from it straight to that other computer: every file arrives, with the device's dates. - [ ] Copy a file of about 50 MB from that other computer into a test folder on the device: it appears whole and no `.rcpart` is left. - [ ] Pull the cable during that copy: the task says the device is gone and nothing half-written stays under the real name.
10. **Windows.** Plug the device into a Windows PC and repeat steps 1 to 5. - [ ] They work there too. Tried once, with one e-reader on Windows 11: every other device is still new ground.
11. **Straight into the storage.** Unplug the device, plug it back in and open it from the drive picker before anything else. - [ ] A device with one storage opens straight into it, with no folder named with a row of numbers on the way. - [ ] A device with two (a phone with an SD card) lists them by name, such as "Internal shared storage" and "SD card". Not yet tried with a real device.
12. **Drop into the device.** Drag a file and a small folder from your desktop onto a test folder on the device. - [ ] Both arrive whole, with no `.rcpart` left. Drop the same file again. - [ ] It is handled as on a disk, and keeping both gives `name (2)`. - [ ] Note whether the device kept the file's date or stamped its own.
&nbsp;

---

## Part 17 — New in 0.1.8

Needs rCommander 0.1.8 signed in as the owner, in Chrome or Edge. Steps 12 and 13 need a Linux computer, step 14 a
Windows one. Phones, tablets and e-readers are Part 16.

1. **Word as pages.** Open a `.docx` with headers, footers, a table and a picture in the viewer (F3). - [ ] It shows real pages with their size and margins, the header and footer on each page, the table and the picture. - [ ] A numbered list counts 1, 2, 3. - [ ] The pages stay white with a dark theme. Note anything that is not what Word shows you.
2. **LibreOffice, RTF and old Word.** Open a `.odt`, an `.rtf` and a `.doc` in the viewer. - [ ] The `.odt` and `.rtf` are formatted on a white page. - [ ] The `.doc` shows its text and says "Word 97-2003 document: text only, no formatting." - [ ] The inspector previews all three.
3. **Enter on a document.** Press Enter on a `.docx`. - [ ] With an app for Word documents installed, it opens there. - [ ] Without one, it opens in the viewer, not as a download.
4. **The menu bar diet.** Open each menu in the menu bar. - [ ] Nothing in them acts on one file, tab, column, task, machine or drive, except the basics: undo and redo, cut, copy and paste, copy path, find and filter, new file, new folder, upload, Properties and Sign out. - [ ] Right-click a file, a tab, a column header and the empty part of the list: those actions are there.
5. **Hide and bring back the toolbar.** Turn the main toolbar off from the View menu, then on again. Do the same for the menu bar from the toolbar's right-click menu. - [ ] Both come back, and **Reset panels** is in the menu bar too.
6. **Tab buttons.** Open three tabs in a pane. - [ ] The new tab, split right and split down buttons sit right after the last tab. Change **Settings ▸ Appearance ▸ New tab and split buttons**. - [ ] They move to the right end. Change it back.
7. **Refresh.** In a folder, press Ctrl+R, then choose **Refresh** from a file's right-click menu, then click the pane's "live" label. - [ ] Each time the label says "refreshing…", then "refreshed" in yellow for a moment.
8. **Right-click in the drive list.** Open the drive list (the drive button, or Alt+F1) and right-click a disk, then a machine. - [ ] A menu opens on top of the list, for that disk or machine. - [ ] **Open in new tab** opens it in a new tab and closes the list.
9. **Task panel.** Start two copies of a large folder, let one finish, cancel the other. - [ ] Running and waiting tasks are on top, a thin line, then the finished ones, newest first. - [ ] A click on a task unfolds its progress, speed graph, files and buttons. - [ ] **Clear finished** clears them, and they stay cleared after a reload.
10. **Skip folders in the index.** Open the index details (the badge beside the machine button) on a drive with unreadable folders. Skip three of them quickly, one after another. - [ ] All three are in **Settings ▸ Index**'s list of left-out folders. - [ ] Each shows "skipped · walking again" until the drive has been read again, and only that drive is read. - [ ] **Skip all** asks once and skips the rest.
11. **Status bar and kind chips.** - [ ] The bottom status bar has no index dot or "Index: on/off" chip; the index badge beside the machine button is always there. In fleet search, click the Photos chip twice. - [ ] The second click takes "photos" out of the search again.
12. **Linux: who owns it.** Select a file owned by root, for example in `/etc`. - [ ] The inspector shows its owner and group. Try to rename it. - [ ] It is refused, and the task says who owns it and which user the tray agent runs as.
13. **Linux: a moved-in folder.** Unpack an archive into a temporary folder outside your home, then move the unpacked folder into your home. - [ ] It shows up in the index with all its files, and the index does not read the whole drive again.
14. **Windows: read-only.** Mark a file read-only (Properties in Explorer). - [ ] The inspector says it has the read-only attribute.
15. **Crash notice.** Stop the tray agent from Task Manager (End task), then start rCommander again. - [ ] "rCommander stopped unexpectedly last time" shows once and goes away by itself after about 30 seconds.

&nbsp;

---

## Part 18 — Permissions

Needs the build with the Permissions dialog, signed in as the owner, in Chrome or Edge, and two machines: a Windows 11
computer and a Linux computer (steps 2 to 8, 11 and 13 on the Linux one). Nothing here has run on Linux yet, so write down
everything odd. **Permissions…** is in an item's right-click menu.

1. **Two ways in.** Right-click a file and choose **Permissions…**. - [ ] The dialog opens with the file's current values. Close it with Esc, then click **Owner** (or **Read-only**) in the inspector. - [ ] The same dialog opens for the item the inspector shows, also when that item is on the other machine.
2. **Linux: change and undo.** On a file owned by the tray agent's user, tick Group **Execute**, apply, and check the mode in a terminal. - [ ] Only that bit changed. Press **Undo** on the task. - [ ] The mode is back as it was.
3. **Linux: a folder tree.** Make a folder with a few files and subfolders. Tick **Apply to everything inside**, choose **files**, and remove Others **Write**. - [ ] The preview counted the items before you applied. - [ ] Only files changed; the folders inside did not (the folder you picked changes too). - [ ] Undo restores every item.
4. **Linux: a root-owned folder is refused.** With the tray agent running as an ordinary user, pick a folder owned by root and try to add Group **Write**. - [ ] The preview or the task refuses it with words like "Owned by root. The tray agent runs as <you>; only the owner or root may change its permissions. Run the tray agent as root to change this." - [ ] Nothing offers sudo and the folder is unchanged.
5. **Linux: the same folder as root.** Stop the tray agent, start it as root, repeat step 4. - [ ] The change goes through. Also change the owner to your own user. - [ ] Undo puts both back. Stop the agent and start it as your user again afterwards.
6. **Linux: typing in the boxes.** Open the dialog on a file, type part of a user name in **Owner** and press Enter. - [ ] Enter picks a suggestion and does not apply. - [ ] Ctrl+Enter applies. Then type `755` in the octal field and clear it again. - [ ] Nothing is queued: the preview still says "Nothing to change yet."
7. **Linux: a disk that ignores modes.** On an NTFS or exFAT disk mounted on Linux (a USB stick will do), try to remove Others **Write** on a file. - [ ] The task says "This drive's file system (…) ignores Linux permissions." and does not count the change as done. - [ ] The mode shown afterwards is the old one.
8. **Linux: links and archives.** Make a symbolic link to a file and change permissions on the link. - [ ] The link is skipped and counted as a link; the file it points to is untouched. Open a zip, then right-click an item inside it. - [ ] Permissions… is refused with a note that items inside an archive have none to change.
9. **Windows: read-only.** On the Windows computer open the dialog on a file. - [ ] It shows a **Read-only** checkbox and a list of the access rules, which cannot be edited. Tick **Read-only** and apply. - [ ] Explorer's Properties shows the attribute. - [ ] Undo clears it again.
10. **The other machine.** From the Windows computer open the dialog for an item on the Linux computer. - [ ] It shows the Linux file's mode, owner and group, not Windows ones. - [ ] A change goes through and Undo works from the Windows computer.
11. **Preview notes.** Make a folder you may not enter (`chmod 000` on a subfolder of a folder you own), select its parent, tick **Apply to everything inside** and tick a change (for example Others **Write**). - [ ] The preview says "1 folder could not be looked into". Mark two files, delete one in a terminal, then open the dialog. - [ ] The dialog says "1 item could not be read; its values count as mixed".
12. **Guest.** Sign in as a guest. - [ ] The right-click menu has no **Permissions…**. - [ ] The inspector's Owner and Read-only rows are plain text, not buttons.
13. **Several items.** Mark three files with different modes and open the dialog. - [ ] A box that differs between them shows as mixed. Tick one box. - [ ] Only that bit changed, on all three.

---

## Part 19 — New in 0.1.9 — Wallpaper layers

Needs rCommander 0.1.9 signed in as the owner, in Chrome or Edge, with two wallpapers to choose between (a picture and a built-in will do). Tried on two machines only, as everywhere. Step 9 needs a guest sign-in.

1. **A picture and Corner Copy.** Open **View ▸ Wallpaper ▸ Wallpaper settings**, pick a picture, and under **Effect on top** pick **Corner Copy**. - [ ] The first line reads "Showing: <picture>, with Corner Copy on top". - [ ] The Wallpaper row and the Effect on top row each box exactly one tile, marked "✓ Showing". - [ ] Each effect has a line saying what it does.
2. **One wallpaper keeps its own.** Under **Effect on top**, beside **Use this effect with**, press **only <name>**, then pick a different effect (or None). - [ ] The line adds "Other wallpapers use: …" naming the effect the others keep. Switch to a second wallpaper and back. - [ ] The second shows **every wallpaper** pressed and the other effect; the first still has its own. - [ ] Pressing **every wallpaper** on the first takes it back to the shared effect.
3. **Corner Copy, watched.** Leave it running for a few minutes; a corner hit can take a while. - [ ] The logo changes colour at every wall. - [ ] When it hits a corner exactly, a copy appears and goes off at another angle. - [ ] After about a minute a copy shrinks and fades over a second.
4. **Edit a built-in.** Open The Long Walk's script (Edit script), change a number, **Save as my version**. - [ ] "The Long Walk (my version)" appears and shows. - [ ] The built-in The Long Walk is still listed, unchanged.
5. **Reduced motion and battery.** Pick The Long Walk (a live wallpaper) and Corner Copy on top. Turn on reduced motion in the system. - [ ] Both layers draw one still frame, and the first line ends "…, still (reduced motion: a new frame every 10 minutes)". Turn it off, then (on a laptop) unplug it. - [ ] The first line ends "…, still (on battery: a new frame every 5 minutes)". With both on, reduced motion wins.
6. **Hidden tab.** Switch to another tab for a while, then come back. - [ ] Both layers stopped while hidden and run again now.
7. **Stop.** (a) Pick The Long Walk, open its script and press **Stop**. - [ ] That layer stops with no warning toast. Reload the page. - [ ] The wallpaper runs again; a Stop on a wallpaper's script lasts only until reload. (b) Pick Corner Copy on top, open its script and press **Stop**. - [ ] Effect on top shows None and the wallpaper underneath keeps going. Reload the page. - [ ] It still shows None: a Stop on the script on top picks None at the level that applies and is remembered.
8. **Deleting.** (a) Choose a script of your own on top, then delete that script. - [ ] Every wallpaper that had chosen it as its effect on top shows None there, not the shared effect. (b) Make an own wallpaper with its own script, then delete the wallpaper. - [ ] The confirm reads "Really delete this wallpaper and its script?" and both are gone afterwards.
9. **A guest.** Open rCommander in a browser as a guest. - [ ] A guest sees the built-ins only, with **Show script** instead of Edit script and no way to save.
10. **A name clash.** Save a script, or rename a wallpaper, to a name another wallpaper or script already has. - [ ] A toast says the name is already taken and what this one is called instead, for example "Holiday 2".
11. **Turn off and on.** Turn the wallpaper off. - [ ] The first line says "Showing: nothing. The wallpaper is off." and "Turn on brings back …" names what comes back. Turn it on. - [ ] Exactly that shows.

&nbsp;

---

## Part 20 — New in 0.1.9 — Volumes

Needs a Linux computer with a desktop session (KDE, GNOME or similar) and either a partition that is not mounted or a USB stick; a computer that dual-boots Windows helps for steps 4 and 5. For Windows (steps 9 and 10) a Windows 11 PC and a USB stick. Sign in as the owner. Mount, Unmount, Eject and the rest are in a drive's right-click menu, in the drive picker or on the pane's drive button. None of this has been tried on real hardware yet, so write down everything odd. Use a stick whose contents you have a copy of, and work in a test folder.

1. **See it listed (Linux).** Open the drive picker. - [ ] A partition that is not mounted shows as a muted row, "Not mounted · <file system> · <size>", under Fixed (a disk inside the computer) or Removable (a stick). - [ ] A Windows partition with no label is called "Windows (no label)". Click it. - [ ] The pane says it is not mounted and offers a Mount button (Mount read-only for a Windows partition); nothing is mounted until you click.
2. **Hidden partitions.** - [ ] At the end of the machine's drives there is a closed row "Hidden partitions (N)". Open it. - [ ] EFI, recovery, reserved and swap partitions are listed there, each with a line saying why, such as "EFI system partition: the boot loader lives here; mounting it is rarely useful." or "Windows recovery partition." - [ ] Close the picker and open it again: the section is closed again. - [ ] Turning on System mounts does not list these partitions a second time.
3. **A USB stick: mount, copy, power off.** Plug in a stick (FAT32, exFAT or ext4). - [ ] It shows as "Not mounted" under Removable. Right-click it ▸ **Mount**. - [ ] Usually no password is asked; the pane opens the stick under `/run/media/<you>/…` with the badge "Temporary mount". Copy a file onto it and back again. - [ ] Both copies arrive intact. Right-click the stick ▸ **Eject / Power off** (or **Power off**). - [ ] It leaves the drive picker, a pane that showed it moves to another drive and says why, and your system's file manager no longer shows it.
4. **The Windows partition, read-only.** On a dual-boot computer, right-click your Windows partition ▸ **Mount read-only** (or click it and use the button). - [ ] Before mounting, "Mount read-write" is shown greyed with the reason. - [ ] Your desktop's own password window appears, outside the browser; rCommander has no password box anywhere. - [ ] After the password the pane opens the partition with the badge "read-only". Try to make a new folder there. - [ ] It is refused with "This drive is mounted read-only." Unmount it, mount it again and this time cancel the password window. - [ ] rCommander says the password dialog was dismissed, and nothing is mounted.
5. **"Windows did not shut down fully".** In Windows, leave Fast Startup on (the default), choose Shut down (not Restart), then boot Linux and mount the Windows partition read-only. - [ ] The drive shows the badge "Windows not shut down" and its menu has no **Remount read-write**. To clear it: in Windows, Control Panel ▸ Power Options ▸ Choose what the power buttons do, turn off Fast Startup, shut down, boot Linux and mount it read-only again. - [ ] The badge is gone and the menu offers **Remount read-write**. Remount it, make a test file and delete it again. - [ ] Both work. If Remount read-write never appears even after a full shutdown, report that: it is a known open question.
6. **Unmount while it is in use.** With the stick mounted, start a large copy onto it, then right-click it ▸ **Unmount**. - [ ] It is refused and names the copy ("In use by: copy job …"), with Try again. - [ ] The copy carries on and finishes. Then open a terminal and `cd` into the stick, and unmount again. - [ ] It is refused and names the shell running in the terminal (such as `bash`). Leave the folder in the terminal and press Try again. - [ ] The stick unmounts, and a pane that showed it now says it is not mounted.
7. **Pull the stick during a copy.** Copy a folder with many files onto the mounted stick and pull the stick out halfway. - [ ] The items still to go fail with "The volume holding … is gone (unmounted or unplugged)."; items going to other drives in the same task finish. - [ ] Nothing of the copy lands anywhere else: in a terminal, `ls /run/media/<you>/` shows no leftover folder of the copy.
8. **From another computer.** On another of your computers, open this Linux computer's drives and right-click the Windows partition ▸ **Mount read-only**. - [ ] No password window appears on either computer; rCommander says an administrator password is needed and shows a command (`udisksctl mount -b /dev/… -t ntfs3 -o ro`) with Copy. Run that command in a terminal on the Linux computer and click **Check again**. - [ ] The other computer's picker shows the partition mounted.
9. **Windows: a volume without a letter.** On the Windows PC, open the drive picker and the Hidden partitions section. - [ ] A volume without a drive letter (the recovery partition is a common one) is listed with "No drive letter." and "Give it a drive letter in Disk Management." - [ ] Nothing offers to mount it.
10. **Windows: Eject a USB stick.** Plug a USB stick into the Windows PC.
    (a) Right-click it ▸ **Eject** while nothing uses it. - [ ] No administrator prompt appears. - [ ] The stick leaves the drive picker, and a pane that showed it moves to another drive and says the stick was ejected.
    (b) Plug it back in, start a large copy onto it, then **Eject**. - [ ] It is refused and names the copy. - [ ] The copy carries on and finishes.
    (c) Open a file from the stick in Explorer's preview pane or another program, then **Eject**. - [ ] It is refused with "Windows won't let go: …" and the name Windows gives (write that name down); when Windows names only a device, it says "Windows won't let go: another program is using it." That is expected, not a bug. - [ ] The stick stays usable in rCommander afterwards: a new file on it shows up in the pane.
    (d) Right-click a partition of the PC's own disk (a second partition such as `D:`) and `C:`. - [ ] Neither has **Eject** in its menu.
    (e) Optional, with two computers: from the other computer's rCommander, eject the stick in the Windows PC. - [ ] It works as in (a), and nothing but Windows' own notice (if any) appears on the Windows PC's screen.

&nbsp;

---

## Part 21 — Search inside files, Advanced search, pausing a sync

Needs two computers with the tray agent and their indexes built. Only ever tested in unit and integration tests so far.

1. **Search inside files.** Put a text file with a made-up word in it (for example "zebracorn") on each computer. Open fleet search and type `ext:txt content:zebracorn`. - [ ] While you type, the box lists text files and says these are the files that would be read; nothing is read yet. Press **Enter**. - [ ] The pane fills with the two files as each computer finds them, with a Match column showing "line: text". - [ ] Hover the match: every matching line is listed. - [ ] A file over 8 MB or a binary file with the word is not listed, and the computer's line above the results says how many files were not read.
2. **Never a whole disk.** Type `content:zebracorn` alone. - [ ] It is refused under the box ("needs a name, kind, extension, size, date or in: filter as well") and nothing is searched.
3. **Advanced form.** Click **Advanced**. - [ ] The fields show what the box says. Fill in Extensions `txt`, Size from `1kb`, untick one computer, and click **Apply**. - [ ] The box now reads `ext:txt size:>=1kb -machine:<name>` and searches only the other computer. Put `content:x` alone in **Text inside** after **Clear**. - [ ] The form says it would read a whole disk and Search is greyed out.
4. **Back and Forward.** Run a fleet search into a pane, put the cursor on a result, open its folder (**Show in its folder**), then press **Back**. - [ ] The results come back with the cursor on the same row. Press **Forward**. - [ ] You are in that folder again. In the results, press **Esc**, then **Back**. - [ ] The results come back.
5. **Confirm by hash.** Copy one photo to both computers so they have the same size and time, then change one byte in one copy and set its time back (or use two different files with the same size and time). Mark both in fleet search results and Copy them into a folder. - [ ] The dialog lists the pair as identical. Click **Confirm by hash**. - [ ] A progress line counts the files and **Stop checking** stops it. - [ ] When done, the pair says "different: the hashes differ" and asks Skip / Replace / Keep both.
6. **Pause a sync.** Start a sync (Tools ▸ Synchronize directories) that copies a big file to the other computer, and pause the sync job in the task panel. - [ ] Its copy job (also on the other computer) shows Paused within a second and its speed drops to 0. Resume the sync. - [ ] The copy resumes too. Cancel the sync. - [ ] The copy is cancelled as well.

&nbsp;

---

## Part 22 — New in 0.1.9

Needs rCommander 0.1.9 signed in as the owner, in Chrome or Edge, and the .NET 11 runtime (Step 4.1d checks the
update without it). Steps marked (two machines) need two computers in LAN mode with the same shared key; steps
marked Linux or Windows need that system. Most of 0.1.9 was built and tried on Linux: every Windows step here is a
first run on a real Windows machine, so write down everything odd. The fleet has only ever been tested on two
machines. Covered elsewhere: permissions (Part 18), wallpaper layers (Part 19), volumes (Part 20), search inside
files, Advanced search, Back/Forward in results, Confirm by hash and pausing a sync (Part 21), the Linux install with
its key prompt, firewall, tray and app launcher (Step 6.1), the restart catch-up (Step 6.2), a video in mpv or VLC
and Install mpv (Part 9 step 12), Music Assistant groups (Part 13 step 37).

**Viewer and media**

1. **Music visualizer.** Open an audio file (an `.mp3` or `.flac`) in the viewer (F3) and play it. - [ ] A visual moves with the sound above the player. In **Visualizer** under the player, pick each style in turn (Receiver, Chunky hold, Glow wall, Halo, Sunburst, Glow wave, Fine bars, Spiky disc, LCD screen blue, amber and green). - [ ] Each one moves with the music, and each opens from flat. Set **Place** to **Behind everything**. - [ ] The visual fills the whole audio view behind the player, and **X**, **Y**, **Angle** and **Zoom** appear, each with its value beside it. Move all four. - [ ] X and Y move the visual across the player (0 % is the middle), it turns (up to 45° either way) and grows or shrinks as you drag. Make the window smaller and larger. - [ ] The visual keeps its spot relative to the player. Set **Place** back to **Above the player**. - [ ] Angle and Zoom go away and the visual sits above the player again. Pick **Off**. - [ ] No visual, the music plays on. Pick a style in **Settings ▸ Viewer ▸ Music visualizer**. - [ ] The viewer uses it the next time. Reload the page. - [ ] Style, place, angle and zoom are kept.
2. **Visualizer with reduced motion.** Set **Settings ▸ Appearance ▸ Motion** to **Always reduce motion** and play the file again, with **Behind everything** on. - [ ] The visual holds still: one frame on play, pause and seek, no movement in between. - [ ] The music plays normally. Set Motion back to **Follow the system**. Play the file to a speaker instead (if you have one). - [ ] No visual, and nothing breaks.
3. **Away at the movies.** Open a video that the browser cannot play and send it to mpv or VLC (Part 9 step 12). - [ ] While it plays there, the viewer shows the video's poster dimmed behind a softly breathing glow, the file name, the player and a short line. - [ ] **Play again** (or Enter) starts it again, **Open with** offers the other installed player, **Close viewer** closes the viewer. - [ ] With reduced motion the glow is still.
4. **Subtitles.** Open a video with text subtitles inside it, and put `<same name>.en.srt` next to another video. - [ ] The picker at the top right lists the subtitles with their language (and "forced" for a `.forced.` file). - [ ] Picking one shows it, Off hides it. Open a video with picture subtitles (a Blu-ray or DVD rip). - [ ] They are offered as "burnt in", and nothing is burnt in unless you pick it.
5. **Audio tracks.** Open a video with two audio tracks (for example two languages). - [ ] Every track is listed with language, format and channels. Pick the second. - [ ] It plays that track.
6. **HDR, GPU and quality.** Open an HDR video that needs converting. - [ ] With an ffmpeg that has zscale and tonemap, the colours look normal, not washed out; without them the badge says so. - [ ] The badge tooltip says the GPU was asked, then "decoded on the GPU" once it is (or that it fell back to the processor). Set the quality picker to 480p. - [ ] The picture gets softer and the badge says 480p. Also check **Settings ▸ Viewer ▸ Video quality**.
7. **Office files through LibreOffice.** With LibreOffice installed, open a `.docx` with headers, footnotes and tracked changes, an `.xlsx` and a `.pptx`. - [ ] Each shows as real pages, as LibreOffice lays them out. - [ ] **l** switches to the quick view and back. Open the `.docx` again. - [ ] It opens faster (the converted copy is kept). On a computer without LibreOffice: - [ ] the viewer says so, shows the quick view and offers the install.
8. **Comics and DjVu.** Open a `.cbz`, a `.cbr` and a `.djvu`. - [ ] Pages come in the right order (2 before 10). - [ ] Arrows, PgUp/PgDn, Space, Home and End turn pages; **f** switches fit to width or height, **d** one or two pages. Without DjVuLibre: - [ ] the viewer says what to install, and **Tools** lists DjVuLibre with install hints.

**Music Assistant (needs Music Assistant)**

9. **Find the server.** **Settings ▸ Connections ▸ Music Assistant** ▸ **Search the network**. - [ ] Your Music Assistant server is offered and checked before you use it.
10. **Music started in Music Assistant's own app.** Start music on one speaker in the Music Assistant app. - [ ] rCommander's **Playback** panel shows it, with its queue (tracks you added in the MA app too). - [ ] Play/pause, next, previous, seek and volume in rCommander act on Music Assistant. Press **Next** a few times. - [ ] The panel follows each new song and never says "Nothing is playing" between tracks. Click a queued track. - [ ] It plays. Remove a track still to come, then clear the queue. - [ ] Both happen in the MA app too.
11. **Relayed when the speaker can't reach the file.** Play a folder from a computer Music Assistant cannot reach directly (for example one in loopback-only mode, played through a computer in LAN mode). - [ ] The music plays, and the Playback panel says the file was relayed.

**Files, panes and sizes**

12. **Folder sizes from what you opened.** Turn **Settings ▸ Index ▸ Use index** off (or use a drive the index does not cover). Open a folder, then open each of its subfolders, and go back. - [ ] The folder shows a size; with every folder below opened it is plain, with some not opened it shows "≥ …". - [ ] The tooltip says how old the oldest look is. - [ ] The status line reads like "3 folders, 12 files (340 MB)". Turn Use index back on.
13. **Allocated column.** Right-click the column header and show **Allocated**. - [ ] Files show what they take on disk; the tooltip has the exact bytes. - [ ] Folders say "not counted". - [ ] The column sorts.
14. **Space by owner.** Open disk usage on a folder with files of two users, open the Owners panel (or right-click ▸ **Space by owner**) and press **Scan with owners**. - [ ] Bytes per user, largest first. - [ ] Files whose owner can't be read count under "Owner not readable". Export as CSV. - [ ] It has an owner column. Linux owners have not been tried on a real Linux machine before: write down what you see.
15. **Index popover and honest sizes.** Click the index badge beside the machine button. - [ ] It opens as a short summary per drive; long lists hide behind a "Show N …" button and open in place. On a drive without live updates (Part 10 step 6): - [ ] the pane's chip reads "live · sizes … old" and size cells are italic, with a tooltip saying why. Delete a big file in a subfolder and press Refresh. - [ ] That folder and every folder above it show the new size.
16. **btrfs (Linux).** On a btrfs system, open a pane in `/home` (or another subvolume) and wait two minutes. - [ ] The pane stays there, with no note that the drive "is now at /".
17. **A FAT top folder.** Open `/boot` or an EFI partition (Linux), or a FAT stick's root. - [ ] Its date shows "—", never 1 January 1970. In disk usage: - [ ] "Folder 2" sorts before "Folder 10", folders first.
18. **Copy and paste with other apps.** Copy two files in rCommander and paste them in your desktop's file manager (Dolphin, Nautilus or Explorer). - [ ] They arrive; the toast had said "also for other apps". Copy a file in that file manager and press Paste in rCommander. - [ ] It arrives here. Cut in rCommander and paste in rCommander. - [ ] The desktop clipboard is empty afterwards. Turn it off in **Settings ▸ Files and lists ▸ Share Copy/Cut/Paste with other apps**. - [ ] Copy no longer reaches other apps. Windows: this has never run on Windows; write down what happens.
19. **Open with… (Linux).** On a Linux desktop, right-click a `.txt` ▸ **Open with…**. - [ ] The apps for that type are listed, the default marked, the rest under "Other apps". Pick one. - [ ] It opens. Restart the tray agent. - [ ] The app keeps running.
20. **Copy back.** Open a file from inside a zip (or from another machine) in its app, change it and save. Choose **Copy back** (Tools ▸ Opened copies). - [ ] A task writes it back, and the zip holds the new version. Turn on automatic copy back in **Settings ▸ Files and lists**, save again. - [ ] A task copies it back on its own. Change the original by another way first, then save. - [ ] The task stops and asks; No keeps the other version.
21. **Phone or tablet (needs a device).** Drop a file and a small folder from the desktop onto a test folder on the device. - [ ] Both arrive whole and the task says "sending to <device>" at the end. Copy a file from the device to the other computer (two machines). - [ ] It arrives in one go. Overwrite a file on the device. - [ ] It works, or the task says plainly the device can't rename files.

**Keys, menus and layout**

22. **rCommander's own keymap.** On a fresh profile (a guest, or a new browser profile) check **Settings ▸ Keyboard ▸ Keymap preset**. - [ ] It is rCommander. - [ ] F5 copies, F6 moves, F7 makes a folder, Ctrl+R refreshes, Ctrl+Alt+N opens a tab, Ctrl+Alt+W closes it, Shift+Del asks before it deletes for good.
23. **Shift selects a range.** In the rCommander or Explorer keymap, press Shift+Down three times, then Shift+Up once. - [ ] Three files are selected, then two. - [ ] Shift+End selects to the bottom. In the Total Commander keymap, Shift+Down marks file by file instead.
24. **Total Commander keys.** Pick the Total Commander keymap. - [ ] Space on a folder marks it and shows its exact size. - [ ] Ctrl+U swaps the panes. - [ ] Ctrl+B lists every file below the folder. - [ ] Ctrl+Alt+a letter opens quick search at the foot of the pane and jumps to the first match. Switch **Settings ▸ Files and lists ▸ Quick search (Total Commander keymap)** to letters alone. - [ ] A plain letter now starts quick search.
25. **Sort everywhere.** Sort a pane by size, then switch to the tree view and the Miller view. - [ ] Both follow that order, folders first. - [ ] The tree's status bar has the Sort button.
26. **Personalities.** **View ▸ Personality ▸ Choose a personality…** - [ ] All four arrow keys move through the cards. Pick Far. - [ ] Blue panels and the black-on-cyan cursor bar. Pick Total Commander. - [ ] A white window with red marks.
27. **Personality designer.** **View ▸ Personality ▸ Design a personality…** - [ ] It opens in a workspace tab marked **Design**; every change (keys, bars, theme, density, wallpaper) shows live in the app around it. Draw a pane layout and press **Try layout**. - [ ] It opens in a new workspace. Discard. - [ ] The app is exactly as before, dock included. Design one with other keys than yours, save it and apply it. - [ ] rCommander asks which keys to keep; **Settings ▸ Keyboard ▸ When a personality brings other keys** sets the answer.
28. **Activity bar.** Click Explorer, then Search, in the activity bar. - [ ] The side bar swaps between them instead of gaining tabs. Click the one showing. - [ ] The side bar closes. Pin a panel with the pin on its tab. - [ ] It stays as a tab, with a solid pin; click again to unpin (hollow).
29. **Floating windows.** Float a panel, then drag it by its title. - [ ] It moves from the first pixel, from the title or the empty space beside the tabs. Drop it onto a window edge. - [ ] It docks, all its tabs. Drag one toward the left edge. - [ ] It stops at the left edge and never jumps to the right side.
30. **Your own menus.** **View ▸ Customize menus…** Make a menu with Rename and a saved script, then add one entry at the end of **Tools**. - [ ] Both show in the menu bar and run. Delete the script. - [ ] Its entry drops out, and the dialog names it as missing.
31. **Wallpaper through everything.** Pick a picture wallpaper. - [ ] It shows through the panes, Inspector, Tasks, the tree, headers and tab rows. Open a floating window, a dialog and a menu. - [ ] Each is frosted glass, more so the higher it floats, with readable text. In the wallpaper settings ▸ **More** ▸ see-through panes, pick Flat, Glass and Focus in turn. - [ ] The three look clearly different: Glass clear, Focus clear on the pane you work in and dimmer elsewhere, Flat calm and mostly solid. - [ ] Sticky headers are never a dark bar.
32. **Your own wallpapers.** Click a wallpaper of your own. - [ ] Below it you can rename it, change what it shows, **Duplicate** and **Delete…** (which says what shows instead). Change a built-in twice. - [ ] One "<Name> (my version)" holds both changes, never "(my version) 2". Name two wallpapers the same. - [ ] The second becomes "<name> 2" with a note.
33. **Motion.** Turn on reduced motion (or set animations to instant) in your desktop. - [ ] Live wallpapers stand still and the wallpaper dialog says why, with **Allow motion**. Set **Settings ▸ Appearance ▸ Motion** to **Always allow motion**. - [ ] They move again.

**Machines and updates (two machines)**

34. **A key that differs.** Change the shared key on one computer. - [ ] On the other, **Settings ▸ Connections ▸ Other machines** says "<name> rejected this machine's key: the keys differ" and says to change it on one of the two machines only, and offers **Use the key from <name>**. Press it on one of them. - [ ] Both are online again. With three computers, change the key on one: - [ ] the two that still agree say to change it on the third, and offer no button to paste its key.
35. **Fleet update map.** **Help ▸ Fleet update map…** - [ ] One square per machine, coloured by update state, with a legend that counts each colour and a sortable list beside it. Hover and click a square. - [ ] It names the machine and its update's messages. Run **Update all** with an update available (or on the next release). - [ ] The map fills in live; afterwards the run is listed next to Update all, also after a reload.
36. **Update all on a slow machine.** During Update all, watch the task panel. - [ ] Each machine's update is a task from its start, and the wait says how long it has been waiting (up to six minutes).
37. **A machine that stops answering.** Start a copy from the other computer, then cut that computer's network for a minute and bring it back. - [ ] The task says Stalled, then carries on from where it stopped within about 30 seconds of the network returning. - [ ] A folder you had open from it says it stopped answering and reconnects on its own.
38. **Many live things in one window.** Start ten copies at once and keep two panes open on busy folders with thumbnails. - [ ] Folders and thumbnails still load; nothing stays on "Loading…".
39. **Windows: the tray agent comes back.** End the rCommander agent in Task Manager (End task). - [ ] It runs again after about 5 seconds. Choose **Stop agent** in the tray menu. - [ ] It stays stopped.
40. **Windows setup: joining turns LAN mode on.** On a second Windows computer, install with LAN mode off and choose **I already use rCommander on another computer**. - [ ] LAN mode is on afterwards and the computers find each other.
41. **Every start names the address.** Start rCommander (Windows setup, Linux setup, or the agent's log). - [ ] It names `http://localhost:<port>/`, and in LAN mode the computer's name and its LAN addresses.
42. **Logs in local time.** Open **Help ▸ Report a problem…** or a task's log. - [ ] Times show your own local time with its offset, for example 09:18 +01:00.

**App window and layout**

43. **Drop-down lists in the app window.** In the rCommander app window (not a browser), open any drop-down list, for example **Visualizer** under the audio player or the quality picker of a video. - [ ] The list opens right under the control. Pick an entry with the mouse. - [ ] It is chosen. Open it with the keyboard (Space, Alt+↓ or F4), move with the arrows and press Enter. - [ ] That works too, and Esc closes the list without a change.
44. **Loading screen.** Close the app window and start rCommander again. - [ ] The window shows the rCommander loading screen (icon, name, a moving bar) at once, never a blank white window, and the file panes replace it when they are ready. Start it with the internet unplugged. - [ ] It starts just as fast, and the text uses the fallback font.
45. **The bar above each file list.** With one wide pane, open a deep folder. - [ ] Machine, drive, star, the whole path, the status words, git and the filter sit on one line. Split the window into two panes (or make the window narrow). - [ ] The path keeps its line and shows more of itself, and the status words, git, folder look and filter move to a second line. Nothing is gone: the drive button and badges (for example "inside archive.zip" or "read-only") still show.
46. **Visuals on a light theme.** Play an audio file with a visual, then switch to a light theme (**View ▸ Theme**). - [ ] The visual has no dark box behind it; its edges fade into the background. - [ ] Every style stays easy to see on the light background (pale colours turn darker). Switch back to a dark theme. - [ ] The visuals glow again.
47. **Crisp visuals, stereo halves.** Pick **Fine bars**, then **Halo**, and look closely at the middle. - [ ] Every bar and LED segment is sharp, with even gaps; no bar looks doubled or smeared, also in the middle. Square styles fade out as a rectangle, round ones (Halo, Sunburst, Spiky disc) as a circle. Play a song with an instrument panned hard to one side (or a test tone on one channel). - [ ] Fine bars, Sunburst and Spiky disc light that side more; Halo shows the left channel on its top half and the right on its bottom half.

&nbsp;

**Linux updates with a version manager's .NET**

48. **.NET from a version manager (Linux, user install).** On a computer where `readlink -f "$(command -v dotnet)"` ends in something other than `dotnet` (with mise it ends in `mise`), update to 0.1.9, from inside rCommander (Step 4.1b) or by hand (Step 4.1). - [ ] The update finishes and rCommander answers. Run `grep ExecStart ~/.config/systemd/user/rcommander-agent.service`. - [ ] The first path ends in `/dotnet`, not in the version manager's name. Run `bash ~/.local/opt/rCommander/current/setup.sh status`. - [ ] The `dotnet` line shows the same path.
49. **A .NET of its own goes first.** On the same computer, install the runtime with the "Anywhere" line of `README-INSTALL.md` section 1 (into `~/.dotnet`), unless the system already has .NET 11, and run the update by hand again. - [ ] The `ExecStart` line now starts `~/.dotnet/dotnet` (or the system's `dotnet`).
50. **Force update.** On the newest version, open **Help ▸ Check for updates…** - [ ] It says you are up to date and shows **Force update**. Press it. - [ ] The task downloads, checks and restarts, the page reloads, and the task ends as done with "Updated to <version>". - [ ] Your settings, favourites and panes are as before. With a newer version available: - [ ] **Update to <version>** shows instead.
51. **A server without a screen (Linux).** In LAN mode without a password, open `http://<server>:8223` from another computer. - [ ] It says no password is set and shows the command. Run it in a terminal on the server. - [ ] It asks twice, shows nothing as you type, and lists the addresses to open, none of them Docker's. Press **Check again**. - [ ] You can sign in as the owner. Run `setup.sh key` there. - [ ] It shows the shared key.
52. **Big drive, first start (Linux).** Right after a start with a drive of many folders, open the index badge. - [ ] It says **Setting up live updates** with a growing folder count. Restart rCommander meanwhile. - [ ] It is back within a few seconds.
53. **Firewall row (Linux).** With another machine online, open **Settings ▸ Connections**. - [ ] The firewall row says the port is open and which machine reached it, also when the rules can't be read.

---

## Reporting

For every ❌, write down:

- the step number,
- what you did,
- what you expected,
- what happened (a screenshot helps).

Use **Help ▸ Report a problem...** to build a diagnostics bundle: read every file in it first, save the zip, and drag it into the GitHub issue yourself. It masks paths, names and addresses, but check the files anyway.

Still never send the file `settings.json`: it contains passwords and keys.

&nbsp;

---

## Good to know

**Installing somewhere else.** To put the program in another folder, add `-InstallDir <folder>` to the install.
Later `update`, `status` and `uninstall` find that install by themselves and reuse its data folder and port; the
first lines they print say where each value came from. Check them before you go on.

**Keeping the data on another disk.** Before installing, run this once, close PowerShell and open it again:

```powershell
[Environment]::SetEnvironmentVariable('RC_DATA_ROOT', 'D:\Data', 'User')
```

**Faster start after a restart (Windows).** Add `-Elevated` to the install command. rCommander then starts
with administrator rights and does not need to re-read your disks after every restart.
