# PC Tuned

<img src="images/pc-tuned-robot.png" width="110" align="right" alt="PC Tuned">

Keep your PC in tune.

PC Tuned is a free Windows app that checks, cleans and speeds up a PC with one click. It's careful with your files, every setting it changes can be put back, and it works completely offline. I designed and wrote it myself.

**Download:** [PC-Tuned-Setup.zip](download/PC-Tuned-Setup.zip)
Version 7.2 for Windows 10 and 11, about 2 MB.

## What it does
- **BOOST MY PC:** One click cleans old leftovers that are safe to remove, runs SSD TRIM, refreshes the network cache and checks the PC again. Then it shows you what changed.
- **Health score and tips:** Free space, memory, updates, startup load and battery, explained in plain words.
- **Cleaner:** Three groups. *Safe to clean* is old temporary files, old error reports, old update downloads and small preview pictures. *Your choice* is the browser cache, the graphics cache and a deep clean, and these are off until you tick them. *Look for yourself* only shows the Recycle Bin, Downloads and big files. You can open the exact list of files before you clean, and see what was deleted afterwards.
- **Startup apps:** Simple on and off switches. The ones that are safe to turn off are clearly marked.
- **Memory and power:** The apps using the most memory, with honest advice for each one. It also has Power Mode and a read-only view of virtual memory.
- **Your drives:** One short line per drive with a free space bar, and C: is always first. A USB stick shows up as soon as you plug it in and can be ejected safely. You can also stop Windows from opening its own window every time you plug one in.
- **USB format:** FAT32 for copiers and TVs, exFAT for big files and Mac, NTFS for backups. If the drive has files on it, you have to type its letter first.
- **Health check:** Defender, Firewall, BitLocker, recovery, backups, SSD and battery, plus the repair tools built into Windows (DISM and SFC).
- **Big files, undo and history:** See what takes up space, put any setting back, and see everything the app did, day by day.

It also has light and dark modes, eight color themes, and you can pause or stop any long task.

## Screenshots
<p>
<img src="screenshots/1-home.png" width="420" alt="Home">
<img src="screenshots/2-cleaner.png" width="420" alt="Cleaner, what is safe to clean">
<img src="screenshots/2-cleaner-choice.png" width="420" alt="Cleaner, your choice and look for yourself">
<img src="screenshots/3-memory.png" width="420" alt="Memory and power">
<img src="screenshots/4-usb-format.png" width="420" alt="USB format">
<img src="screenshots/5-health-check.png" width="420" alt="Health check">
</p>

## Safety
In temporary folders, PC Tuned keeps anything from the last 7 days, anything that is open, and anything that holds a document, photo, video, song or archive. If it isn't sure about a file, it keeps it. It never empties the Recycle Bin.

It never touches personal files, browser passwords or cookies, Windows backups, BitLocker, Defender, Firewall or Windows Update settings. It never turns off the page file and never defragments an SSD. It runs only when you open it and sends nothing anywhere.

## How to install
1. Download [PC-Tuned-Setup.zip](download/PC-Tuned-Setup.zip) and open it.
2. Run **Install PC Tuned** and click **Yes** once.
3. PC Tuned opens and its icon appears on the Desktop and in the Start menu, with the version in its name (for example **PC Tuned v7.2**). From then on it opens without asking for permission.

The installer isn't code-signed yet, so the first time Windows may say "Windows protected your PC". If it does, click **More info** and then **Run anyway**.

## The Tuned family
- **[PC Tuned](https://github.com/alirezarajabi-dev/pc-tuned)** keeps your PC in tune.
- **[Disk Tuned](https://github.com/alirezarajabi-dev/disk-tuned)** shows what's filling your disk.
- **[Net Tuned](https://github.com/alirezarajabi-dev/net-tuned)** finds out what's wrong with your internet.
- **[Print Tuned](https://alirezarajabi.com/print-tuned/)** gets your printer working again.
- **[Note Tuned](https://github.com/alirezarajabi-dev/note-tuned)** keeps your notes one touch away.
- **[Type Tuned](https://alirezarajabi.com/type-tuned/)** fixes text typed in the wrong keyboard language.

## What's new in 7.2
- Cleaning is much more careful. Recent files, open files and anything that looks personal stay where they are.
- BOOST only cleans the safe group. The browser cache and the other choices are now up to you.
- The Recycle Bin is only shown, never emptied.
- You can see the exact files before cleaning, and a list of what was deleted after it.
- The report only says the SSD was optimized when Windows really did it.

If you have an older version, install this one over it. Your settings and history stay.

## Source code
This repository only shows the app. The source code is private and isn't published here.

<img src="images/ar-logo.png" width="44" alt="AR"> Made by **Alireza Rajabi** (support@bizkonic.com)

Copyright 2026 Alireza Rajabi. All rights reserved.
