# Shipshape

A free Mac app for getting files ready: converting, shrinking, editing,
cleaning and renaming photos, videos, audio, PDFs and Office files. It all
runs on your own Mac; your files are never uploaded anywhere.

## [⬇ Download Shipshape for Mac](https://github.com/shipshape-desktop/shipshape/releases/latest/download/Shipshape.dmg)

The link downloads the newest version straight away (about 160 MB). It needs a
Mac with an M1 chip or later. Then follow [Install it](#install-it).

- [What you need](#what-you-need)
- [Install it](#install-it)
- [Open it the first time](#open-it-the-first-time)
- [If macOS asks for permission](#if-macos-asks-for-permission)
- [Optional extras](#optional-extras)
- [Update it](#update-it)
- [Remove it](#remove-it)
- [If something goes wrong](#if-something-goes-wrong)
- [What's in it](#whats-in-it)

## What you need

- **A Mac with Apple Silicon** (M1 or later). It doesn't run on Intel Macs.
- **macOS 11 (Big Sur) or later.**
- About 1 GB of free space. Subtitles needs more, for the models it
  downloads when you ask it to.

To check, click the Apple menu  in the top left corner, then **About This
Mac**. Beside Chip it should say Apple M1, M2 or another M number. If it says
Processor and Intel, Shipshape won't run on that Mac.

You don't need Python, Homebrew or Terminal. Everything the main tools use is
inside the app.

## Install it

1. **[Download Shipshape.dmg](https://github.com/shipshape-desktop/shipshape/releases/latest/download/Shipshape.dmg)**.
   (On the [releases page](../../releases/latest) it's the file called
   Shipshape.dmg. The two "Source code" files there are added by GitHub and
   aren't the app.)
2. When it has downloaded, open your **Downloads** folder and double-click
   **Shipshape.dmg**. A window opens with Shipshape and an Applications folder in it.
3. **Drag Shipshape onto the Applications folder** in that window, and wait
   for the copy to finish.
4. Close the window. In Finder's sidebar, click the eject button ⏏ beside
   Shipshape. You can now put the .dmg in the Trash.

Don't open Shipshape from inside the .dmg window: drag it to Applications
first.

## Open it the first time

macOS stops Shipshape the first time, because it isn't from the App Store and
isn't signed with a paid Apple developer account. You allow it once. Only do
this with a copy downloaded from this page.

### macOS 15 (Sequoia) or later

1. Open your **Applications** folder and double-click **Shipshape**.
2. A message says it wasn't opened. Click **Done** (not Move to Trash).
3. Open **System Settings** (Apple menu  › System Settings) and click
   **Privacy & Security** in the sidebar.
4. Scroll down to **Security**. Beside the line saying Shipshape was blocked,
   click **Open Anyway**.
5. Click **Open Anyway** again if asked, and enter your Mac's password or use
   Touch ID.

The Open Anyway button is only there for about an hour after you try to open
the app. If you can't see it, double-click Shipshape again, then look again.

### macOS 14 (Sonoma) or earlier

1. Open your **Applications** folder.
2. Hold **Control** and click **Shipshape** (or right-click it), then choose
   **Open**.
3. Click **Open** in the message that comes up.

After that it opens with a double-click, like any app. To keep it in the
Dock, right-click its Dock icon while it's open, then Options › Keep in Dock.

## If macOS asks for permission

When you first use files in Documents, Downloads or on your Desktop, macOS
may ask whether **Shipshape** or **ShipshapeApp** may open that folder.
ShipshapeApp is the part inside the app that does the work. Click **Allow**.

If you clicked Don't Allow by mistake: System Settings › Privacy & Security ›
Files and Folders, find Shipshape or ShipshapeApp, turn the folder on, then quit
and reopen Shipshape.

## Optional extras

Shipshape works without these. Add one only if you want what it does.

| For | You need |
|---|---|
| Word to PDF, and PDF to Word | [LibreOffice](https://www.libreoffice.org/download/), free. Put it in Applications, then reopen Shipshape |
| Subtitles | A speech model, downloaded inside the Subtitles tool with its Download button |
| Subtitles in another language, with the **Fast** translator | Its download, about 630 MB, inside Subtitles |
| …with the **Better** translator | Its download, about 7.3 GB (2.5 GB on a Mac with under 16 GB of memory), and llama.cpp, below |
| …with the **Apple** translator | macOS 26 or later. Add the language in System Settings › General › Language & Region › Translation Languages |
| Smaller PNGs, RAR archives and a few others | The Dashboard's **Setup** list shows anything missing, what it's for and how to add it |

Some extras, such as llama.cpp, come from [Homebrew](https://brew.sh), a free
installer for Mac tools. Install Homebrew from its page, then open Terminal,
paste this line and press Return:

```
brew install llama.cpp
```

Then click **Check again** in Subtitles.

## Open 3D files with it

Right-click an STL or 3MF file and choose Open With › Shipshape. To make a
double-click do it, click the file, press ⌘I, choose Shipshape under **Open
with**, then **Change All**. Do it once for STL and once for 3MF.

## Update it

Updating from 1.2 or earlier? Save any open Canvas flow first: one that isn't
saved doesn't come across.

1. Quit Shipshape (⌘Q).
2. [Download the newest Shipshape.dmg](https://github.com/shipshape-desktop/shipshape/releases/latest/download/Shipshape.dmg)
   and open it.
3. Drag Shipshape onto Applications and choose **Replace**.
4. Open it. macOS may stop it once more, as it's a new copy:
   [allow it](#open-it-the-first-time) as before.

Your settings and History are kept. The version you have is in
Settings › About.

## Remove it

Quit Shipshape and drag it from Applications to the Trash. To remove its
settings, History and downloaded models too, open Finder, choose Go › Go to
Folder…, paste `~/Library/Application Support/Shipshape`, press Return, and
put that folder in the Trash. Keep it if you might install Shipshape again.

## If something goes wrong

- **"Shipshape can't be opened" or "Apple could not verify…":** that's the
  first-time warning. Follow [Open it the first time](#open-it-the-first-time).
- **There's no Open Anyway button:** double-click Shipshape, click Done, then
  look in Privacy & Security again straight away. On a work or school Mac,
  whoever manages it may have turned this off.
- **"Shipshape is damaged":** the download probably didn't finish. Put the
  app and the .dmg in the Trash and download it again from this page.
- **"You can't use this version of the application with this Mac":** the Mac
  has an Intel chip, or its macOS is too old. See
  [What you need](#what-you-need).
- **It says part of it is missing:** download it again and choose Replace.
- **It bounces in the Dock and closes:** in Finder, choose Go › Go to
  Folder… and paste `~/Library/Logs/Shipshape`. The file `desktop.log` says
  why.
- **Still stuck?** [Open an issue](../../issues) with your macOS version, your
  Mac's chip and what the message says.

## What's in it

| Tool | What it does |
|---|---|
| Dashboard | What you've done, and what's set up on your Mac |
| Autopilot | Pick a goal, such as For the web or To send, and one run does everything it needs |
| Canvas | Build a flow of your own from boxes |
| Convert | Change photos, video, audio, PDFs and documents from one format to another |
| Optimize | Make files smaller |
| Photo Editor | Crop, light, colour and looks |
| Video Editor | Cut, arrange and colour clips, and save the video |
| Subtitles | Make subtitles from a film's speech, and translate them |
| Web Pack | Get pictures ready for a website |
| Favicons | Make a website's icons |
| Rename | Rename many files at once |
| Clean | Take hidden details, such as location, out of files |
| Archive | Make and open ZIPs and other archives |
| Split & Merge | Split files up or join them together |
| Disk Viewer | See what's filling your disk |
| Find Duplicates | Find files you have more than once |
| Inspector | Look at 3D models (STL, OBJ, 3MF, GLB), camera RAW photos, audio and SVG |
| Code Editor | Open, edit and tidy code |
| History | What you've made, and where it went |
| Settings | How Shipshape looks and works |

## Credits

Typeface: Inter by Rasmus Andersson and the Inter Project Authors, SIL Open
Font License 1.1.

Icons: Solar by 480 Design, licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
