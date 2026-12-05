FATCAT GRID  [WINDOWS]          Blender add-on, Windows 10 / 11 (64-bit)

INSTALL
 1. Blender:  Edit > Preferences > Add-ons > (arrow menu, top right) Install from Disk...
    choose  FatCat_Grid_WINDOWS.zip  and tick "FatCat Grid - WINDOWS".
 2. Press N in the 3D viewport and open the "FatCat Grid" tab.
 3. First time only: press "First-time setup (installs Pillow)". It works offline (Pillow is inside the add-on).
 4. Choose a storage folder, paste model links, press Generate models. Internet is needed to download models.

IF SOMETHING GOES WRONG
 * Press "Check my setup" (in the setup box, under the status line after a failure, and in the add-on preferences).
   It tests Python, Pillow, the two converter programs, the internet and the storage folder, and copies a short report to the
   clipboard - paste that report when asking for help. A copy is also saved as diagnostics.txt in
   %APPDATA%\Blender Foundation\Blender\<version>\config\sketchfab_grid\
   and the log of the last failed model is last_failed_run.log in the same folder.
 * A failed link shows the reason right under it.
 * Keep the storage folder path short (Windows refuses paths over 260 characters) and avoid OneDrive "online only" folders.

NOTES
 * The converter programs (osgconv.exe, binzDecrypt.exe) run directly on Windows - no Wine. The Microsoft Visual C++ runtime DLLs
   they need are included next to them (unmodified, signed by Microsoft; licence text next to them).
 * Windows 11 may block small unsigned programs (Smart App Control, SmartScreen) or Windows Defender may quarantine them (the
   decoder binzDecrypt.exe is a compressed .exe, which antivirus programs sometimes flag). If "Check my setup" says a program is
   missing or blocked: Windows Security > Virus & threat protection > Manage settings > Exclusions > add the folder
   %APPDATA%\Blender Foundation\Blender\<version>\scripts\addons\fatcat_grid_windows , restore anything Defender removed
   (Protection history), or install the add-on again. Smart App Control (App & browser control) may have to be turned off.
 * Do not enable this add-on together with the Linux version in the same Blender.
 * Works with Blender 4.2 or newer (developed with 5.3). Everything else works exactly like the Linux version.
 * Only download models you are allowed to use (check each model's licence on Sketchfab).
