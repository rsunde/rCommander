# What's new in rCommander

Newest first. Each release on the [Releases page](https://github.com/rsunde/rCommander/releases) shows its own part.

<!-- For maintainers: add a line under "Unreleased" with every user-visible fix or feature, in plain words, written
     for someone who uses rCommander, not for a developer. At release time rename "Unreleased" to the version.
     The release workflow publishes the "## <version>" section as the release notes; a release without one fails.
     Credit testers who asked for it: "(thanks @name, #12)" at the end of the line their report led to. -->

## Unreleased

## 0.1.9

*Nineteen.*

It was a quiet November night. Two machines. One button. **Update all.**

The plan lit up in order. The first machine went dark. The button counted. Ten. Thirty. Sixty. Ninety. One hundred
and twenty.

The button gave up.

*Nineteen.*

Nobody heard it fall. The task panel was empty. The second machine stood in line, waiting for an order that would
never come. Somewhere on the network, the home server was already climbing back up, alone, with nobody watching.

*Nineteen.*

Not any more. Update all now waits up to six minutes and counts out loud while it does. Every update is a task from
its very first second. A machine it never reached is named, on screen, where you are looking. Nobody gets left in
the dark again.

And the same night, two more things came in from the cold: who may read and write your files, and the disks that
sat unmounted in the drawer, waiting for someone to ask.

*Nineteen.*

The home server made it back. It always does. It came home purple, the colour of a machine on its way back, and it keeps
that colour now. It earned it.

Here is what we learnt. An update is not a download and a restart. It is a long wait in the dark, for a slow disk,
a busy network, a machine taking all the time it needs. Software that waits well is software you trust. Software
that gives up in silence is software you stop using.

So nineteen is about patience. And about saying so out loud.

The fleet has still only been tested on two machines. It is allowed to dream bigger now.

*Nineteen.*

### In which the tray agent confesses

For a few weeks, on Linux, rCommander was a liar. A polite one, with a nice green LIVE badge, but a liar.

Here's what happened. The Linux tray agent watched your disks for changes. Then it bumped into a single folder it wasn't allowed to read (every Linux box has a few, owned by root and minding their own business). It didn't shrug and carry on. It quietly resigned from watching the entire disk and went back to re-reading everything every few hours, like a librarian who lost the returns slip and decided to recount the whole library after lunch.

Meanwhile it kept showing you folder sizes from its notes, smiled, and said LIVE. Refresh re-read the folder but never corrected the notes. You deleted files; the parent folder kept their weight like a grudge.

That's fixed:

- The watcher skips folders it can't read, lists them for you, and keeps watching everything else. Nobody re-reads a whole disk to make up for one locked folder any more.
- Refresh corrects what rCommander knows, and the folder sizes above it follow.
- Anything shown from notes that might be out of date says so and how old it is. LIVE means live.

We're sorry. A file manager has exactly one job, which is to show you what's on the disk, and we got clever around it instead of doing it. We have written "the files are there or they are not" on the whiteboard 500 times.

### Everything else

- The bar above each file list no longer hides things when the pane is narrow. The path keeps its line and gets the room, and the drive, status, git, folder look and filter move to a second line when they do not fit.
- rCommander shows a loading screen the moment its window opens, instead of a blank window for a few seconds. The fonts no longer hold up the first picture.
- In the app window, drop-down lists open where you clicked again. Before, the list could open somewhere else on the screen, or off it, so nothing could be picked from it.
- Most of this release was built and tried on Linux. Where a line below is about Windows and does not say it was tried there, treat it as UNVERIFIED on a real Windows machine.
- Folders now get a size even where the index has none (index off, a drive it does not cover): once you have opened a folder, rCommander adds up what it saw. The size is exact when every folder below it was opened too, else it shows as "≥ 1.2 GB", and the tooltip says how old the oldest look was. The status line also adds the files' total size to its counts: "3 folders, 12 files (340 MB)".
- On Linux with btrfs, a pane in a folder on another subvolume (/home, /srv and so on) no longer jumps to / every half minute with a note that the drive "is now at /".
- The three See-through panes choices in the wallpaper settings now look clearly different: Glass is clear, Focus keeps the pane you work in clear and dims and frosts the others, Flat stays calm and mostly solid. Flat now lets the wallpaper through bars, panels, floating windows, dialogs and menus too, and the sticky headers inside a see-through pane are no longer a dark bar.
- With Christmas on, the festive focus ring sits only on small controls: it no longer draws a dashed line round a whole file list.
- New **music visualizer** in the viewer: an audio file plays with a visual drawn live from its sound. There are eleven styles: Receiver, Chunky hold, Glow wall, Halo, Sunburst, Glow wave, Fine bars, Spiky disc, and LCD screen in blue, amber and green. Each sits **above the player** or **behind everything** in the viewer, turned, zoomed and moved to taste (X and Y count from the middle of the player, so a spot stays put at any window size). You pick under the player or in **Settings ▸ Viewer ▸ Music visualizer**. It fades into the player's background on any theme, dark, light or anything in between: square visuals fade out as a rectangle, round ones as a circle. Thin bars and LED segments stay crisp at any zoom, without doubled or smeared lines. The round visuals and the fine bars show the left and right channels on their own halves, so a sound panned to one side shows on that side. It holds still when motion is reduced. Only sound played by rCommander's own window has a visual; playing to speakers gets none yet.
- Skipping to the next song in Music Assistant no longer leaves rCommander saying "Nothing is playing": the short stop between tracks used to close rCommander's live updates for good when the music was started in Music Assistant's own app. Checked by ear on one Music Assistant setup; otherwise UNVERIFIED.
- A video you send to mpv or VLC no longer leaves an empty viewer behind: while it plays there, the viewer shows its poster dimmed behind a softly breathing glow (still when motion is reduced), the file name, the player and a line from a small rotating set ("Popcorn not included."), with **Play again** (Enter), **Open with** the other installed player and **Close viewer**.
- New **personality designer** (**View ▸ Personality ▸ Design a personality…**, the picker's **Design…** and a card's **Customize**): build a personality in a workspace tab while the app around it shows every change live (keys, bars, toolbars, dock, theme, density, wallpaper), draw its pane layout and **Try layout** in a new workspace; the tab and its workspace show a **Design** mark until you save or discard. You can also save your own key layouts and pick them wherever a keymap preset is chosen, and when a personality brings other keys than yours rCommander asks which to keep (or remembers it: **Settings ▸ Keyboard ▸ When a personality brings other keys**).
- The personality picker is now in the menu bar too (**View ▸ Personality ▸ Choose a personality…**), and all four arrow keys move through its cards: Left and Right one card, Up and Down a row.
- The activity bar now works like VS Code's: clicking a view swaps it into the side bar in place of the one showing instead of adding another tab, and clicking the view that is showing closes the side bar. Pin a panel (the pin on its tab, or Pin in the tab's right-click menu) to keep it as a tab; dragging a panel anywhere pins it there, and a click on its icon shows it where it is. Panels you had stacked together elsewhere stay pinned; the side bar's old automatic tabs do not, and the VS Code personality now opens with Explorer alone.
- Every start now says where the web UI answers: the agent's log, `just run`, the Linux setup and the Windows setup name http://localhost:<port>/, and in LAN mode the machine's name and LAN addresses too. The Windows setup's line is UNVERIFIED on a real Windows machine.
- Linux: the tray now shows on desktops whose panel hosts tray icons (KDE, Xfce, Cinnamon, Hyprland/Waybar, GNOME with the AppIndicator extension). `setup.sh install` starts it and adds it to the autostart (`--no-tray` skips it); on GNOME without the extension it says how to turn it on, and on a desktop with no tray it leaves the tray off. A tray that finds no place to show its icon within a minute now says so and exits. Tried only through setup's own checks, not on a real KDE or GNOME desktop yet.
- The tray's Open rCommander opens the rCommander window (the Tauri shell) when one is there, else the browser as before. An installed tray uses it only when `RC_SHELL_BIN` points at one (none ships with the install yet), so it never picks up a developer's build; the installed and the development window keep separate profiles, so both can be open at once. `just run` starts that window instead of a browser tab (`just run --browser` for the old way) and starts the tray on Linux too. Known problem: the window's engine (an early Chromium-based alpha) keeps one processor core busy even while nothing happens; the bug is upstream and not fixed yet.
- Music started in Music Assistant's own app now shows in rCommander's Playback panel and answers its buttons: play/pause, next, previous, seek and volume go to Music Assistant. A speaker group shows once, as "on Kitchen with Living Room, Bathroom, …", with the group's track, time and volume; the speakers in it no longer show sessions of their own, and the speaker picker says which group a speaker is in. The time no longer sticks at the end of the track while a group plays. Tested against Music Assistant 2.11.1 with one group.
- When another machine refuses this one's shared key, **Settings ▸ Connections ▸ Other machines** now says it plainly ("server rejected this machine's key: the keys differ") and offers **Use the key from server** right there, instead of a general "offline" hint.
- Windows setup program: joining a computer to your others (**I already use rCommander on another computer**) now also turns LAN mode on, as the first computer's choice always did. Before, a computer with LAN mode off took the key but stayed unreachable. UNVERIFIED on a real Windows machine.
- Linux setup with `--lan` no longer starts a separate group of machines when you just press Enter at the key prompt. It asks whether this is your first rCommander machine or one joining machines that already run it, and for a joining machine it asks for their key again until it is complete. Scripts use `--new-fleet` or `--key-file <file>` (`-` reads stdin); without a terminal and without either, setup stops and says so. A rerun keeps the key the machine has and says how to replace it.
- Linux: LAN mode and the shared key now live in rCommander's own settings (`settings.json` in the data folder, readable only by you), as on Windows, so **Settings ▸ Connections** can change them, including **Use the key from another machine**. Before, the Linux setup put them where they won over everything and Settings showed them locked. The next install or update moves them over by itself; the key is never shown.
- A video your browser can't play (say HEVC 10-bit in Firefox) no longer just fails in the viewer: it says which format it is and offers to play it in mpv or VLC, whichever is installed on this computer, with an "always" switch. With neither installed it says so and how to get one. Only in a browser on the computer itself; rCommander now also lists VLC under Tools.
- rCommander can now install mpv itself on Linux too (x64; an AppImage, used only when the system has no mpv of its own), and on Windows it now takes mpv from the mpv project's own releases. When a video can't play in the browser and no player is installed, the viewer offers "Install mpv" right there, shows the download's progress and then plays the video in it. Where rCommander has no mpv to install, the install instructions get a Copy button. The Windows download is UNVERIFIED on a real Windows machine.
- The wallpaper now shows through everything, not just the panes and bars. The Inspector, the Tasks and Undo panels, the folder tree, panel headers, tab rows and pane headers used to paint a solid block over it; now they let it through. Dialogs, menus, popups, notifications and floating windows are glass too, and the higher something floats, the frostier it gets: floating windows over the panes, dialogs over those, menus on top. Put one floating window over another and the upper one frosts a little more. Each layer has its own row in View ▸ Wallpaper ▸ Wallpaper settings (Floating windows; Dialogs; Menus, popups and notices) if you want it clearer, darker or solid, and text stays readable on all of them. Blur is what slows a laptop's graphics down (on an Intel laptop chip at full screen, one blurred layer over a moving wallpaper took the frame rate from 30 to 22), so the panes, bars and docked panels are now tinted glass without blur by default, and only the floating layers are frosted; give a pane blur in the settings if you want it. "Reduced" quality is now tinted glass with no blur at all.
- Floating windows are easy to move again. Press anywhere on a floating window's title bar that isn't a button, the title and the empty space beside the tabs included, and the window follows the mouse from the first pixel. Before, the title and the tabs picked the panel up to dock it instead, so the only spot that moved the window was a thin sliver, and a short drag dropped the window onto itself and did nothing. To dock one, move it onto a window edge, a docked panel or a pane's tab bar: the drop preview shows, and letting go docks the whole window, all its tabs. Anywhere else it just moves; hold Ctrl to move it without docking, Esc puts it back. Dragging one tab of a floating window still pulls just that panel out. And moving a window toward the left edge no longer throws it over to the right side of the screen: it stops at the left edge, where it can dock.
- Christmas snow stays behind what is in front of it: settled snow no longer shows through a floating window (the tree included), a dialog or the dimmed backdrop of a window like Permissions, and none lands where it can't be seen. Drag a floating window and the snow on it rides along, instead of hanging in mid-air until you let go and then blowing away.
- rCommander now needs the .NET 11 runtime (Microsoft.AspNetCore.App 11 or later); 0.1.8 and older ran on .NET 10. Install it before you update. Later .NET versions work too, so the next big .NET upgrade on your machine won't stop the agent.
- Setup checks for the runtime this release needs, accepts any newer one, and offers the right package by version: `aspnet-runtime-11.0` or a new enough `aspnet-runtime` on Arch, `aspnetcore-runtime-11.0` on Debian, Ubuntu and Fedora, `Microsoft.DotNet.AspNetCore.11` through winget, else Microsoft's `dotnet-install.sh`. `setup.sh status` and `setup.ps1 status` say plainly when it is missing.
- Update in rCommander refuses when the runtime the new version needs is missing, and says which one and the command that installs it. Your running version is not touched. On Linux the reason used to go only to the update's log file; now it shows in the task.
- Linux: updating works when .NET comes from a version manager such as mise. The setup script followed mise's `dotnet` link one step too far and told the system to start rCommander with mise itself, so the tray agent never came up. It now starts the real `dotnet`, and picks one installed on its own (the system's, or `~/.dotnet`) before one that belongs to a version manager, because switching versions there can take the runtime away. This was our bug, and it was in the first 0.1.9 download: if that one left rCommander not running, download 0.1.9 again, unzip it and run `bash rCommander-0.1.9/setup.sh update`. Your data and settings are untouched.
- Linux: when an update fails, going back to the previous version now also puts back the way it was started. In the case above the way back failed too, and rCommander stayed down.
- Restarting the tray agent on Linux no longer means re-reading the whole disk. It remembers how far it had got, and on the way back up it checks only when each folder last changed and re-reads the ones that did, so a server disk is current in seconds or minutes instead of hours. One catch: a file rewritten in place doesn't change its folder, so afterwards it quietly checks the files of the unchanged folders in the background, taking turns with real work. Until that's done the index popover says "Checking file sizes and dates" and folder sizes are not called live, because they aren't, yet. This works on the usual Linux disk formats (ext4, btrfs, xfs, f2fs, zfs, bcachefs); USB sticks with FAT or exFAT, NTFS disks shared with Windows and network shares still get re-read after a restart, because whoever else writes to them may not mark changed folders. Changed exclude rules still mean one walk, and so does the very first start of this version. Windows is unchanged.
- Linux setup now opens the firewall for you in LAN mode, politely: it finds firewalld or ufw, shows exactly which two ports it will open (TCP 8223 for browsers and your other machines, UDP 9713 for discovery, LAN only) and the commands, asks, runs them with sudo and checks they took. Updates don't ask again, and uninstall closes only what setup opened. Bare nftables or iptables setups still get the commands to run yourself; we don't freestyle in your ruleset. `--firewall yes|no` skips the question.
- On Omarchy, the Linux install now adds rCommander to the app launcher: press SUPER + SPACE, type rCommander, and it opens in its own window like an app instead of a browser tab. Updates leave it alone (removed stays removed), uninstall takes it away again, and `--no-launcher` skips it.
- On Windows the tray agent now gets back up by itself: if it crashes or someone ends it in Task Manager, it is running again about 5 seconds later (a deliberate Stop still stops it). Your next update re-registers the logon task once to make this happen.
- Disk usage can now tell you whose files are eating the disk. Open the new Owners panel (or "Space by owner" in the right-click menu), press "Scan with owners", and you get bytes per user, largest first. It's an exact scan that also asks every file who owns it, which is one extra question per file, so it's slower than a plain scan (noticeably on big Windows folders) and only runs when you ask. Exports of the panel come out as CSV or JSON like the others, and CSV exports of the tree and lists gain an owner column (filled in when the scan read owners). Files whose owner can't be read are counted under "Owner not readable" rather than guessed. Linux owners are written but not yet tried on a Linux box.
- The exact disk usage scan got quicker on Windows: about 1.8× the entries per second at the default 4 threads on our test tree (71 k → 127 k entries/s), and it stopped producing around 17 KB of garbage per file while doing it. Still short of the 200 k/s we promised ourselves, and we're saying so.
- Your own menus in the menu bar. View → Customize menus… (also in Settings → Appearance) lets you build a menu of any command or saved script, as its own title after Help or tucked at the end of File, View, Tools and friends. Yes, you may put Rename in there even though the right-click menu has it too: the app keeps itself to one way per command, your menus are your business. A deleted script quietly drops out of the menu, and the dialog tells you which entry went missing.
- New Allocated column in the details list (right-click the column header to show it): what each file really takes on disk, cluster rounding, sparse files and compression included, on Windows and Linux and through other machines too. The tooltip has the exact bytes and points out when a file takes less than its size. Folders honestly say "not counted", because the index only knows logical sizes; the disk usage view measures the real thing. Sortable, hidden until you want it.
- Personalities now remember your floating windows (where they are, how big, folded or not) and which panel stacks you folded. Save one, mess everything up, apply it again: it all comes back.
- Drop files from your desktop straight into a phone, tablet or e-reader. The tray agent holding the device keeps the upload on its own disk until the whole file has arrived, then hands it over in one go under a temporary name and renames it, so the device never shows a half file under the real name. Fail, skip, overwrite and rename-on-conflict work as on a disk, dropped folders are created on the device, and the file's date is offered to the device (keeping it is the device's call; many stamp their own). No undo on a device, and the task says so. Overwriting parks the old file under a temporary name until the new one is safely in place; a device that can't rename files can't do that, so overwriting there is refused with a plain explanation rather than deleting your old file first. If the cable comes out at exactly the wrong moment of an overwrite, the next copy to that name puts the old file back first (or tidies it away if the new one made it), and the task says what it did; until then you see it as `name.….rcold`. Once the browser is done, the task says "sending to <device>" instead of staring at 100 %.
- Copy or move between a device and another of your computers in one go, no more "copy it to a disk first" detour. From the device, the tray agent it is plugged into reads it and streams it across; to the device, the receiving tray agent stages each file and sends it whole. A move off a device deletes the originals (devices have no recycle bin). A full or read-only storage is called full or read-only, not "I/O error", and an unplugged device says it is gone. If the device fills up mid-job, the file already sitting on the tray agent's disk is kept and only handed over again after you make room, not streamed across the network twice; if it's the tray agent's own disk that's full, it says that disk, not the phone. Tried against pretend devices only, and the fleet has only ever been two machines: plug in something real and tell us.
- Settings → Connections → Music Assistant has a "Search the network" button. Music Assistant announces itself over mDNS, so the tray agent asks the network who's home, offers what answers, and checks a server really is Music Assistant before you use it. Typing the address yourself still works for networks that keep quiet.
- The Playback panel shows Music Assistant's own queue for the chosen speaker, not just what rCommander sent it: tracks you added in Music Assistant's app, the radio, the lot, kept live as it changes. Click a track to play it, remove the ones still to come, or clear the queue.
- When Music Assistant can't fetch a file straight from the machine that has it, the tray agent it can reach relays that file instead and slips it back into its old spot in the queue, without touching what's playing or anything you added in Music Assistant. The Playback panel says that's what happened instead of leaving you staring at a silent speaker.
- Subtitles in the video viewer: pick them from the new picker at the top right. Text subtitles inside the file (SRT, ASS, MP4 text) and subtitle files sitting next to the video with the same name (`Film.en.srt`, `Film.de.forced.ass`, `.vtt`) all show up, language and "forced" read from the name. Picture subtitles (Blu-ray PGS, DVD) can't be a track, so they're offered as "burnt in", which converts the video to paint them on. Nothing burns in unless you pick it.
- Pick the audio track: the viewer lists every audio track with its language, format and channels ("German · TrueHD 7.1 · Commentary") and plays the one you choose. Anything but the first track goes through ffmpeg, because browsers only ever play the first one on their own.
- HDR videos that need converting now come out in proper SDR colours (tone-mapped) instead of looking like they were washed with bleach, when the machine's ffmpeg has the zscale and tonemap filters. If it hasn't, the badge says so instead of pretending.
- Conversions decode on the graphics chip where there is one (D3D11VA on Windows, VAAPI on Linux, CUDA with NVIDIA) and fall back to the processor if that fails. The badge tooltip only says "decoded on the GPU" once the running stream really does; before that it says the GPU was asked.
- Video quality: Auto (plays the cheapest way and sizes a conversion to the player instead of sending 4K to a thumbnail), or pick 2160p down to 360p to squeeze a video through a slow link. If a converted video stalls three times in a minute, it drops one quality by itself and tells you. Also in Settings > Viewer > Video quality.
- Word and OpenDocument files now open the way LibreOffice lays them out: real pages, headers and footers, footnotes, pictures Word drew in its own old formats, the lot. Tracked changes show the way the document was saved to show them (if it was set to show the final text, that is what you get). The conversion runs with links, macros and anything that would phone home switched off. The tray agent on the computer that holds the file asks LibreOffice for a PDF, keeps it for next time, and the viewer shows it. Spreadsheets and slide decks (XLSX, ODS, PPTX, ODP and their older cousins) open the same way. No LibreOffice on that computer? The viewer says so, shows the quick view it always had for documents, and offers to take you to the install. **l** switches between the two.
- Comic books (CBZ, CBR, CB7, CBT) get a reader of their own: pages in the right order (page 2 before page 10, as nature intended), arrows, PgUp/PgDn, Space, Home and End to turn, click the edges, fit to width or height (**f**), one page or two side by side (**d**). Works for comics on your other computers and inside other archives too.
- DjVu files open in the same page reader. The tray agent on the file's computer renders each page with DjVuLibre, which now has its own row in Tools with install hints for Windows and Linux; without it, the viewer tells you what to install instead of staring blankly.
- Pausing a sync or a script now pauses the copy, move or other job it is waiting on, on whichever machine that job runs, and Resume wakes it up again. Before, the parent took a nap while its child kept shovelling bytes. Cancel already took the children along; it still does.
- Fleet search can look inside files: add `content:"some text"` (or fill in **Text inside** in the new Advanced form) next to a name, extension, size, date or folder filter, press Enter, and every machine reads the files its index picks and streams back the ones that contain the text, with the matching line in a new Match column. It is bounded on purpose: text files only, at most 1000 files of up to 8 MB each per machine, newest first, and never a whole disk (a content search with no other filter is refused). Whatever was left unread is named per machine. While you type, the box only previews which files would be read.
- Fleet search has an **Advanced** form: name words, a name pattern with `*` and `?`, type, extensions, size from/to, modified from/to, a drive or folder (`in:D:\` or `in:/mnt/data`), which machines, hidden files and the text inside. It writes the search box for you, so the box still says exactly what is searched, and anything it has no field for stays as you typed it.
- Back and Forward now step into and out of fleet search results like any folder: open a hit's folder, press Back, and you are in the results again, on the same row; Forward takes you back out.
- Swarm copy's "identical" (same size and time) can now be checked for real: **Confirm by hash** in the copy dialog reads both sides of each identical pair on its own machine, with progress and a Stop button, and a pair whose hashes differ becomes a clash for you to decide instead of being skipped. Synchronize directories already had this as **By content**.
- The index status popup now opens as a short summary: one block per drive with its state, item count, feed, and counts such as "87 unreadable folders". The long lists (unreadable folders, exclude rules, folders the live feed cannot watch) are folded behind a "Show 87 unreadable folders" button and open in place, in a scrolling box. Nothing was removed.
- A pane no longer says "live" while the folder sizes in it are old: on a drive the tray agent cannot follow live, the chip reads "live · sizes 5 h old", the size cells turn italic, and their tooltips say when the sizes were last checked, why they are not live and when they are checked again. A junction or a drive mounted in a folder now shows DIR (another drive or a link, not counted here) instead of ≈ 0 B.
- Folder sizes now catch up when the index was behind. Refresh, or opening a folder, checks it against the disk, has the tray agent fix its index, and then shows the new size of that folder and of every folder above it. Before, a folder could keep showing its old size after you deleted files in it, even after Refresh, and a folder the index had not seen yet could show 0 B although it held files.
- Logs and problem reports now show your own local time with its offset (for example 09:18 +01:00), not UTC. The tray agent names and starts each day's log file at local midnight; older logs stay readable.
- Permissions: right-click a file or folder and choose **Permissions…**, or click Owner or Read-only in the inspector, to see and change who may read, write and run it, and its owner and group, on any of your computers.
- Before you apply, a preview says what would change, what would be refused and why, and how many folders it could not look into.
- It can cover a whole folder tree, and **Undo** puts the old values back.
- The tray agent only changes what its own user may change. When something needs root, it says so in words and never asks for sudo.
- A change the file system ignores, as on an NTFS or exFAT disk mounted on Linux, is reported as ignored, not as done.
- On Windows it shows and sets the read-only attribute, and lists the access rules.
- Built and tested on Windows only, with stand-ins for Linux: the Linux side has not run on Linux yet (Part 18 of the test guide). The fleet has only been tested on two machines, a Windows 11 PC and a Linux server.
- On Linux the index keeps up with the disk again instead of falling hours behind. One folder the tray agent may not read (a Docker volume, a print spool) used to switch off live updates for the whole drive, and rCommander then walked the entire drive every few hours to catch up. Now that folder is listed as unreadable and everything else stays live; if events pile up faster than they can be read, only the folders that changed are read again, never the whole drive; and if the Linux watch limit runs out, the index popover names the folders without live updates and the command that raises the limit. Not yet run on a real Linux machine; the fleet has only been tested on two machines.
- On Linux, partitions that are not mounted, such as the Windows partition of a dual boot or a USB stick nobody has opened yet, now show in the drive picker as "Not mounted". Mount and unmount them from the drive's right-click menu, or with the Mount button that appears when you open one. When the system wants your password for it, it asks in its own window; rCommander never asks for it and never sees it.
- A Windows partition mounts read-only until rCommander has seen that Windows shut down fully. Fast Startup leaves it half asleep, and writing to it then can cost data on both systems, so rCommander says so and tells you how to turn Fast Startup off.
- EFI, recovery and similar partitions sit in a closed "Hidden partitions" section at the end of the drive picker, each with the reason it is hidden. Hidden, not gone: one click opens it.
- On Windows, volumes without a drive letter now show in the drive picker, with how to give them one in Disk Management.
- On Windows, USB sticks, card readers and external USB disks can be ejected from the drive's right-click menu. When Windows refuses, rCommander says who is holding on: one of its own copies, or the program Windows names (when Windows names only a device, it says "another program"). The partitions of the PC's own disk never offer it.
- Not yet tried on real hardware. Nothing has been mounted, unmounted or ejected for real so far (Part 20 of the test guide), and the fleet has only been tested on two machines.
- No more "Loading…" forever because a window ran out of connections. The browser lets a page keep only six connections to the tray agent, and every live stream (a folder being watched, a running copy, the speakers, a live disk search, a search inside files) held one of them for as long as it ran. Now all of them travel over the one connection each rCommander window already keeps open for your session, and peers' streams come through it too (your tray agent fetches them from the other machine), so a window with ten copies running still has every connection free for folders and thumbnails. Copies follow up to sixteen at once live instead of two. Guests, who have no session connection, keep the old way. Tested with the agent's own tests, including one that reproduces the jam on a real server (six streams open, the seventh request stuck) and shows it gone with the streams moved over; not yet tried on a real busy window.
- A busy window is much less likely to leave folders saying "Loading…" forever. The browser lets a page keep only six connections open to the tray agent, and rCommander could spend all six on things that never hang up: a stream per running copy, six thumbnails per grid pane, one for speakers that had stopped playing an hour ago. After that every other request waited in line for good. Now a window follows at most two copies through a stream of their own and checks the rest once a second; all panes share three thumbnail loads, one per pane while another pane waits, and a thumbnail still loading after 20 seconds is dropped and asked again later (twice, then the tile keeps its icon), so one slow phone in one pane no longer holds up the others; the speakers keep a line open only while something plays; and the task panel stops asking again while its last question is still out. That was the stop-gap; the line above moves the streams off those six connections altogether. The thumbnail sharing stays (thumbnails are ordinary downloads), and a playing video still takes a connection of its own. Not yet tried on a real busy window; the tests are happy, which is a start.
- Update all no longer gives up on a slow machine. It waited two minutes for each machine to come back on the new version; a Linux server that took a little longer ran out the clock, so the machine you clicked from was never updated and nothing said why. It now waits up to six minutes and says how long it has been waiting, a machine that finished its update before we looked counts as updated, every update shows up in the task panel as it starts, and when the sequence does stop, the machines it did not reach say so in Help ▸ About ▸ System. A machine that is restarting into its new version also stays on the list as unreachable, instead of being forgotten and called unknown, so the task panel keeps following its update. Tried on our two machines, which is the whole fleet.
- Fleet update map: Help ▸ Fleet update map… (or **Fleet map…** next to Update all in Help ▸ About ▸ System, or the toast Update all shows when it starts) draws every machine you have as one small square, like an old disk defragmenter, coloured by where its update stands: waiting, updating, restarting, back on the new version, failed, needs a hand command, offline, update available, up to date or not known. It fills in live while Update all runs. Hover a square for the machine and its state; click it for the details and everything its update said so far, with the command to copy when one has to be run by hand. The legend counts each colour, and clicking a colour shows only those machines. Beside the map, the same machines as a list (machine, OS, version now → new, state, progress, duration, last message), sortable by any column, with one selection shared by both (Ctrl+click adds, Shift+click takes a range). While a run is going it also guesses how long is left. Update all itself still goes one machine at a time; waves, groups and other fleet-wide jobs come later. The map and list are built for 10 000 machines and checked with 10 000 made-up ones in the tests, but the fleet has only been tested on two real machines, a Windows 11 PC and a Linux server.
- The Long Walk's lake now sits under the mountains. Its reflection was drawn in the wrong half: an upside-down copy of the mountains hung over the real ones, so it looked like two wallpapers on top of each other, and the lake below was an empty dark band. The water now mirrors the mountains the way the original pictures always did.
- View ▸ Wallpaper ▸ Wallpaper settings now puts a box and "✓ Showing" on the one wallpaper behind your panes, or on None when there is none. A slightly whiter font was all it had before, which was asking a lot.
- No two wallpapers share a name any more. Copy The Long Walk twice, upload two files called holiday.jpg or rename one to a name already taken, and the newcomer gets a number ("Holiday 2") and a note saying so. Wallpapers you already have with the same name are numbered the next time rCommander loads them.
- View ▸ Wallpaper ▸ Wallpaper settings now puts a script on top of your wallpaper: something moving over a still picture, with the wallpaper underneath still yours. Pick one for every wallpaper, or let a wallpaper keep its own. The first line of the dialog says what is showing, and it is true.
- The moving wallpapers now show their actual script. Change one and you get your own version; the built-in stays where it was.
- New on top: Corner Copy. The rCommander window bounces round the screen and takes the next machine colour at every wall. Hit a corner exactly and it presses F5 on itself. Copies wander back into the void after a minute.
- Fireflies on top no longer turns the window grey. The layer it draws on came with an opaque sheet behind it, so it hid your wallpaper and its pale specks vanished against the sheet. Same for Corner Copy and any script you put on top: they now draw over your wallpaper, as promised.
- Your own wallpapers are easier to look after. Click one to show it, and the box under it says it is yours: change its name, pick what it shows (a built-in picture, a moving one, your own file or script), Duplicate it, or Delete… it after a plain question that says what shows instead. New wallpaper starts one from scratch. A built-in now gets copied once, the first time you change it, as "<Name> (my version)"; after that your changes go to that copy instead of making "(my version) 2", "3" and so on.
- The "On top" row is now "Effect on top", with None, Fireflies and Corner Copy and a line on what each one does (Corner Copy: the rCommander logo bounces off the edges and copies itself on a perfect corner hit). "Use this effect with every wallpaper / only <name>" replaces the puzzling "(this wallpaper's own)" and "(the default)".
- Stop in a wallpaper's script editor stops that script until you reload the page, or pick the wallpaper again. A short break, not a ban.
- After an update, reload any rCommander tab that was already open. A tab still on the old version does not know about the scripts on top, and when it saves your wallpaper settings it can drop the "on top" choices.
- Open with… arrives on Linux. Right-click a file, pick Open with…, and rCommander lists the apps your desktop has for that kind of file (the default one marked, the rest under "Other apps"), straight from the desktop's own registrations. Click one and it opens. No shell gets near your file name, however creative it is, and the app keeps running when the tray agent restarts. Windows still shows no app chooser for a tray agent, so there it stays Open with default app.
- Files you opened from inside an archive can go back into it now: Copy back writes your edits into the archive, as a task in the task view. Same for files from another machine, which now copy back through that machine's tray agent instead of a plain copy job.
- Copy back by itself: switch it on in Settings → Files and lists (or per copy in Tools → Opened copies) and every save in the app goes back to the original once the app has finished saving, each one a task you can watch. If someone changed the original meanwhile, the task stops and asks; it never flattens their work without your yes, and a no keeps their version and turns the automatic copy back off for that file.
- Synchronize directories between two machines no longer marks steps as failed because the other machine was slow to answer one "how is it going?" check. The work there carried on regardless and usually finished fine, so the sync reported failures that weren't. Now it waits, says it's stalled, and asks again.
- A copy from another machine whose connection went quiet mid-file could hang for good. It noticed the silence after 30 seconds and tried to reconnect, but if the other machine then didn't answer at all, the task sat at Stalled forever, even after the network came back. Every reconnect attempt now gives up after the same 30 seconds and tries again, so the copy carries on soon after the other machine is back, from where it stopped.
- The same hang had cousins. A copy that asked the other machine for its file list or told it which files to send, a sync, script or held request that started a task over there, an undo, and a file opened from another machine could each wait for good on a machine that took the call and never answered. Each of those now gives up in about 30 seconds (plus whatever wait it asked for) and says the machine did not answer; a copy stalls and asks again. Connecting to a machine that is switched off now gives up after 10 seconds instead of the two minutes or so the operating system allows, and a machine that drops off the network mid-call is noticed within about a minute. Tried on loopback with fakes, not on a real machine that hung.
- The calls that can honestly take long don't hang any more either: working out everything a copy should send, moving a move's sources to the bin, a sync's folder lists and file hashes, a copy back, and whatever your browser asks of another machine through this one (uploads, verbs, subtitles, document previews, reports, storage cleans, downloads). The other machine now says "still working" every few seconds while it is busy, and if it says nothing for 30 seconds the copy stalls and asks again, the sync step or copy back fails with "did not answer", and the browser gets told the machine did not answer. A download or upload that keeps moving is never cut, however long it runs; one that stops dead for 30 seconds is. An older rCommander on the other machine doesn't know how to say "still working", so calls to it wait as long as before until it is updated. Tried on loopback with fakes and a hand-moved clock, not on a real machine that hung.
- Shift with the arrow keys selects files, like in Explorer: hold Shift and press Down or Up and the selection grows from where you started, go back and it shrinks, and Shift+Home, Shift+End, Shift+Page Up and Shift+Page Down take it to the top, the bottom or a page away. Files you had already marked with Insert, Space or Ctrl+click stay marked. It works in every keyboard layout but Far's, Midnight Commander's and Total Commander's, in the folder tree too, and Shift+click picks up from where the keyboard left off (and the other way round). In the Explorer and VS Code layouts Shift+Down used to mark one file and move on; it selects a range now. The Far, Midnight Commander and Total Commander layouts keep their own way, as those programs do: Shift+Down marks or unmarks the file and moves down, Shift+Up now does the same moving up, and Shift+Page Up, Page Down, Home and End mark every file on the way there (or unmark them, if you start on a marked one).
- The Total Commander, Windows Explorer, Directory Opus, XYplorer and VS Code keyboard layouts now behave like the real programs, checked against their own help. Total Commander: Space marks a file and stays put (Insert still moves on), Shift+Down and Shift+Up mark file by file, Shift+Home and Shift+End mark everything up to the top or bottom, F2 rereads the folder, F9 opens the menus and Alt+Enter the properties. Explorer, Directory Opus and XYplorer: the arrow keys move the selection itself, Ctrl+arrows move without touching it, Space selects, Ctrl+Space picks one more or drops it, and typing the first letters of a name jumps there. XYplorer's Insert marks without moving and F3 is its quick search; Directory Opus gets Ctrl+I to invert; Explorer gets Alt+P and Alt+Enter for the preview and properties and Ctrl+Shift+2 / 6 for thumbnails and details. VS Code: typing jumps to a name too, Ctrl+Shift+Enter picks a file, F3 filters.
- Every view now shows a folder in the order you picked. The folder tree and the outer columns of the Miller view used to stay in name order whatever the pane was sorted by; now they follow it too (folders first, as in the list), and the tree gets the same Sort button in the status bar as the icon view and the Miller view, so you can change the order there by mouse. The disk usage view keeps its own sort. The icon view already followed the list's order and still does.
- The terminal keymaps now behave like the programs they copy. In vifm, `t` tags without moving and `v` starts a fresh visual selection; in lf and vifm, Esc in visual mode drops the range instead of keeping it. superfile marks with Shift+arrows and J / K, yazi's Shift+Page Up / Down scroll half a page, and `O` and Shift+Enter open with another app. In yazi `Z` is now the frecent-folder jump and `z` finds a file by name, as in yazi itself. New keys from the originals: ranger `r` open with, `R` reload, `=` permissions, `o r` / `o t`; nnn `t` sorts, `o` open with, `z` archive; lf `s b` and `z r`; Far and Midnight Commander F9 opens the menu bar and Ctrl+U swaps the panes, plus Far's Ctrl+F8, Ctrl+Q and Ctrl+A and mc's Ctrl+X prefix (compare folders, permissions, jobs, quick view, hotlist). A new "Reverse the sort" sits in the column header's menu.
- Copy in rCommander, paste in Dolphin, Nautilus or Explorer. Copy and Cut now also put the files on your computer's clipboard (the toast says "also for other apps", or why not), so other apps can paste them, and a Cut there moves them. It works the other way round too: files you copy or cut in another app are what Paste drops into the pane, until you next Copy in rCommander. Only in a browser on the computer the files are on; files inside archives or on a phone stay inside rCommander. Settings → Files and lists → "Share Copy/Cut/Paste with other apps" turns it off. Tried on Linux (KDE Plasma on Wayland) only; the Windows side is built but has not run yet, and X11 needs xclip and offers other apps a copy only. When the tray agent restarts, files it put on the clipboard leave it.
- Live wallpapers and the Christmas snow move again if your desktop's animations are set to instant. Turning animations off or to instant (KDE does this with its speed slider) also tells the browser you want less motion, so rCommander froze the fireflies, the drifting wallpapers and the snow. New: Settings ▸ Appearance ▸ Motion, with Follow the system (the default, and it tells you what your system is asking for), Always allow motion, or Always reduce motion. When a live wallpaper stands still for this reason, the wallpaper dialog says so and has an Allow motion button. If you had told the snow to fall anyway, that choice carries over as Always allow motion.
- A FAT or EFI partition's top folder (such as /boot on Linux) no longer claims it was last changed on 1 January 1970. FAT keeps no time for it, so rCommander now shows a dash, in the list, the inspector, disk usage and everywhere else a date shows.
- Disk usage sorts names the way the file list does: "Folder 2" before "Folder 10", "9 notes" before "100 notes", capitals and accents ignored, and folders first.
- Cut in rCommander, paste in rCommander, and your computer's clipboard is emptied afterwards, as other file managers do, so Dolphin, Nautilus or Explorer can't try to move the same files a second time. If you copied something else in another app in between, that stays on the clipboard.
- Changing a built-in effect on top (Fireflies, Corner Copy) a second time no longer makes "Corner Copy (my version) 2". Like wallpapers, the built-in is copied once and later changes go to your own version.
- The fleet update map remembers your last ten Update all runs, also after the page reloads (which it does when this machine updates last). Pick one next to Update all to see how each machine ended; Now shows the fleet as it is. Kept with your account, not for guests.
- An open folder that fell back to its own file watcher while the index was paused, or busy walking a drive again, now goes back to following the index once the walk is done. It used to stay on its own watcher until you left the folder, if the walk took longer than a second.
- The live views of another machine don't hang on it any more either: a task's progress, a watched folder, the speakers panel, a search that walks the folders, and a search inside files from the fleet search box. That machine now sends a small "still here" every few seconds, even when nothing is happening, so a quiet folder or a long search that finds nothing stays open as long as you like. If it sends nothing at all for 30 seconds, rCommander stops waiting: the folder's badge says the machine stopped answering and reconnects on its own, waiting a little longer each time it fails (up to a minute), the search keeps what it found and names the machine as unreachable, and the task falls back to asking now and then. An older rCommander on the other machine doesn't send "still here", so its live views wait as before until it is updated. Tried on loopback against a fake machine that hangs, not on a real machine that hung; the fleet has only ever been tested on two machines.
- More of Total Commander in the Total Commander keymap. Space on a folder marks it and counts its size (exact, in the Size column), Alt+Shift+Enter counts every folder in the folder. Ctrl+U swaps the panes, Ctrl+Left and Ctrl+Right show the folder under the cursor in the left or right pane, Ctrl+\ goes to the root of the drive, Ctrl+B lists every file below the folder in one list (from the index, up to 5000 files), Num / brings back the marks you just lost, and Alt+Num + or − marks or unmarks every file with the same extension. Quick search works as in Total Commander: Ctrl+Alt with a letter opens a search box at the foot of the pane and jumps to the first name starting with what you type (`*` matches anywhere, Up and Down go to the other matches, Enter opens), and a plain letter goes to the command line. Prefer letters alone for quick search? Settings → Files and lists → Quick search. Not there yet: Ctrl+F1's brief view.
- When another machine's file or answer broke off before any of it arrived, the browser got an unexplained server error (500). It now says that machine stopped answering (502); one that breaks off midway ends as a cut-off download, as before.
- Music played to speakers from another machine gets the same honest answer now: if that machine breaks off before any of the file arrived, the speaker is told it stopped answering (502), and if it breaks off midway the stream is cut off, so the speaker never takes a short file for a whole one.
- A copy between machines onto a slow disk no longer drops its connection and starts over when writing one piece takes longer than 30 seconds. Only time spent waiting for the other machine counts towards its "stopped sending" limit now, not time spent writing to your disk.
- A floating panel window that was never moved is now marked "not placed yet" outright, instead of by a position off the left of the screen, so a window's real position can never be taken for it and sent to the right edge. Unmoved windows still open at the right edge, also in workspaces and personalities saved before.
- "Exact scan of this folder" runs about a quarter faster on Linux: each folder is read with one listing and one look per entry, without building a full path for every file. Measured on a generated tree of 500 000 entries with 4 threads: about 440 k to about 550 k entries per second.
- rCommander has its own keymap now, and it is the default: the keys of a Windows file manager. Arrows, Home, End, PgUp and PgDn move, Shift with them marks a range, Enter opens, Backspace or Alt+Up goes up, Alt+Left and Alt+Right go back and forward, F2 renames, F3 views, F4 edits, F5 copies, F6 moves, F7 makes a folder, F8 or Del moves to the trash and Shift+Del deletes for good (it asks first), Ctrl+C, Ctrl+X and Ctrl+V copy, cut and paste, Ctrl+A marks all, Ctrl+F filters, Ctrl+L goes to the address, Space or Insert marks and Tab switches panes. Since F5 copies, Ctrl+R refreshes; browsers keep Ctrl+T and Ctrl+W for themselves, so a new tab is Ctrl+Alt+N and closing one Ctrl+Alt+W. If you picked a keymap before, you keep it.
- The other keymaps behave like their apps. A key that Total Commander, Far, Midnight Commander, yazi, lf, ranger, vifm, nnn, superfile, Explorer, Directory Opus, XYplorer or VS Code use for something rCommander cannot do yet now does nothing in that keymap, instead of doing some unrelated rCommander thing. Several keys were corrected to what the app really does (for example Far's Alt+letter fast find, yazi's Tab for the preview panel and nnn's x to delete).
- Each personality now brings its app's own default colours: Total Commander's white window with red marks, Far's and Midnight Commander's blue panels with the black-on-cyan cursor bar, the Windows light look for Explorer, Directory Opus and XYplorer, VS Code's Dark Modern, and the default terminal colours of yazi, lf, ranger, vifm and nnn, and superfile's Catppuccin Mocha. A few colours are a touch darker or lighter than the original where it would otherwise be hard to read. rCommander's own personality keeps rC Dark. New personalities for nnn and superfile.
- Compacting the task history (a clean in Settings > Storage, or the storage budget) no longer fails now and then with "Could not find file ...jobs.db-wal": the database's side files can vanish while their size is read, and that is now taken as nothing to count.
- Force update, in Help ▸ Check for updates: downloads the release you already run and installs it again over itself, for when a release was put up again under the same number or your files got damaged. Settings are kept, and if the new files don't start, the old ones come back.
- A server without a screen is no longer a dead end. Opening rCommander there from another machine now tells you what to type on the server to set a password: `setup.sh password`. And `setup.sh key` shows its shared key in the terminal, for the machine that joins next.
- When two machines have different shared keys, both used to say "use the other one's key". Do that on both and you have swapped keys and still no connection. Settings ▸ Connections now says to change one of the two only, and a machine that already shares its key with others says to change the newcomer.
- Restarting rCommander on Linux while it is still learning a big drive no longer takes half a minute: it stops at once.
- While rCommander on Linux sets up live updates for a big drive, the index status says so and counts the folders. It used to say nothing at all for minutes.
- Settings ▸ Connections no longer calls the firewall "unknown" when another machine has just come in through it, and no longer lists commands for firewalls a Linux machine does not have.
- The addresses setup and the agent's start print for your other machines leave out Docker's own, which no other machine can reach.
- Far Manager's colours now keep the black-on-cyan cursor bar, the dark blue bars and menus: Far's own panel text colour had quietly re-tinted them a shade of the panel blue, so the cursor was hard to find.

- [x] mixtape, the 1985 one
- [ ] candles for the cake (19, count them three times)
- [ ] wax for the tomte's skis (he keeps braking on the tips)

## 0.1.8

*Linux moves in.* rCommander has run on Linux since the first release, but Linux lived in the guest room: the agent worked there, and the tests ran somewhere else. Not any more. Every test now passes on Linux too, run natively on the Linux boot of the same PC, and every push checks it again so it stays that way. On the same day the old Windows-only window this whole project started as retired. The web UI had been doing its job since 0.1.0; the old window left quietly, and nobody had to ask twice.

*The rest of the house.* Phones, tablets and e-readers you plug in now show up as drives (tried with one e-reader so far, so bring yours). Word and RTF documents open in the viewer as real pages, with their margins, headers and footnotes, instead of a polite pile of text. And the agent no longer crashes on its way out the door: on Linux it left a core dump behind every time the service stopped, like a guest who slams it. This one was going to be small. It grew on two operating systems at once, which is at least new.

### Phones, tablets and e-readers

- Phones, tablets and e-readers plugged into a computer now show up as drives, under their own name and one per storage (such as "Supernote Nomad · Internal shared storage"). Every one of your computers can browse them.
- On a device you can copy to and from it, make a new folder, rename and delete. There is no undo and no recycle bin there, so a delete on a device is for good.
- So far this has been tried with one e-reader (a Supernote Nomad) on both boots of one PC, Linux and Windows 11: reading, copying both ways, copying on the device, new folder, rename and delete (overwriting on Linux only). Other devices are still to be tried.
- On Linux with KDE, rCommander and Dolphin can use a device at the same time. Elsewhere, a device another program holds says which program has it and offers Retry.
- Opening a device before rCommander has met its storages goes straight into the storage when there is only one, instead of stopping at a folder named with a row of numbers. A device with more than one (a phone and its SD card) lists them by name, such as "Internal shared storage" and "SD card". Not yet tried with a real device.
- rCommander lets go of a device 30 seconds after you last used it, so other programs can have it back. Go ▸ Release this MTP device lets go at once.
- A device plugged into a computer without a desktop session, such as a home server, is not supported.

### Documents in the viewer

- Word (.docx) documents now open in the viewer the way they look in Word: real pages with their size and margins, headers and footers, fonts, tables, pictures and footnotes. A document whose layout the viewer cannot read is shown as plain text flow instead, and the viewer says so.
- LibreOffice (.odt) and RTF documents open formatted on a white page, and older Word (.doc) files as plain text. The inspector previews them all; for Word it shows the plain text flow.
- RTF documents (WordPad and older Word files) read much better: bullet and numbered lists, headings, page breaks, headers and footers, footnotes with links, tables of contents with dot leaders, nested and merged tables, borders and spacing. A line above the page says what was left out, such as old Windows pictures.
- Enter still opens a document in its own app when it can. When it cannot, the document now opens in the viewer instead of downloading.

### Menus, tabs and refreshing

- The menu bar went on a diet. Anything you can do by right-clicking the thing itself (a file, a tab, a column header, a splitter, a task, a machine, a drive, a favourite) now lives only there, so the menus at the top keep what is not about one particular thing. The basics stay in both places: undo and redo, cut, copy and paste, copy path, find and filter, new file, new folder, upload, Properties and Sign out, plus the toolbar and menu bar switches and Reset panels, so a hidden toolbar can always come back.
- Sorting and columns are in the column header's right-click menu and the Sort button in the status bar; list modes, hidden files and the folder's look are in the right-click menu of the empty part of the list.
- The new tab, split right and split down buttons now sit together right after the last tab, where your eyes already are, instead of at the far end of the tab bar. Settings ▸ Appearance ▸ "New tab and split buttons" puts them back at the right end.
- Refreshing a folder is easier: Ctrl+R in the file list (F5 too in the Explorer and XYplorer layouts; layouts that use Ctrl+R for something else keep it), Refresh in the right-click menu of a file or folder, or a click on the pane's "live" label.
- While it refreshes, the label says "refreshing…" and then "refreshed" in yellow for a moment, so you can see it happened.
- The drive list (the drive button, Alt+F1) now has a right-click menu too: right-click a disk, a device or a machine there to open it, open it in a new tab, release a device or see its properties. Before, a right-click there did nothing at all.

### Tasks and files

- The task panel is tidier: one column at any width, running and waiting tasks on top (newest first), a thin line, then the finished ones (newest first).
- A task takes one or two lines and shows its disk. Click it to unfold its progress, its own speed graph, its files and its buttons.
- Clear finished now really clears the finished tasks, and they stay cleared.
- On Linux, copies, moves and the other file tasks now go through a folder's files in name order, as on Windows, so a task's file list is alphabetical there too.
- On Linux, the inspector now shows who owns a file or folder (owner:group). When rCommander may not write somewhere, it says why, for example "Owned by root (group root). The tray agent runs as alice, which may only read here." A copy, move, rename or delete refused for that reason says the same in the task panel.
- On Windows, the inspector says when a file has the read-only attribute.

### Index and search

- On Linux, and on Windows when rCommander runs without administrator rights, a folder that a program unpacks somewhere else and then moves into place (an updater, say) now shows up in the index with all its files, not as an empty folder.
- Such a move, like Chrome's hourly update, no longer sends the index back over the whole drive: only that folder is read. A folder moved in from a place the index leaves out now shows its files at once.
- Skipping several folders quickly in the index details no longer loses one of them on the way: every skip now lands in the list of left-out folders.
- Skipping a folder re-reads only the drive it is on, not every drive of the machine.
- A drive with several unreadable folders has a "Skip all" button: one confirmation, one change.
- A folder you just skipped shows "skipped · walking again" until its drive has been read again, so a skip that worked no longer looks like it failed.
- The index details say how many folders are left out of the index, with an Edit link to that list in Settings ▸ Index.
- The index details are wider, so long folder paths fit.
- The bottom status bar has its room back: the index dot and the "Index: on/off" chip are gone from it. The index badge beside the machine button is now always there (a quiet dot while all is well) and opens the same details. "Use index" is still in the View menu, the command palette and Settings.
- Fleet search: clicking a lit kind chip (Photos, Videos, Music, Documents, Archives) now takes its word out of the search again. Before, it put the word in quotes, which left a search for files named "photos" behind and piled up with every further click.

### Installing

- Windows with Smart App Control turned on blocks rCommander outright, with no Run anyway: it only lets signed programs through, and rCommander is not signed. The install guide says so before you start.

### Stability

- The agent no longer crashes on its way out. On Linux it used to leave a core dump behind every time the service was stopped or restarted.
- The "rCommander stopped unexpectedly last time" notice now goes away by itself after 30 seconds instead of waiting for you to close it. It is still shown only once; Help ▸ Report a problem… reports it later.

*Coming next.* Two features, which in this house is how a big release starts. **Permissions:** see and change who may read and write a file or folder on any of your computers, as far as rCommander itself is allowed there and not one step further. It will never ask for sudo, and it will never claim a change stuck when it did not. **Disks:** the partitions and USB sticks sitting unmounted will show up in the drive picker. The ones your computer lets you mount will mount with a click, and on Windows you will at least see them. A Windows partition seen from Linux mounts read-only unless Windows really shut down, because we like your files where they are. Only two things, so the next release will be small. You know how this ends.

## 0.1.7

> **Updated 2026-11-15:** the Windows setup program `rCommander-Setup.exe` was added to this release, and `rCommander-0.1.7.zip` and `SHA256SUMS` were swapped for a rebuild whose only change is the setup script it needs (`setup.ps1`, plus `README-INSTALL.md`); rCommander itself is the same 0.1.7. The setup program is new, so it is worth testing a bit, but it should work fine: put it next to the zip and double-click it.

*Sjutton också!* This one was going to be small. So was the one before it, and the one before that, and by now "this release will be small" is less a plan than a family tradition. When a Swede fails, they say *sjutton också!*, roughly "seventeen as well!", a curse so mild it is printed on children's books. It is also, by pure coincidence and no planning whatsoever, this version's name: 0.1.7, seventeen. So when this list grows longer than promised (it will, it already has), you know what to say. We said it first.

*Zoom out.* See? It grew. For seven releases we stared so hard at files that we forgot to look up. Files live on drives, drives live in machines, and machines, it turns out, come in fleets. rCommander could tell you a file's size to the byte, but not whether the universe around it had room for one more. Now it can. We also pretended you own forty machines, just to see what would break. Quite a lot did. You probably don't own forty, but if you ever do, the header is ready.

*Released on Friday the 13th.* In Italy, 17 is the unlucky number, so this is the unluckiest number we have ever shipped, on the unluckiest day we could find, in two countries at once. We checked for black cats, walked around every ladder, and updated our own machines first. Nothing went wrong. Something went right, which is suspicious.

- Favourites, like Total Commander's directory hotlist: every pane has a star after its drive button, filled when the folder is a favourite. Click it (or press Ctrl+D in the Total Commander keys) for the favourites menu; right-click it to add or remove this folder. Bookmarks are now called favourites and nothing is lost: your letters (m and ' with a letter) still work.
- Recent folders (in the favourites menu and Go ▸ Recent folders) no longer lists the folder you are in.
- Favourites can sit in groups (shown as submenus, up to three levels deep) with separator lines between them. Every entry has a key to press: put & before a letter in its name to choose it, otherwise the menu numbers them 1-9, then a-z. The menu also has Recent folders and History (this pane's back list).
- Favourites > Configure... arranges them: rename, give or take a letter, drag or Alt+Up/Down to reorder, move into a group, add groups and separators, change the folder or machine. A favourite can also open a second folder in the other pane at the same time.
- A favourite on a machine that is switched off shows dimmed with the reason, and choosing it says why instead of waiting.
- If you roll back to 0.1.6, its next save of your favourites drops groups, separators and second folders, but keeps every favourite, in order.
- Settings: each section now shows on its own. Pick one on the left and only that section is shown; All at the top shows them all as before. Settings opens on the section you chose last, and a search still looks through every section.
- Search every machine at once: the toolbar's Search button (or Ctrl+Alt+F; Alt+F7 in the Total Commander keys) opens one box over the index of every machine, with results while you type, newest first, each with its machine's colour. Plain words find names; chips add Photos, Videos, Music, Documents, Archives, This week, This year, Over 100 MB, Over 1 GB, Files only, and turn machines on or off. For more: "a phrase", `a or b` (or `a | b`), `-word`, `/regular expressions/`, `size:>10mb`, `modified:2024`, `ext:jpg,heic`, `path:photos`, `machine:name`. A machine that is off, unreachable, without an index or too old to search is named at the top with why, never silently left out. Enter opens the results in a pane, where you sort, mark, view (stepping across machines), open, rename, trash or copy them like any folder. Only file names and details are searched, not what is inside files. Not yet tried on real machines; the fleet as a whole has only ever been tested on two.
- Copy or move search results from several machines into one folder in one go: one job pulls from every machine, every file lands directly in the folder, and name clashes are asked once before anything moves, showing both sides, with "the same for all" and "skip identical ones". Not yet tried on real machines.
- Search results now work like any file list: Enter on a file opens it where it is (the viewer steps through the results, so you can look at the photos one after another), and Enter on a folder opens that folder. To go to the folder a result is in, right-click it and choose Show in its folder (also in the Go menu). This applies to every search, not only searches across machines.
- Views without column headers (the thumbnail grid and Miller columns) show how the list is sorted in the status bar, for example "Sort: Modified ↓". Click it to choose another order or a secondary sort: the same choices as the column headers in the Details view.
- On Windows, the index no longer re-reads a whole drive after a program creates and removes a temporary folder.
- When the index cannot read a folder, the status popover now names it and says why (damaged on disk, or access denied). For a damaged folder it shows the full Windows disk check that repairs it (`chkdsk X: /f`) with a Copy button, and every such folder has a Skip this folder button that leaves it out of the index and search. Turning the index or the drive off and on no longer hides the problem: it stays shown until the folder can be read or is skipped. A drive marked this way by an earlier version is re-checked once to name its folders, and stays marked meanwhile.
- Settings has a Simple / Advanced switch: everyday options show by default, and limits, intervals, caches and tool overrides appear with "Show advanced settings" (a search still finds them, and one you changed always stays in sight).
- Advanced settings stand out: a colour of their own (taken from your theme), a faint tint behind each one, and the same colour on the Show advanced settings switch.
- Settings > Storage speaks plainer: "Search index", "Files unpacked from archives", "Copies between machines", "Task output", "Tray agent log", "Sessions and signed-in browsers", and your own data now names favourites and folder looks.
- Your machines now share what they learn about new releases: opening rCommander or the tray menu makes that machine look for an update (at most every 15 minutes), the others hear about it, and the Updates window, Help > About > Machines and the tray say "latest x.y.z (checked by <machine> N min ago)", or that no machine has checked for two days. Each machine still checks and verifies a release itself before it installs it. Only tested with two computers so far.
- Help > What's new now shows every version's changes, newest first, all the way back to the first release, not only the version you run.
- Playing on a Music Assistant speaker: the now-playing bar and the Playback panel show the song Music Assistant really plays, also when it was added in Music Assistant itself or by its radio (then marked "added in Music Assistant"), instead of an old title while the progress bar kept moving. Not yet checked with a real Music Assistant speaker.
- Help > About is half as tall again, and its first page now links to the releases, the changelog, the wiki (with the quick tour and the script cookbook), the install and test guide, bug reports, known issues and Discussions, plus buttons for What's new, Keyboard shortcuts and Report a problem.
- Wallpapers: put a picture, a video or a live scene behind the whole window (View > Wallpaper). Panes and bars turn to glass, and a readability guard keeps the text easy to read. Ctrl+Alt+B shows or hides it, Ctrl+Alt+Shift+B steps through Flat, Glass and Focus.
- A pack of 12 built-in wallpapers, all drawn in code, including The Long Walk, which follows your local time of day, and two quiet live scenes that take your theme's colours (and hold still when your system asks for less motion). Help > About shows them off, with a button to choose one, and links the free 4K wallpaper pack The Long Walk (24 pictures) on GitHub.
- You can install rCommander as an app in Chrome or Edge (Help > Install rCommander as an app...): it gets its own window and a Start menu or launcher icon. Browsers allow this only on http://localhost, so install it on each computer from that computer. Tried in Edge on Windows: it works. Chrome is still to be confirmed.
- When a machine is switched off, renaming, deleting or copying to it no longer just fails: rCommander holds the request, shows it in the task panel as waiting, checks the files when the machine is back and then does it, in the order you asked. You can cancel it while it waits. Not yet tried with two real machines.
- Opening a file in its default app now brings the app to the front; Open with... is removed for now (Windows does not show its app chooser for rCommander's background agent). A file type with no app now says so instead of showing a Windows error.
- The top bar and the toolbars no longer wrap onto extra lines when the window gets narrow. They stay one line: labels turn into icons first, then the least important parts move into a » button at the end of the bar, whose menu lists them. Right-click any part to keep it always visible or always in the » menu (View > Toolbars > Show all items by room again undoes that).
- The index status no longer pushes the free-space text around: it now shows as a small badge next to the pane's machine button (nothing when all is well), with the details in its tooltip and the per-drive popover one click away.
- Opening a file of another machine in its app, or copying its path, now uses that machine's network shares first, also ones its rCommander does not list (such as Samba in a container) and drives you mapped to them, but only when the file there is the same; a copy is made only when no share reaches the file, and the message says which way it went and why.
- Folder looks: a folder can keep its own way of being shown (list mode, thumbnail size, sort, filter and column set). Open the folder, set it up the way you like, then View > Folder look > Save this folder's look... Name the look ("Photos") to give it to other folders too, choose this folder, its subfolders or a pattern such as `**/DCIM/**`, and mark each setting Initial (set when you arrive, your changes last until you leave) or Locked (always shown; changing it asks whether to change it for the folder or just for now). A chip in the pane header names the look; leaving the folder puts your own settings back. Settings > Files and lists > Folder looks lists them all.
- A folder without a look of its own shows a faint palette icon in the pane header, where the look's name appears once it has one. Click it to pick one of your saved looks for this folder, or to save how the folder is shown now. The chip of a folder that has a look offers the other looks too (Use another look).
- Editing a folder's look now starts from what the pane shows, so changes you made there are what gets saved; a value that differs from the saved one shows "saved: …" beside it (click it to keep the saved one). The button says Update when you change a saved look, and Save as new keeps the saved look and makes a new one from what you see.
- Thumbnail zoom: in the thumbnail grid a slider in the status bar sets the size from 64 to 512 px, and Ctrl+mouse wheel over the grid zooms too. S, M, L and XL are marks on the slider.
- The drive picker shows how full each drive is: a bar and "120 GB free of 1 TB" under every drive, red when less than a tenth is free.
- The drive button lists only drives now, and the machine button only machines. A long list of machines no longer has to be scrolled past to reach the disks. Many machines also start as a short list (this machine, the one shown and the ones online) with "Show all" below; typing a name finds any of them.
- A pane header with more machines than fit folds them into the machine button, so the drive button, favourites star, path and filter stay in view. Only ever tried with made-up machines in the browser: the fleet has been tested on two real machines.
- Settings ▸ Connections and Settings ▸ Storage name this machine in their machine list again; it showed as a blank box.

- [x] mjölk
- [ ] pepparkakor (2 packs, the THIN ones)
- [ ] snow?? check forecast. a lot
- [x] glögg
- [ ] tree, small, lights in every colour. one light per room
- [ ] ribbon red + green + gold
- [ ] say god jul to the neighbour (say it twice if he doesnt hear)
- [ ] sjutton... something. forgot what
- [ ] batteries for the star
- [ ] tomte??

## 0.1.6

*The small one, as promised.* 0.1.5 swore the next release would be smaller, and for once it kept its word. Most of this is what you found while living with 0.1.5: an update button that trusted week-old news, a status dot that sulked about folders Windows locks for everyone, a Copy path that forgot other machines speak SMB. Each fix came with a test that fails if it comes back, and a night of chasing tests that only failed when the computer was busy turned up one real bug as a bonus (the Music Assistant one, last line).

### Machines and updates

- Update all in Help > About > Machines now asks every machine to check for a new release first, so a machine with an old cached check is no longer skipped. Each machine shows when it was last checked and has a "Check now" button, and a machine that was not checked or could not be reached is listed as unknown, never as up to date.
- Help > About > Machines now has a Roll back button on each machine that can return to its previous version (it asks first), and a machine that cannot be updated with one click shows why and the command to run by hand.
- Right-click a machine > Properties now opens Help > About > Machines on that machine's card (version, channel, update, colour, reachability and why it is not online), instead of a short pop-up note.
- The tray's Jobs menu now also lists the jobs running on your other machines, under each machine's name; one that needs an answer turns the tray icon to "needs you", and a machine whose jobs could not be read says so instead of showing nothing. Clicking a job opens it on that machine.

### Files, folders and opening

- Opening the same unchanged file from another machine (or from inside an archive) again now reuses the copy already on this computer instead of downloading it every time; a copy you edited is never reused or overwritten.
- Open with... now asks Windows Explorer for its own "Open with" chooser instead of the old rundll32 call, which showed nothing on Windows 11 build 26100; this is changed in code and still waits for a check on a real machine. The agent log now says "Requested" for it, not "Opened".
- Tools > Opened copies now shows how many copies there are and how much space they take, and has "Remove all unchanged" to clear every copy you have not edited (copies you edited, or that an app still has open, stay). "Remove all, losing changes" removes edited copies too, after one confirmation. Settings > Storage has an "Opened copies" row whose Clean does the same unchanged-only clear.
- Settings > Machine > Sharing now has "SMB shares of this machine": list the shares your file server really serves (name, the folder it serves, read-only) when rCommander cannot find them itself, for example Samba running in Docker. rCommander does not create the share; it must already exist in Samba. Other machines then open a file from here in place instead of copying the whole file first.
- Copy full path and Copy folder path on a file that lives on another machine now give its network (UNC) path, such as a path starting with two backslashes and the machine name, when that machine shares the folder over SMB and answers; otherwise you still get the machine's own path.
- Hover a folder's size in a file list (or its tile) and it now says where the number comes from and how old it is, for example "From the index, as of 14:03 (3 min ago)"; it says so plainly when the index is still building, and warns when the drive has no live updates and was last re-checked a while ago.
- The index status dot no longer stays blue because of folders Windows keeps closed to everyone (such as CSC or System Volume Information), and turning the index off and on no longer hides a real "partial" warning.

### Dialogs

- Dialogs (About and the other pop-up windows) are about 50 % bigger, never larger than the window, and you can resize them: drag the grip in the bottom-right corner or press Alt+arrow keys (Shift = bigger steps). The size is remembered per dialog. Windows that were already large (Settings, theme gallery, report) keep their size; narrow screens still use the full width.
- The copy and move dialog (and Add to transfer) show each machine's colour mark beside the source and the target, dimmed when that machine is not online.
- Multi-rename: the preview columns can be dragged wider or narrower (double-click fits), names stay on one line with the full text on hover, Old name shows the name only, there is a "changed only" filter, and the dialog is wider.

### Speakers

- When Music Assistant refuses the token (or needs a newer rCommander), the speaker picker and Settings now keep saying so, with the time it was first refused, while rCommander retries; before, the reason flipped to "not reachable" between retries.

## 0.1.5

*The story of 0.1.5, or how a short wish list became the biggest release yet.* The list really was short: open a file in its own app, stop calling a machine "online" when it is not answering, keep a log. Then the file manager did what file managers do and started organising. Opening a file meant knowing which machine you sit at. Telling the truth meant every chip, banner and tray icon had to stop saying "online" out of politeness. A log needs somewhere to live, which means knowing how much room everything else takes, which means a Storage page, which means a budget, which means... you can see where this went. Each idea was small. Together they were not.

*Why so many fixes?* Every piece was checked by a reviewer whose only job was to be unimpressed, and it earned its keep. Before any of this reached you it caught a report that could have kept a machine name it was meant to mask (an apostrophe was enough to hide it from the masker), a storage clean-up that could have made running copies trip over a locked database, and move-your-data-folder commands that were ready to start copying before the agent had finished putting its pen down. All fixed, each with a test that fails if it comes back. The list below is long because it is honest, which is rather the theme of this release. 0.1.6 promises to be smaller. It said that last time too.

### New

- A task's console and failure details now survive an agent restart. A failed task keeps them for 90 days (finished ones for 30), shows the error that stopped it, and its log export includes the console, the error and a timeline.
- rCommander keeps a log of what it does, in the data folder, with old files removed automatically (Settings > Machine > Logs for the size and age limits). The tray menu and Help have Open logs folder.
- Help > Report a problem... (and Report this... on a failed task) builds a diagnostics zip you read in full first, with paths, machine names and addresses masked as far as it can (masking is best effort, so check the preview) and passwords and keys always removed. Nothing is sent: you save the zip and post it yourself in a prefilled GitHub issue.
- If rCommander stopped unexpectedly last time, it now says so and offers to report it.
- Settings > Storage (also Tools > Storage...) shows every byte rCommander uses, what each part is for, and what clearing it does before you click. Caches can be cleared safely, history can be trimmed by age, your own data is never touched. An optional size budget clears the least useful parts by itself and lists what it did. A guided Move... shows the commands for putting the data on another disk.
- Open any file in the app your computer uses for it: Shift+Enter, File ▸ Open with default app, or Open with… on Windows (on Windows 11 build 26100 Open with… currently shows no chooser). Files from your other machines open as a copy you can copy back.
- Enter on a file the viewer cannot show now opens it in its app when you sit at that machine, instead of downloading it. On any other device, Enter, o and a double-click still download it; F3 and v still open the viewer.
- Every panel can now go anywhere: drag the inspector, tasks, undo history, script console, playback or any side view by its header or tab to the left, right, top or bottom, into another panel as a tab, out as a floating window, or into a pane as a tab. A highlight shows where it will land.
- Each side holds several panels as tabs or stacked one above the other, and every side, every split between panels and every floating window can be resized by dragging, with the arrow keys, or reset with a double-click.
- Panels and whole sides collapse to labelled strips, tall at the left and right, wide at the top and bottom; the task strip shows running jobs and their progress, and a click on a collapsed task strip opens it again.
- View ▸ Panels shows or hides each panel and moves the focused one; Move panel to… does it from the keyboard, and F6 steps through the open panels (not in the Total Commander, Far, Midnight Commander and Explorer key layouts, where F6 keeps its own job).
- Right-click a panel's tab (also when it sits as a pane tab) for its placement menu: move, float, collapse, hide.
- Personalities remember where the panels sit, so a saved personality brings its layout back (floating windows are not saved).
- Applying a personality replaces the whole panel layout: the built-in ones that do not place panels hide the side bar, the bottom panel and the task panel; View ▸ Panels brings any of them back.
- Your current side bar, bottom panel, inspector and task panel placements carry over on the first start.
- Each pane group has buttons for the list modes (details, thumbnails, grid, Miller, tree, disk usage) next to the split buttons; in a narrow tab bar they fold into one button with a menu.
- Maximising a pane keeps the other panes as tall bars showing their machine, folder, free space, items, whether they are the copy target and any copy running into them; drop files on a bar, expand it to bring the layout back.
- Folders show their size from the index in the file list, when sorting by size, in the status line and in copy, move and delete confirmations (sizes are estimates, shown with a tilde; nothing is shown when the index is off or for network and archive folders).
- Importing a VS Code theme now explains in plain words what it gave, and a Colours tab lets you pick any colour from the theme's palette or your own; your choices stay when the theme is updated from the gallery. Exporting a theme writes your choices into the file.
- Every machine now has its own colour, and it is the same colour on every machine you use: a small mark beside the machine's name in pane headers, the machine picker, tabs, the folder tree, tasks and Help > About, plus a thin stripe along the top of each pane. Settings > Appearance (or View > Machine colours) chooses marks and stripe, marks only, or off. The name is always shown beside the mark.
- Change colours... (right-click a machine) lets you pick another colour for any machine; if another machine already has it you can swap the two.
- One machine can be the flagship (Help > About > Machines, or Settings > Machine): the others follow its lead when they must agree, and carry on without it when it is offline. Hand the flag to another machine or clear it at any time. If two machines were apart and each got a flag, the newer choice keeps it and the other one is told once.
- Forget machine (Help > About > Machines) removes a machine that is offline and no longer wanted; if it is still running it simply takes a colour again.
- Machines still on 0.1.4 or older keep working and are given a colour by the fleet; they show it themselves once updated.

### Honest status fixes

- A machine that only shows up on the network but does not answer now says "unreachable" with the reason (refuses connections, does not answer, rejects this machine's key) instead of "online", and offline machines say when they were last seen.
- A banner at the top says when the rCommander agent on this computer stops answering, since when, and every other machine shows as "unknown" (amber, its mark dimmed) until it answers again.
- A folder says "live" only while changes really show up; otherwise it says when it was read and why it is not watched. Drives without live updates are no longer green and say when they were last re-checked.
- Searching a drive without live updates says the answer comes from the index and when it was last re-checked, and offers to search the disk instead.
- A job whose machine stops answering says "no contact with the machine since ..." and leaves the combined speed and time left, instead of looking stuck at its last numbers. The tray menu opens a job in the web page.
- Settings > Connections shows when the reach check ran and runs it again by itself after ten minutes.
- Music Assistant is noticed as gone within about 40 seconds when its server disappears, instead of staying "connected".
- The tray's Restart agent is now offered whenever the agent can restart itself, also when it was started by the setup scripts; it is greyed out with the reason otherwise.
- The tray icon, tooltip and menu show the real state: machines, jobs, drives without live updates and updates, each with its age, a red icon when the agent does not answer, amber for an unreachable machine or a drive without live updates, and "Status details unavailable" when an older agent cannot tell.

### UX fixes

- The inspector no longer shows a file's owner as an attribute; the owner has its own row.
- Column headers in the disk usage view, the duplicates list and the sync view look and work like the file list's: click anywhere on a header to sort, click again to reverse (the sync view's headers are for looks only, and the duplicates list's Machine column is not sortable).
- Settings: each section has its own icon and colour, bigger headings, and the list on the left follows as you scroll.
- The disk usage view and the folder tree now drag, drop, mark ranges and open files like the details list; Miller's side columns drag, take drops and open files too (their right-click menu acts on that row).
- In Miller columns the preview column is the inspector itself; text previews use all the height left, with the file's properties below. A Miller pane you are not working in shows the file's name, size and date.
- The inspector and the task panel share one header with the same buttons in the same order (folded into a Placement menu when narrow); the inspector can dock at the top too.

### Index and setup fixes

- The index status popup is calmer: drives that lost live updates for the same reason share one short line with a "How to fix" button (the fix, a copyable command and the numbers appear only when you open it), and the popup scrolls instead of growing past the window. Container storage mounts on Linux are no longer listed as drives, and system mounts such as /boot/efi are no longer indexed by default (list them under Index:Volumes to keep them); a skipped drive shows under "Not connected" until you forget it.
- A setup update dry run now names the same old version folder that the real update removes.

### Security

- The agents exchange the list of colours (and the flagship) with each other, using the shared key, on your home network only; nothing goes to the internet. The key is sent to every agent that announces itself on your home network, so keep LAN mode to networks you trust.

## 0.1.4

- The VS Code look's left side bar is wider by default and you can drag its right edge to resize it (arrow keys when the edge is focused, double-click to reset); the width is remembered.
- Built-in toolbar templates such as the Total Commander button bar now follow the look (personality) you switch to: they hide unless the look asks for them. Your own toolbars keep whatever state you gave them.
- The folder tree now shows a drive's free space (hover a drive) and keeps it current: read again after copy, move or delete, on Refresh, and with the 30-second drive check.
- A drive the index cannot follow live (on Linux usually because the inotify watch limit is too low for a big disk) now gets a clear notice in the index status popover and in Settings ▸ Connections: why, what it costs, and the exact command that fixes it, with a Copy button.
- Such a drive is no longer walked almost nonstop: the next re-check waits at least 15 minutes, or four times as long as the last walk took (at most once a day by default). Restarting rCommander no longer starts such a walk at once when the drive was walked recently.
- Free space on a drive now follows the disk: it is read again after every copy, move or delete, on Refresh, and every 30 seconds or so. Before, it stayed as it was when the page loaded.
- Updates: when a newer release is out, a chip in the top bar shows it; click it to read what is new and update with one click (Help > Check for updates...). Help > What's new shows the notes of the version you run, and after an update you see its notes once.
- Help > About > System lists every machine's version and channel, marks machines that run an older or newer version than this one, and offers Update all: the other machines one at a time, each until it is back on the new version, then this one. The task panel follows each update through its restart, and the page reloads itself once this machine runs the new version.
- Tray: shows "Update to x.y.z..." in its menu and pops up one notification per new release; a tray started by an update waits up to 5 seconds for the old one to exit instead of quitting.
- Linux setup: `setup.sh install` and `update` no longer end with an error after a successful start when LAN mode is off.

## 0.1.3

- Setup's `update`, `status` and `uninstall` now find your existing install and reuse its folder, data folder and port, so you no longer repeat `-InstallDir` or `-DataDir`; they first print where each value came from.

## 0.1.2

- An agent started from the tray now listens on the network in LAN mode; before, the tray pinned it to this machine, so copies from other machines could not connect. Settings ▸ Connections now says so when that happens.
- A narrow folder tree now keeps names readable and the expand arrows clickable: it hides folder sizes first, then tightens the indent of deep folders instead of pushing the names out.
- While the index reads a drive, the status shows how far it is and about how long is left.
- The machine and drive list in a narrow pane opens again; before, clicking its button seemed to do nothing.
- The pane header shows one drive button for the current drive instead of a row of drives that was cut off with many drives.
- The machine and drive list can be filtered by typing, groups drives by kind (fixed, removable, network, optical, shares) and marks the current one.
- On Linux, system mounts (bind mounts, /boot, container and desktop helper mounts) are folded behind "Show N system mounts"; View ▸ Show system mounts in drive lists shows them, also in the folder tree.
- Linux drives show their volume label, and every drive its file system (ntfs, ext4, btrfs …) in the drive list.

## 0.1.1

- MKV, AVI, WMV, FLV, MPG, M2TS and other video files open in the video player instead of as text.
- VS Code themes such as Tokyo Night and Nord install again from the theme gallery.

## 0.1.0

The first release. Everything in it:

**All your computers**
- One agent per computer (Windows and Linux); each one shows the others' drives in its panes.
- LAN mode with one shared key for all your computers; computers find each other on the home network.
- Direct copies between computers, verified, resumed after a network drop or a restart of either side.
- Network shares (`\\server\share`): served by the rCommander on that server when it runs one, else opened directly.
- Browser sign-in for you (owner) and guests; guests see only the folders you share, read-only.
- Devices list: see every signed-in browser and revoke one at once.
- Sessions: every browser tab shows the same panes; named sessions, view-only, take over, kick a client.
- Tray icon (Windows): open, restart, stop, sessions and job progress.

**Browsing**
- Panes you split and tab freely, splitter snapping, maximise, tab overflow, layout templates and workspaces.
- Views: details with designable columns and column sets, thumbnails, folder tree, Miller columns, disk usage.
- Sorting by any column with a second sort key; media columns (duration, artist, album, taken).
- Bookmarks, back/forward from memory, instant re-open of recent folders.
- Git status of repositories: branch, ahead/behind, changed files marked.
- Inspector panel: details, previews, photo, music, video and e-book information, folder sizes.
- Context menus, drag and drop, uploads from the desktop, mouse-only use of everything.

**Search and index**
- Instant search across every drive from an index that follows changes as they happen.
- Lists shown from the index at once, then checked against the disk.
- Indexing can be paused, limited per drive, kept low priority, paused on battery.

**Working with files**
- Copy, move, rename, delete to the recycle bin, new folder and file, multi-rename with tokens and presets.
- Undo and redo with history for nearly everything.
- Conflict questions (skip, overwrite, rename, newer), copy filters, retries for files in use, saved copy jobs.
- Task panel: per-disk queues, pause, resume, reorder, add files to a running copy, speed graph, log export.
- Synchronise two folders, also on two computers, with filters and undo.
- Checksum files: verify and create (MD5, SHA, CRC32, XXH128).
- Folder watches that run a script when files arrive.

**Archives**
- Zip, 7z, tar and rar open like folders; nested archives too.
- Copy, rename and delete inside zip, tar and 7z archives (rewritten safely, undoable).
- Compress and extract, with protection against harmful archives.

**Viewing**
- Viewer with Rendered, Text and Hex modes; code highlighted like on GitHub.
- Markdown and HTML rendered safely; images, PDF, audio.
- Video: formats browsers cannot play are converted on the fly, on the graphics card when possible.
- E-book reader (EPUB, MOBI, AZW3, FB2) that remembers your page.

**Disk usage**
- Size tree, treemap, sunburst, icicle, pie and bar charts; top files, file types, ages, empty folders.
- Exact scans, snapshots over time, comparisons, duplicate finder with safe clean-up.

**Media and tools**
- Play music to this computer's speakers or to Music Assistant speakers.
- Convert video, audio and images.
- Tools view: finds ffmpeg, 7-Zip, mpv and others; installs and updates them from GitHub, verified.

**Make it yours**
- 13 personalities: Total Commander, Midnight Commander, Far, yazi, ranger, nnn, lf, vifm, Explorer, Directory Opus, VS Code and more.
- Every key can be changed; F-key bar, command line, own toolbars and the Total Commander button bar.
- Themes, including VS Code themes from the Open VSX gallery; three densities.
- JavaScript scripts with a built-in library (dated backups, photos by date, flatten, dedupe and more).

**Setup**
- Settings view for you and per computer, and a Connections page that finds and fixes missing setup.
- Install, update, roll back and uninstall scripts for Windows and Linux.
