# 1. HOW TO INSTALL THE PATCHES?
You have two methods, one by using the **[COBRA 4.88 Custom Firmware CFW](https://youtu.be/y2esLWRKLPI)** and the second by using **[HEN with the 4.88 Hybrid Firmware HFW](https://www.youtube.com/watch?v=o3yjohY1Ues)**.  
You'll also need **[MultiMAN](https://store.brewology.com/multiman.php)** to install the `.psarc` patches if the `.pkg` doesn't install properly with HEN or the CFW.

## 1.1 HOW TO INSTALL WITH HEN? *(Easy but may not work)*

If you have **HEN** like said previously, you can use this method.
* Download a `.pkg` patch file (e.g. `QMFFMPatch_v1.06`) and put it on a USB Key in a folder named `packages` (e.g. `E:\packages\`). If you don't have a folder with that name, create one.
* Start your PS3 and put the USB Key in a port of the Playstation. 
* In your **XMB Menu (PS3 Main Menu)**, go to the **GAMES** category and then go to `⭐ Package Manager > 📁 Install Package File > 📁 Package Directory`
* Select the .pkg file. Wait until the installation is complete, it may take a while depending on the size of the patch.
* Start **Q-Force / Full Frontal Assault** and start a custom online game.
* Go on Markazia and if you see the Plasma Barricade, it worked!
**IF THIS METHOD DOESN'T WORK, YOU'LL HAVE TO DO THE SECOND METHOD.**

## 1.2 HOW TO INSTALL WITH CFW? *(Harder but recommended)*

You have here two more method.

### FIRST METHOD

If you have **HEN**, install beforehand **[MultiMAN](https://store.brewology.com/multiman.php)** on your PS3.  
If you have the **CFW**, same, but you can also do the same thing with the built-in COBRA files explorer.
* Download a `.psarc` patch file (e.g. `patch_04`) and put it on a USB Key, and put the USB Key on a port of your PS3.
* On your PS3, start **MultiMAN** in your **GAMES** category, on the folder at the bottom.
* In MultiMAN, go on the far left and select **Files Manager**
* In the file manager, open the file explorer and go to the root of your PS3.
* Go in the folder named **`/dev_usb000/`** and select the `patch_xx.psarc` file by pressing **ONE TIME ONLY** X (Cross), and then pressing O (Circle). Select **CUT** or **COPY** (as you want).
* When the file is copied or cutted, go back to the root of the PS3 files.
* Go in **`/dev_hdd000/`** and select **EXACTLY** the `game`, it contains all the games' updates but in `.psarc`.
* Find:
  * For **European Disc** version: Open **`BCES001954`**
  * For **European Package** version: Open **`NPEA00378`**
  * For **American Disc** version: Open **`BCUS98380`**
  * For **American Package** version: Open **`NPUA80642`**
  * For **Japanese Package** version: Open **`NPJA00089`**
* In these game files, open **`USRDIR/data/`** and **paste** the `.psarc` into. **WARNING. Be careful and __DO NOT__ overwrite other patches!**

### SECOND METHOD (faster)

With **HEN** or with the **CFW**, open **[MultiMAN](https://store.brewology.com/multiman.php)** on your PS3.
* When it is opened, go back to your PC and download **[FileZilla](https://filezilla-project.org/download.php?type=client)**, **[WinSCP](https://winscp.net/eng/download.php)** *(recommended because can edit files from PC and doesn't need download)* or any other FTP Manager.
* Go back to your PS3/MultiMAN and go to **SYSTEM INFORMATIONS** in the Settings category. (You can do it also on the XMB Menu, but you must hold MultiMAN enabled.)
* Note somewhere the IP Adress of your PS3 and put it in the **FTP** Host Name (or Target IP).
  * If it doesn't work check your **FTP** settings in MultiMAN.
  * Or, check if your MultiMAN is still opened on your PS3.
* When you're connected, go to `/dev_hdd000/game/` and find:
  * For **European Disc** version: Open **`BCES001954`**
  * For **European Package** version: Open **`NPEA00378`**
  * For **American Disc** version: Open **`BCUS98380`**
  * For **American Package** version: Open **`NPUA80642`**
  * For **Japanese Package** version: Open **`NPJA00089`**
* Go back on GitHub and go to the **Release** page. Download the `patch_xx.psarc` in a folder that you can find easily.
* Then go to `/USRDIR/data/`and **move** the `.psarc` patch into via the FTP, so find the folder when you downloaded the patch... Still in the FTP File Manager. **WARNING. Do not overwrite other patches!**
