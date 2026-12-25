# Reset Pack
<img width="700" alt="image" src="https://github.com/user-attachments/assets/d3492b69-5664-4161-91be-32229a0bad9b" />

Reset Pack is a desktop app for Windows 10 and 11. It keeps the installers, browser extensions and tools you need after a PC reset. Pick what you need. Reset Pack downloads it to a folder on your Desktop.

It also has a tab for **BeamNG Map Optimizer** v1.4. That tool makes BeamNG.drive and BeamMP maps lighter.

Current version: **1.12** (BeamNG Map Optimizer: **1.4**).

---

## 1. What it does

- Shows app cards with real logos, grouped by use.
- Downloads many files at the same time.
- Saves every file to `Desktop\Reset Pack`.
- Installs Microsoft Edge extensions with one click.
- Runs the Win11Debloat script and shows its log inside the window.
- Opens link to three Windows optimization tools.
- Opens BeamNG Map Optimizer, a built-in tool for BeamNG map zips.

Everything runs in one window. The window has four tabs: **Apps**, **Edge Extensions**, **Optimizations** and **BeamNG Maps**.

---

## 2. How to start the app

### Option A: Run the built exe

1. Double-click `dist\Reset Pack.exe`.
2. The window opens after a short splash screen.

### Option B: Run from source

You need Python 3 on Windows. Tk is part of Python on Windows.

```
pythonw reset_pack.pyw
```

You can also double-click `reset_pack.pyw`.

Pillow is optional for Reset Pack itself. It is required for the texture shrinking in BeamNG Map Optimizer. The built exe already includes Pillow.

---

## 3. The window

At the top you see the Reset Pack logo, the name and the version pill. On the right are four small buttons:

| Button | What it does |
| --- | --- |
| Info | Opens the **About Reset Pack** panel. Shows the file count and the save folder. |
| Minimize | Hides the window to the taskbar. |
| Maximize | Fills the screen, or returns to the normal size. |
| Close | Closes the app. Active downloads stop first. |

Under the header are the four tabs. A page slides in when you click a tab.

At the bottom is the status bar. It shows the current state: ready, downloading, waiting for admin rights, done or failed. Next to it is the folder where files are saved. On the right are two buttons:

- **Open folder** opens `Desktop\Reset Pack` in File Explorer.
- **Download all** (or **Install all**, **Start debloat**, **Open optimizer**) depends on the open tab. It does the main action of that tab.

---

## 4. Apps tab

This tab shows groups of apps. Each group has a header with a small arrow. Click the header to fold or open the group.

Each app card has:

- The app logo on a light tile. If the logo file is missing, a colored tile with 1-2 letters is shown.
- The app name.
- A **Download** button.

Click **Download** to start a download. The button changes while the file downloads:

| State | Button text | What it means |
| --- | --- | --- |
| Idle | Download | The file is not downloaded yet. |
| Queued | Queued | The download is about to start. |
| Downloading | Cancel | The download runs. Click to stop it. |
| Done | Open | The file is saved. Click to run or open it. |
| Failed | Retry | The download failed. The card shows the reason. |

Each card shows a progress bar and the file size while it downloads.

### Download behavior

- Several downloads run at the same time. Each file has its own thread.
- Files are saved to `Desktop\Reset Pack`.
- If a file with the same name already exists, Reset Pack adds a number: `name_2.exe`, `name_3.exe` and so on.
- Files are written to a temporary `.part` file first. The file gets its real name only when the download is complete.
- If you cancel a download, the `.part` file is deleted.
- **Download all** starts every app that is not downloaded yet. It skips apps that are done or already running.
- Zip and 7z files must be unpacked by hand. Reset Pack does not unpack them.

### SpotX and Free Download Manager

The SpotX card has an extra button: **Add to FDM**. It sends the SpotX link to Free Download Manager (FDM) if FDM is installed. Reset Pack looks for `fdm.exe` in the registry and in the common install folders.

If FDM is not found, Reset Pack copies the link to the clipboard. Install FDM, open **Add download** in FDM and paste the link.

### Default app groups

| Group | Apps |
| --- | --- |
| Games | Steam, Epic Games, Ubisoft Connect, Roblox, AtLauncher, Java 64-bit |
| Graphics | MSI Afterburner, NVIDIA App, ReShade, OptiScaler, MFG Unlocker |
| Gear and controllers | Logitech G HUB, Yunzii AL71, Logitech Gaming Software, DS4Windows |
| Chat | Discord |
| Tools | WinRAR, SpotX, paint.net, Free Download Manager |
| iPhone and iPad | AltServer, SideStore (iloader) |

---

## 5. Edge Extensions tab

