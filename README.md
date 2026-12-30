<div align="center">

# rCommander

### Every file on every computer you own. One window. Instantly.

**The file manager for people with more than one computer.**
Install it on your desktop, your laptop and your home server,
and each one opens the others' drives as if they were plugged in right here,
from any browser in the house, even on your phone.

[**Download**](../../releases/latest) · [What's new](CHANGELOG.md) · [Install guide](docs/install-and-test-guide.md) · [Report a bug](../../issues/new/choose) · [Help us test](https://github.com/rsunde/rCommander/wiki/Call-to-Arms) · [**Free wallpapers**](#bonus-the-long-walk)

&nbsp;

![Photos on studio-pc next to the backups on home-server, a 5.7 GB copy between them running at 340 MB/s](docs/images/two-machines-copy.png)

*Like those mountains? They are yours: [24 of them in 4K, free, with the story of the hike](#bonus-the-long-walk).*

</div>

&nbsp;

### Welcome to the family

rCommander is a family project, not a product. It is made by a very small team, one release at a time, and it has a
memory. Releases come with a story in their notes, and the stories carry on: in the wiki, in the help, in the
issues, from one version to the next. A joke in one release is answered in the next. A promise in the notes gets
checked in the one after.

So look around. All of it is part of the same house:

- [**Releases**](../../releases): every version and its notes. Read them in order; the stories build.
- [**What's new**](CHANGELOG.md): the same stories in one long scroll.
- [**The wiki**](https://github.com/rsunde/rCommander/wiki): the long version: a five-minute tour, how it all fits
  together, scripts, a glossary, and the bonus stories ([The Long Walk](https://github.com/rsunde/rCommander/wiki/The-Long-Walk),
  [The Long Roll Call](https://github.com/rsunde/rCommander/wiki/The-Long-Roll-Call)).
- [**Call to Arms**](https://github.com/rsunde/rCommander/wiki/Call-to-Arms): what we cannot test ourselves, the
  testers who did, and their badges.
- [**Issues**](../../issues): bug reports, ideas and test reports, all public. Good ones end up in the release notes,
  with your name if you want it.
- [**Discussions**](../../discussions): questions, opinions, and an argument about the name that runs until New Year
  2028.
- **rCommander itself**: Help ▸ About, Help ▸ What's new, and the occasional thing nobody wrote down.

Pull up a chair.

&nbsp;

---

&nbsp;

### All your machines, one file manager

Windows and Linux side by side, in the same panes.
Copy a folder from the laptop to the server with a keypress: the computers talk to each other directly,
your browser is not in the middle, and a copy that loses the network **picks up where it stopped**,
even after a restart.
Phones, tablets and e-readers you plug in show up as drives too (tried with one e-reader so far).

### Search that does not make you wait

rCommander keeps an index of your drives and keeps it current as files change.
Type a name and the results are there while you are still typing, across the whole machine.
Or across **every machine at once**: one box, each hit in its machine's colour, and the results behave like
any folder (new, not yet tried on real machines).
It can even look **inside** files on every machine, with the matching line shown beside each hit,
and an Advanced form builds the search for you: name, type, size, date, folder and which machines.

![19 hits across the whole machine in 28 ms, with the photo preview beside them](docs/images/instant-search.png)

### Your keys, your way

Grew up on **Total Commander**? **Midnight Commander**? **Far**? Live in **yazi**, **ranger**, **nnn**, **lf**,
**vifm**? Prefer **Explorer**, **Directory Opus** or **VS Code**?
Pick a personality and rCommander takes on its keys, panes and look, right down to its colours.
Or **design your own**: keys, bars, toolbars, theme and pane layout, with the whole window changing live as you go.
Out of the box rCommander uses the keys of a Windows file manager: F5 copies, Shift with the arrows selects.
Build your own menus of any command or script, too.
And everything also works with the mouse alone.
**Favourites** like Total Commander's hotlist, in groups, one star or Ctrl+D away.
And a folder can keep its **own look**: the photos as big thumbnails, newest first, the downloads as a plain list.

![The Midnight Commander personality: blue panels, function-key bar, command line](docs/images/midnight-commander.png)

### Undo. Really.

Deleted the wrong folder? Moved a thousand photos into the wrong place? Renamed a whole album badly?
**Ctrl+Z.** Copies, moves, renames, deletes to the recycle bin, unpacked archives, whole scripts:
one step back, even when the files were on another computer.

### Opens everything

Videos that browsers refuse (MKV, HEVC, 10-bit, surround sound) play anyway,
converted on the fly, on the graphics card when there is one.
E-books that remember your page. Word documents as real pages, with their margins, headers and footnotes;
LibreOffice and RTF formatted on a white page. Markdown and HTML rendered, code highlighted the way GitHub does it,
PDFs, photos with their camera details, music with its tags.
Comic books (CBZ, CBR, CB7, CBT) and DjVu get a page reader, one page or two side by side.
Videos let you pick the subtitles and the audio track, and one your browser cannot play is offered to mpv or VLC.
How the viewer learnt all that: [The Long Read](https://github.com/rsunde/rCommander/wiki/The-Long-Read).
Zip, 7z, tar and rar open like folders, and you can copy files **into** a zip as if it were one.
Edit a file from inside an archive or from another computer, and **Copy back** puts your changes where it came from.

![An HEVC video playing in the browser, transcoded on the fly on the graphics card](docs/images/video-transcoding.png)

![A project README rendered with its table and highlighted code](docs/images/markdown-viewer.png)

### Music you can see

Play a song in the viewer and a **music visualizer** draws it live from the sound.
Eleven styles, from a ring of glowing blocks and a soft glow wave to an old hi-fi receiver and LCD screens in blue,
amber and green. Put it **above the player**, or **behind everything** and turn, zoom and move it where you like.
The round styles and the fine bars give the left and right channels a half each, so a sound panned to one side
shows on that side. It fades into whatever theme you use, dark or light, and holds still when your system asks
for less motion. Music sent to speakers in another room has no visual yet.

![The Halo visualizer: a ring of glowing blocks above the player, the controls to pick a style and where it sits](docs/images/visualizer-halo.png)

![The amber LCD screen visualizer behind everything, tilted and zoomed, with sliders for X, Y, angle and zoom](docs/images/visualizer-behind-everything.png)

![The Receiver visualizer on a light theme: green, olive and orange level bars on a pale page](docs/images/visualizer-light-theme.png)

![The Glow wave visualizer: a bright cyan and violet wave of light above the player](docs/images/visualizer-glow-wave.png)

### Work that does not get in your way

Big copies queue per disk, so two copies never fight over the same drive.
Pause one, reorder them, add more files to a copy that is already running.
Close the browser, restart the computer: the work carries on and finishes.

### See where your space went

Treemaps, sunbursts and bar charts of any folder, in seconds. Ask whose files they are, and see the space per user (on Linux not tried yet).
Folders show a size even where there is no index, counted from what you have opened.
Find duplicates and clear them out safely. Take snapshots and see which folder grew since last month,
or compare a folder with its copy on another machine.

![58 GB as a sunburst, with the space by file type beside it](docs/images/disk-usage.png)

### And all the things a power user reaches for

Synchronise two folders, even on two computers. Multi-rename with counters, dates and photo details.
Create and verify checksum files. Convert videos, audio and images. Watch a folder and run a script
when files arrive. Play music to the speakers in any room. Install VS Code themes with one click.
Write your own commands in JavaScript.
See and change who may read and write a file or folder, on any of your computers, with a preview first and Undo after (the Linux side is not tried yet).
Mount the partitions and USB sticks that sit unmounted (Linux), eject USB drives (Windows), and see the hidden partitions
(not yet tried on real hardware). Copy in rCommander and paste in Dolphin, Nautilus or Explorer, and the other way round (tried on Linux so far).
Open with… lists your desktop's apps for a file on Linux.

### Yours. Only yours.

rCommander runs on your own computers. No cloud, no account, no subscription, nothing about your files
leaves your home. Friends and family can get a guest password that shows only the folders you share,
read-only.

&nbsp;

## How it fits together

**The agent** is a small headless service, one per computer, on Windows and Linux. It does all the work:
browses, indexes, searches, copies, runs the jobs and keeps the undo history. It also serves the web UI.
Until you turn on LAN mode it listens only on the computer itself.

**The web UI** is what you see: a browser app the agent serves at `http://localhost:8223`.
Close the tab and the work carries on in the agent.

**The tray** (Windows) is the icon by the clock. It starts and watches the agent, shows its status and
jobs that need you, and opens the UI. Tray plus the agent it looks after: we call that pair the *traygent*.

![One computer: the browser and the tray talk to the agent on localhost, the agent reads and writes the disks](docs/images/how-one-machine.svg)

**A fleet** is simply more computers, each with its own agent. Turn on LAN mode and give every computer the
same shared key. The agents find each other with a small beacon on the home network, or you type their
addresses. Your browser still talks only to its own agent, which passes requests on to the others, so any
pane can show any computer. There is no central server and no cloud: switch one computer off and the rest
carry on. A guest signs in with the guest password and sees only the folders you share, read-only.

**An honest note:** so far rCommander has been tested with two computers, a Windows PC and a Linux server.
Three, ten or twenty should work the same way, but nobody has tried that yet. If you run more, please
[tell us how it goes](https://github.com/rsunde/rCommander/issues/new?template=test_report.yml): the
[Call to Arms](https://github.com/rsunde/rCommander/wiki/Call-to-Arms) lists everything we cannot test ourselves.

![Several computers: the browser talks to the desktop's agent, which relays to the laptop and the home server with the shared key; the agents find each other by a beacon on the home network; a guest reaches shared folders read-only](docs/images/how-fleet.svg)

**A copy between computers** runs on the receiving agent. It asks the sending agent which files there are,
then pulls them straight from it: the data never passes through your browser. Every file is checked on
both ends, gets its real name only when complete, and a copy cut off by the network or a restart picks up
where it stopped.

![A copy: the receiving agent asks the sending agent for the file list, then pulls the data agent to agent](docs/images/how-copy.svg)

&nbsp;

> **rCommander is young.** Version 0.1 is out for its first testers: expect rough edges, and please
> [tell us](../../issues/new/choose) what you find.

&nbsp;

---

This repository holds the **downloads, help and bug reports**. The source code is not public.

&nbsp;

## Download

Go to [**Releases**](../../releases/latest) and download two files into one folder:

- `rCommander-<version>.zip`
- `SHA256SUMS`
- Windows only: `rCommander-Setup.exe`, the setup program

The same zip works on Windows and Linux. Linux and macOS users don't need a setup program at the moment:
on Linux `setup.sh` in the zip does the install with one command, and macOS is not supported yet.

&nbsp;

## Install

**Windows 10 / 11, the easy way:** download `rCommander-Setup.exe` and `rCommander-<version>.zip` from the
[latest release](../../releases/latest) into one folder and double-click the exe. It shows every step before it
changes anything, is meant to install without a console window, and then helps you connect your other computers.
Windows will probably say "Windows protected your PC" (expected for a new, unsigned program): choose **More info**, then **Run anyway**.
With Smart App Control turned on, Windows blocks rCommander outright and offers no Run anyway: it only lets
signed programs through, and rCommander is not signed.
The setup program is new, so it is worth testing a bit, but it should work fine (tried on one Windows 11 PC: dry runs and a real repair). Tell us if anything looks wrong.

**Windows by hand:** unzip, open PowerShell **as administrator** in the unzipped folder, and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1 install -Lan
```

**Linux** (no setup program needed): unzip, open a terminal in that folder, and run:

```bash
bash setup.sh install --lan
```

Then open <http://localhost:8223> in your browser.

Leave out `-Lan` / `--lan` if you only want to use rCommander on this one computer.
What it changes, and everything else step by step, is in the
[**install and test guide**](docs/install-and-test-guide.md).

The installer needs the .NET 11 runtime (ASP.NET Core 11 or later) and offers to install it when it is missing.
In LAN mode the Linux setup also offers to open the two firewall ports rCommander needs, and asks first.

&nbsp;

## Update and uninstall

Update: on Windows run `rCommander-Setup.exe` again with the newer zip next to it, or download the newer zip, unzip it, and run its `setup.ps1 update` (Linux: `setup.sh update`).
Your settings, favourites and index are kept.

Uninstall: on Windows use Installed apps (or run `rCommander-Setup.exe` again), or run `setup.ps1 uninstall` from the installed program folder (Linux: `setup.sh uninstall`).
Uninstalling never removes your settings, favourites, folder looks, themes, scripts and layouts: they stay in the data folder, and the next install picks them up again. Only **Also delete my data** in the setup program, or `-Purge` / `--purge`, deletes them, and it asks first.

Details: [install and test guide](docs/install-and-test-guide.md), Parts 4 and 5.

&nbsp;

## Bonus: The Long Walk

The landscapes in the screenshots above, as a pack of 24 wallpapers in 4K, with the story of the
seven-week hike it took to find them.
[**Download the wallpapers (zip, 21 MB)**](https://github.com/rsunde/rCommander/releases/download/wallpapers-1/rCommander-Wallpapers.zip)
· [release page](../../releases/tag/wallpapers-1)

![All 24 wallpapers](docs/images/wallpapers.jpg)

&nbsp;

## Found a bug? Have an idea?

Open an [**issue**](../../issues/new/choose) and pick *Bug report* or *Idea*.

&nbsp;

## Privacy

rCommander runs on your own computers. It contacts the internet only to:

- check GitHub for new rCommander releases (once a day, and at most every 15 minutes when you open it),
  and download one when you press Update;
- check GitHub once a day for updates of the helper programs it manages (ffmpeg, mpv, 7-Zip…),
  and download them when you press Install;
- search and download themes from Open VSX when you open the theme gallery.

Nothing about your files is ever sent anywhere.