This tab shows four Microsoft Edge extensions:

- uBlock Origin
- Violentmonkey
- YouTube Downloader by Tubly
- Return YouTube Dislike

Each card has an **Install** button and a small text line.

| State | Button text | What it means |
| --- | --- | --- |
| Idle | Install | The extension is not added yet. |
| Busy | Working... | Reset Pack waits for admin rights or for the script. |
| Added | Remove | The extension is in the Edge policy. |
| Failed | Try again | The change failed. The card shows the reason. |

**Install all** on the footer adds all extensions that are not added yet.

### How it works

Reset Pack does not download the extensions itself. It adds the extension IDs to the Windows policy for Microsoft Edge. The policy key is:

```
HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Edge
Value name: ExtensionSettings
```

The policy tells Edge to install the extension the next time Edge starts.

- Reset Pack asks for admin rights one time. Click **Yes** in the Windows prompt.
- The helper script runs hidden through PowerShell.
- Existing entries in `ExtensionSettings` are kept. Reset Pack only adds or removes its own IDs.
- When you remove the last extension, Reset Pack deletes the `ExtensionSettings` value if no other entries are left.
- Start Edge again, or restart Edge, to finish the install or the remove.
- If Edge was already open during the change, close all Edge windows and open Edge again.

Extension IDs are read from the Edge or Chrome extension store. The store URLs are in the `EXTENSIONS` list in the code.

On first open, Reset Pack reads the current policy. Extensions that are already in the policy show **Remove** right away.

---

## 6. Optimizations tab

This tab has two parts.

### Part 1: Windows 11 Debloat

The top card explains the Win11Debloat script by Raphire (https://debloat.raphi.re). Reset Pack does not ship this script. It downloads the latest release from GitHub when you click **Start debloat**.

The steps are:

1. Reset Pack asks for admin rights. Click **Yes**.
2. A hidden PowerShell script downloads `Win11Debloat.zip` and its `SHA256SUMS` file from the latest GitHub release.
3. The script checks the SHA-256 hash of the zip. If the check fails, the script stops.
4. The script unpacks the zip and runs `Win11Debloat.ps1` with `-RunDefaults -Silent`.
5. Reset Pack shows the log file of the script inside the window, line by line.
6. The status line shows **Windows debloat is running. Do not close Reset Pack.** while it runs.
7. When it ends, restart the PC.

The log box has its own scrollbar. You can select and copy text from it. The mouse wheel scrolls the log when the pointer is over the log box. Outside the log box, the wheel scrolls the page.

Debloat with the default settings removes preinstalled apps, ads and telemetry. It changes Windows settings. Read about Win11Debloat before you run it.

Temporary files go to a folder that starts with `resetpack_debloat_` in the Windows temp folder. Reset Pack deletes this folder when you close the window.

### Part 2: Optimization tools

Under the debloat card are three download cards:

| Tool | Maker | What it does |
| --- | --- | --- |
| O&O ShutUp10++ | O&O Software | Turns off ads, tracking and data sharing in Windows. You pick each change. It has a backup and undo button. |
| Autoruns | Microsoft Sysinternals | Lists every app that starts with Windows. You can turn off startup items to make the PC start faster. |
| TCP Optimizer | SpeedGuide | Changes network settings to lower ping and make the internet faster. Save a backup before you apply changes. |

These cards work like the app cards. Click **Download** to save the file to `Desktop\Reset Pack`. Reset Pack does not run these tools for you. Run them yourself from the folder.

The tab shows a short warning above the cards: these tools change Windows settings, so read what each one does before you run it.

---

## 7. BeamNG Maps tab

This tab is about **BeamNG Map Optimizer** v1.4, a separate tool by the same author. Reset Pack includes a copy of this tool. The source file is `beamng_map_optimizer.pyw` in the project folder.

The tab shows:

- The tool logo, name and version pill.
- A short text about what the tool does.
- An **Open BeamNG Map Optimizer** button.
- Four cards under **WHAT IT DOES**: Thin vegetation, Shrink textures, Extra tweaks, Safety and backups.
- A line about the quick presets: Balanced, Low RAM, Max FPS and BeamMP Lite.

### How the tool opens

Click **Open BeamNG Map Optimizer**. The tool opens in its own window. It does not open inside the Reset Pack window.

- In the built exe, Reset Pack starts a second copy of itself with the flag `--beamng-optimizer`. That copy loads the bundled optimizer file and runs it.
- In the source version, Reset Pack starts `pythonw.exe beamng_map_optimizer.pyw`.

The footer button on this tab is also **Open optimizer**.

### What BeamNG Map Optimizer does

The tool works on BeamNG.drive and BeamMP map zip files. It works offline.

- **Vegetation:** It removes some trees, bushes and ground grass. You pick how much stays: Light (80% trees, 50% bushes), Medium (60% / 30%), Heavy (40% / 10%), or Remove all. You can also leave vegetation alone and only change textures.
- **Textures:** It limits the largest texture side to 4096, 2048 or 1024 pixels. This saves video memory and zip size.
- **Extra tweaks:** It can remove clutter props, road cracks and stains, stacked duplicates, volumetric fog, rain and snow, smoke effects, ambient sounds and lamp shadows. It can simplify road curves and water, compact `.dae` mesh files, remove likely unused files, limit the view distance and make the zip smaller.
- **Presets:** Balanced (16 GB RAM, most maps), Low RAM (8 GB RAM or maps over 500 MB), Max FPS (cuts grass and far detail), BeamMP Lite (makes a smaller zip for BeamMP). You can use the preset cards with the keyboard. Tab moves, Up/Down selects, Enter or Space applies, and Ctrl+1 to Ctrl+4 picks a preset.
- **Safety:** The tool builds a new zip file and runs a safety check on it. It never edits your original map contents. The new map goes to your BeamNG mods folder. The old map goes to the backup folder.

### Folders and files of the optimizer

| Path | Use |
| --- | --- |
| `%LOCALAPPDATA%\BeamNG\BeamNG.drive\current\mods` | Default BeamNG mods folder. New optimized maps go here. |
| `%USERPROFILE%\BeamNG map backups` | Backups of your original map zips. |
| `%USERPROFILE%\BeamNG optimized maps` | Output folder for optimized maps. |
| `%USERPROFILE%\BeamNG map optimizer.log` | Log file of the tool. |
| `%USERPROFILE%\.beamng_map_optimizer.json` | Saved settings of the tool. |

You can also open a map zip directly. Pick it from the mods folder, or drag a zip into the window when drag and drop is available.

The built exe includes Pillow. Without Pillow, the texture shrinking does not work. The optimizer then shows an **Install Pillow** button. You do not need this button in Reset Pack.

More about the optimizer: https://github.com/asphaltsliecr/beamng-map-optimizer/blob/main/README.md

---

## 8. Where files are saved

All downloads go to:

```
Desktop\Reset Pack
```

Reset Pack finds the real Desktop folder, even when OneDrive or a custom path is used. It asks Windows for the Desktop path with `SHGetFolderPathW`. If that fails, it checks `%USERPROFILE%\Desktop` and `%USERPROFILE%\OneDrive\Desktop`.

The folder is created when you start the first download or click **Open folder**.

Reset Pack deletes a `.part` file when you cancel a download. Reset Pack does not delete finished files.

---

## 9. Build the exe

The project includes `build.bat`. Double-click it, or run it in a terminal.

```
build.bat
```

What the script does:

1. Checks that `reset_pack.pyw`, `reset_pack.ico`, the `icons` folder and `beamng_map_optimizer.pyw` exist.
2. Checks for PyInstaller. If it is missing, the script runs `python -m pip install pyinstaller`.
3. Runs PyInstaller with one file, no console window, the app icon, the `icons` folder, the optimizer file and three hidden imports: `PIL.Image`, `tkinter.filedialog` and `tkinter.messagebox`.
4. The result is `dist\Reset Pack.exe`. The app name is **Reset Pack**.

The exe includes:

- the Reset Pack code,
- all logos from `icons\`,
- the BeamNG Map Optimizer source file,
- Pillow and its image code, so texture shrinking works.

The exe is about 33.5 MB because of Pillow. After a build you can delete the folders `build\` and the file `Reset Pack.spec`. The script creates them again on the next build.

---

## 10. Project files

| File or folder | Use |
| --- | --- |
| `reset_pack.pyw` | The main app. One file, Python 3, standard library plus optional Pillow. |
| `beamng_map_optimizer.pyw` | The BeamNG Map Optimizer v1.4 source. It is a copy of the author's tool. |
| `icons\` | PNG logos for apps, extensions and tools. The file name matches the `icon` field. |
| `reset_pack.ico` | The Windows icon of the exe. |
| `build.bat` | Builds `dist\Reset Pack.exe` with PyInstaller. |
| `dist\Reset Pack.exe` | The built app. |
| `README.md` | This file. |

Reset Pack needs no extra packages to run from source. All network code uses the Python standard library: `urllib.request`, `json`, `threading`, `queue`, `subprocess` and `tkinter`.

---

## 11. How to change the app list

Open `reset_pack.pyw` in a text editor. The lists are near the top of the file.

### Add or change an app

Edit the `CATALOG` list. Each app is one `dict`:

```python
dict(name="Steam",
     url="https://cdn.cloudflare.steamstatic.com/client/installer/SteamSetup.exe",
     icon="steam.png",
     color="#1b2838", mark="ST"),
```

| Key | Use |
| --- | --- |
| `name` | The name shown on the card. |
| `url` | The download link. Leave it empty (`""`) to show a card without a download button. |
| `file` | Optional. The saved file name. If you leave it out, Reset Pack takes the name from the link or from the server. |
| `icon` | The PNG file in `icons\`. |
| `color` | The tile color when the icon file is missing. |
| `mark` | 1-2 letters shown on the tile when the icon file is missing. |
| `fdm` | Optional. Set `True` to add an **Add to FDM** button. |

To add a new group, add a tuple `("Group name", [ ...apps... ])` to `CATALOG`. To hide a group or app, remove it from the list or put `#` at the start of each line.

### Add an optimization tool

Edit `OPT_TOOLS`. It uses the same keys as `CATALOG`, plus one key:

| Key | Use |
| --- | --- |
| `desc` | A short text shown under the name on the card. |

### Add an Edge extension

Edit `EXTENSIONS`:

```python
dict(name="uBlock Origin", icon="ublock-origin.png",
     id="odfafepnkmbhccpbejgmiehpchacaeak", url=EDGE_STORE),
```

| Key | Use |
| --- | --- |
| `id` | The 32-letter extension ID from the store page link. |
| `url` | `EDGE_STORE` for the Microsoft Edge store, or `CHROME_STORE` for the Chrome Web Store. |
| `icon` | The PNG file in `icons\`. |

The tab shows up to 4 cards in one row. The code makes a new row after every 4 cards.

After you change the lists, run the app from source to test it. Then run `build.bat` to make a new exe.

---

## 12. Limits and things to know

- Reset Pack works on Windows 10 and 11 only for the Edge and debloat features. On other systems these buttons show an error text.
- The Edge extension install and the debloat need admin rights. If you click **No** in the Windows prompt, the task stops and the card shows the reason.
- Reset Pack does not install apps for you. It only saves the installer files. You run them yourself.
- Reset Pack does not unpack zip or 7z files.
- A browser or Windows SmartScreen can warn about some installers. This is normal for new tools.
- The download links point to the makers' servers. A link can stop working when a maker moves or removes a file. If a link fails, edit the `url` in `CATALOG` and build a new exe.
- The exe is not code signed. Windows can show a warning the first time you run it.
- Reset Pack does not check for updates. Run `build.bat` to get a new exe.
- BeamNG Map Optimizer opens in its own window. It always runs from the bundled copy. A change to your own optimizer file needs a new build.
- Reset Pack writes one registry value: the result of the Edge helper script, under `HKEY_LOCAL_MACHINE\Software\ResetPack`, value `Result`. It uses this value to know when the helper script is done.

---

## 13. Common problems

| Problem | What to do |
| --- | --- |
| A download fails | Click **Retry**. Check your internet connection. If it still fails, the link may be old. Edit the `url` in `CATALOG`. |
| The Edge card stays in **Working...** | Look at the Windows prompt behind the window. Click **Yes**. |
| Edge does not show a new extension | Close all Edge windows. Open Edge again. |
| The Remove button fails | Start Reset Pack again and try again. Check that you are the admin user. |
| Debloat stops with an error | Read the log box. Click **Start debloat** again. Check your internet connection. |
| BeamNG Map Optimizer does not open | The file `beamng_map_optimizer.pyw` is missing. Put it back in the project folder and build again. |
| The optimizer cannot shrink textures | Pillow is missing. Run `pip install pillow`, or use the built exe. |
| The window is too big for the screen | Reset Pack limits the window to the screen size at start. If the screen is very small, the window may not fit. |

---

## 14. Safety

- Reset Pack does not collect data. It sends no data to the author.
- Reset Pack only connects to the download links, the Edge extension store URLs and the GitHub API for Win11Debloat.
- Debloat and Edge policy changes need your admin permission every time. Windows shows a prompt first.
- The Win11Debloat zip is checked against the SHA-256 file in the same GitHub release before it runs.
- The optimizer never edits the contents of your original map zip.

---

## 15. Version

- **Reset Pack 1.12**: four tabs, app cards with groups, parallel downloads, Edge extensions through the Edge policy, Win11Debloat with a live log, optimization tool cards with descriptions, BeamNG Maps tab and bundled BeamNG Map Optimizer v1.4.
- **BeamNG Map Optimizer 1.4**: polished quick presets with keyboard control, clearer preset roles, smaller zip options, safety check and backups.
