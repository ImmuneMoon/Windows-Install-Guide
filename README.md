# Windows Install Guide

![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)
![Tools: Rufus, Media Creation Tool](https://img.shields.io/badge/Tools-Rufus%20%7C%20Media%20Creation%20Tool-5c2d91)
![Needs an 8 GB or larger USB drive](https://img.shields.io/badge/Needs-8%20GB%2B%20USB%20drive-6f42c1)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Windows-Install-Guide?label=updated)](https://github.com/ImmuneMoon/Windows-Install-Guide/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Windows-Install-Guide.pdf)**

If you want a fresh install, and want to keep your files, you'll need another drive or somewhere to copy the files you want to keep over to.
It may also be handy to backup your whole hard drive as a restore image just in case you want or need it, but just copying important files to another drive is good enough.

Moving to a new drive and keeping your files on the old one? Use my [old install removal guide](https://github.com/ImmuneMoon/Remove-Old-Windows-Install-Keep-Your-Files) along with this one.

Installing Linux instead? Use my [Linux install guide](https://github.com/ImmuneMoon/Linux-Install-Guide).

Learning IT support? Installing Windows is good hands-on practice for CompTIA A+. See my [IT Support Careers and Certifications guide](https://github.com/ImmuneMoon/IT-Support-Careers-and-Certifications#112-practice-with-this-sites-guides).

## Windows 10 or Windows 11?
Start here, since it decides which version you download. Windows 11 is the one Microsoft still fully supports, but not every PC can run it.

### Check Your PC With PC Health Check
Do this on the PC you're installing to, while it still has Windows on it.

1. Download Microsoft's [PC Health Check app](https://aka.ms/GetPCHealthCheckApp). To get there, open your web browser (Microsoft Edge is already on every Windows PC), click in the address bar at the top, type `aka.ms/GetPCHealthCheckApp`, and press **Enter**. The download starts by itself and lands in your **Downloads** folder.
2. Open the file, accept the terms, and click **Install**. To find the file, press **Windows key + E** to open File Explorer, click **Downloads** on the left, and double-click the file whose name starts with `WindowsPCHealthCheckSetup` (unsure of the exact name). On the terms page, tick the box that accepts the license agreement before **Install** works.
3. Open the app, and under **Introducing Windows 11**, click **Check now**. If it didn't open by itself after installing, press the **Windows key**, type `PC Health Check`, and press **Enter**.
4. It tells you if the PC meets the requirements, and if it doesn't, what's missing. Click **See all results** for the full list.
   - **Went well:** a message that this PC meets the Windows 11 requirements, with green ticks in the full list (unsure of the exact wording).
   - **If it says the PC doesn't currently meet the requirements:** the full list marks each failed item. Read **Failed on TPM or Secure Boot?** below, then **If Your PC Doesn't Qualify**.
   - **The window:** close PC Health Check when you're done. Nothing else depends on it.

Can't run it? Compare your PC with [Microsoft's requirements](https://support.microsoft.com/en-us/windows/experience/compatibility/windows-11-system-requirements). The main ones are a supported 64-bit CPU, 4 GB of RAM, 64 GB of storage, UEFI with Secure Boot, and TPM 2.0.

> **Failed on TPM or Secure Boot?** They may just be turned off. Look for **TPM**, **fTPM**, **Intel PTT**, or **Secure Boot** in your BIOS (see **Getting Into Your BIOS**), turn them on, and check again.

### If Your PC Qualifies
Go with Windows 11. It's a free upgrade for a Windows 10 PC that qualifies, and a PC that's already activated should normally activate Windows 11 by itself once it's online, as long as you install the same edition (Home or Pro). You won't need my Windows 10 guide.

If you'd rather keep your apps and files in place than do a fresh install, use the **Windows 11 Installation Assistant** on [Microsoft's download page](https://www.microsoft.com/en-us/software-download/windows11) instead of this guide.

### If Your PC Doesn't Qualify
You've got three real options:

| Option | Why you'd pick it | The catch |
|---|---|---|
| **Stay on Windows 10** | It's official, and Extended Security Updates run through **October 12, 2027**. They can be free. | It's a stopgap, so you'll need a new plan before that date. See my [Windows 10 community support guide](https://github.com/ImmuneMoon/Windows-10-Community-Support-Guide). |
| **Switch to Linux** | It's free, it's well supported, and it runs well on older PCs. You can try it from a USB drive first. | Some Windows apps won't run on it. See my [Linux install guide](https://github.com/ImmuneMoon/Linux-Install-Guide). |
| **Force Windows 11 with Rufus** | You get Windows 11 on hardware it wouldn't normally install on. | [Microsoft warns](https://support.microsoft.com/windows/0b2dc4a2-5933-4ad4-9c09-ef0a331518f1) these PCs may malfunction and aren't guaranteed updates, including security updates. |

If you're staying on Windows 10, read my Windows 10 guide before you install.

## What You'll Need
* A flash drive that's at least 8gb. Making the drive **erases everything on it**, so copy anything you want off it first.
* A working Windows PC to make the drive with. Both the Media Creation Tool and Rufus only run on Windows.
* Your Windows license. A PC that's already been activated usually has this covered (see **Activating Windows**).

Then pick one way to make the drive. The Media Creation Tool is the easiest. Use Rufus if you already have an ISO or need its extra options.

## Using the Media Creation Tool
This is Microsoft's own tool. It downloads Windows and makes the flash drive for you, so you don't need to get an ISO first.

### Build the Drive
1. Go to Microsoft's download page for [Windows 11](https://www.microsoft.com/en-us/software-download/windows11) or [Windows 10](https://www.microsoft.com/en-us/software-download/windows10). On the working Windows PC, open your web browser, click in the address bar at the top, type `microsoft.com/software-download/windows11` (or `windows10` at the end instead), and press **Enter**.
2. Under **Create Windows 11 Installation Media** or **Create Windows 10 installation media**, click **Download Now**. The file lands in your **Downloads** folder.
3. Plug in your flash drive.
4. Open the downloaded file and click **Yes** if Windows asks for permission. To find it, press **Windows key + E** to open File Explorer, click **Downloads** on the left, and double-click the file whose name starts with `MediaCreationTool` (unsure of the exact name). The permission box is titled **User Account Control** and asks **Do you want to allow this app to make changes to your device?**
5. Wait for **Getting a few things ready** to finish, then click **Accept** on the license terms.
6. If it asks **What do you want to do?**, choose **Create installation media** for another PC and click **Next**.
7. Check the language, edition, and architecture. They come from the PC you're on, so if you're making the drive for a different PC, uncheck **Use the recommended options for this PC** and change them. Click **Next**.
   - **Language:** the language Windows will be in. **Edition:** the Windows 11 or Windows 10 download covers Home and Pro together, and you pick between them later, while installing. **Architecture:** **64-bit (x64)** for almost every PC made in the last 15 years. Windows 11 is 64-bit only.
8. Choose **USB flash drive** and click **Next**. The other choice, **ISO file**, saves a disk image file instead of making the drive (see **Getting an ISO**).
9. Pick your flash drive and click **Next**. Check the size, since this is the drive that gets erased. It's listed by its drive letter and name, the same as in File Explorer.
10. Wait while it downloads Windows and builds the drive. This can take a while, and you can keep using the PC.
11. When it says **Your USB flash drive is ready**, click **Finish**.
12. **Eject the flash drive.** In File Explorer, right-click the drive and choose **Eject**. Wait for **Safe To Remove Hardware** before you unplug it. If the drive isn't in File Explorer, use the **Safely Remove Hardware and Eject Media** icon in the taskbar's notification area instead.
    - **"Problem Ejecting USB Mass Storage Device":** a program or window still has a file open on it. Close it, and eject again.

Your drive is ready, so go to **Getting Into Your BIOS**.

### If Something Goes Wrong
| What happens | What to do |
|---|---|
| **Your flash drive isn't listed** | Plug it into another USB port and click **Refresh drive list**. |
| **The tool fails partway through** | Restart the PC and run it again. If it keeps failing, try another flash drive, or use Rufus. |

## Getting an ISO
You only need this for Rufus. Since Rufus only runs on Windows, the ISO has to end up on a Windows PC.

**Windows 11:** On [Microsoft's download page](https://www.microsoft.com/en-us/software-download/windows11), go to **Download Windows 11 Disk Image (ISO) for x64 devices**, choose the download, click **Confirm**, choose your language, click **Confirm**, then click the download button. This works from any device.

* To get there, open your web browser, click in the address bar at the top, type `microsoft.com/software-download/windows11`, and press **Enter**. Scroll down to that heading.
* The download to choose is the Windows 11 multi-edition ISO, which holds Home and Pro (unsure of its exact name in the list). Pick the same language as the Windows you use now.
* The download button names the type, such as **64-bit Download** (unsure). The file is several GB, ends in `.iso`, and lands in your **Downloads** folder. Wait for the browser to show it as finished before you use it.

**Windows 10:** Microsoft doesn't show the ISO to Windows browsers. If you open the [ISO page](https://www.microsoft.com/en-us/software-download/windows10ISO) on Windows, it sends you to the Media Creation Tool instead. You've got two ways around that:

* **Use the Media Creation Tool.** Follow its steps, but choose **ISO file** instead of **USB flash drive**.
* **Download it from another device.** [Tip: use a mac, or phone to download the iso if you don't want to use the windows creation tool] The same ISO page offers the direct download there. A Mac is easier, since a phone needs several GB of free space and you'd still have to move the file to a Windows PC.

Microsoft's ISO download links only last 24 hours, so finish the download the same day.

## Using Rufus
1. Download Rufus from https://rufus.ie/en/ and open it. There's nothing to install. Click **Yes** if Windows asks for permission.
   * To get there, open your web browser, click in the address bar at the top, type `rufus.ie/en/`, and press **Enter**. Scroll down to the **Download** list and click the newest link marked **Standard** for **x64**, the type most PCs are (unsure of the list's exact layout).
   * To open it, press **Windows key + E** to open File Explorer, click **Downloads** on the left, and double-click the file whose name starts with `rufus`.
   * The first time, Rufus may ask whether it can check online for updates (unsure of the exact wording). **Yes** lets it tell you about new versions. **No** skips that. Either is fine for this guide.
2. Plug in your flash drive and pick it under **Device**. Check the name and size, since this is the drive that gets erased.
3. Under **Boot selection**, choose **Disk or ISO image**, click **SELECT**, and open your Windows ISO. In the window that opens, click **Downloads** on the left (or wherever you saved it), click the file ending in `.iso`, and click **Open**.
4. Under **Image option**, choose **Standard Windows Installation**.
5. Set the partition settings for your PC:
   * **Most PCs:** set **Partition scheme** to **GPT** and **Target system** to **UEFI (non CSM)**.
   * **Older PCs without UEFI:** set **Partition scheme** to **MBR** and **Target system** to **BIOS (or UEFI-CSM)**. This works for Windows 10. It won't work for Windows 11 on its normal requirements.
6. Leave the rest as it is. Rufus picks the file system itself, and it's usually NTFS, because Windows ISOs have files too big for FAT32.
7. Click **START**.
8. A **Windows User Experience** box may pop up with extra options. You can click **OK** without checking anything.
   * **Remove requirement for an online Microsoft account** is handy if you want a local account on Windows 11. Microsoft keeps closing these workarounds, so it may still ask for internet (see my [local user guide](https://github.com/ImmuneMoon/Enable-a-local-user-in-Windows11-no-microsoft-account-)).
   * **Remove requirement for 4GB+ RAM, Secure Boot and TPM 2.0** lets Windows 11 install on PCs that don't qualify. Read **If Your PC Doesn't Qualify** first.
9. Click **OK** on the warning that everything on the drive will be destroyed.
10. Wait until the bar at the bottom says **READY**, then click **CLOSE**.
11. **Eject the flash drive.** In File Explorer, right-click the drive and choose **Eject**. Wait for **Safe To Remove Hardware** before you unplug it. If the drive isn't in File Explorer, use the **Safely Remove Hardware and Eject Media** icon in the taskbar's notification area instead.
    - **"Problem Ejecting USB Mass Storage Device":** a program or window still has a file open on it. Close it, and eject again.

If your PC won't boot the drive because of Secure Boot, check the Secure Boot settings in your BIOS. Newer versions of Rufus normally don't need it turned off, but some PCs need an option like **3rd party UEFI CA** turned on.

## Getting Into Your BIOS
Do this on the PC you're installing to, with your USB drive plugged into it.

1. Restart the PC and tap the BIOS key as soon as the screen lights up. It's usually `Delete` or `F2`, and sometimes `F10` or `Esc`. The right key usually shows on screen for a moment.
   * The key differs by the PC or motherboard maker. Look for a short line on the maker's logo screen that names the key for **Setup** or **BIOS** (its wording differs by maker). If it flashes by too fast, search the web for your PC or motherboard model with the words "BIOS key".
   * **If Windows starts instead:** restart and tap sooner. If the PC still has Windows 10 or 11 on it, you can also get in from Windows: click the **Start** button, click **Settings**, then **System** ▸ **Recovery** (on Windows 10, **Update & Security** ▸ **Recovery**), and click **Restart now** next to **Advanced startup**. On the blue screen, click **Troubleshoot** ▸ **Advanced options** ▸ **UEFI Firmware Settings** ▸ **Restart**.
2. Find the **Boot** section, which may be called **Boot Order** or **Boot Priority**. Some BIOS screens hide this behind an **Advanced Mode** button.
3. Move your USB drive to the top of the list. If it's listed twice, pick the one that starts with **UEFI**.
4. Choose **Save & Exit**, which is usually `F10`.

**Shortcut:** Most PCs have a one-time boot menu, so you can skip all of this. Tap `F12`, `F11`, `F8`, or `Esc` as the PC starts, and pick your USB drive from the list. Like the BIOS key, it differs by maker, and the logo screen often names it. Your USB drive shows in the list by its brand or model name, sometimes with **UEFI** in front.

Leave the USB drive plugged in from here on. The PC needs it to start the installer.

## Installing Windows
**This erases the drive you install to, so make sure your files are copied off first.** If you're moving to a new drive and keeping files on the old one, **unplug the old drive before you start.**

1. Plug in your USB drive and start the PC from it. If you see **Press any key**, press one.
   * Start it from the USB drive with the boot menu or BIOS order from **Getting Into Your BIOS**. The full line reads **Press any key to boot from CD or DVD...** and only waits a few seconds. If you miss it and the old Windows starts, restart and try again.
2. Choose your language and keyboard, then click **Next**.
   * **Windows 11:** these are two screens, **Select language settings** (the language to install, and the time and currency format) and **Select keyboard settings**. Click **Next** on each.
   * **Windows 10:** it's one screen with **Language to install**, **Time and currency format**, and **Keyboard or input method**.
3. Start the install:
   * **Windows 11:** choose **Install Windows 11**, check the box agreeing that everything will be deleted, and click **Next**.
   * **Windows 10:** click **Install now**.
4. When it asks for a product key, click **I don't have a product key** if the PC was already activated. Otherwise, enter your key.
5. If it asks for an edition, choose the one your license covers, usually **Home** or **Pro**. Picking the wrong one means Windows won't activate.
   * Not sure? Pick the edition the old Windows on this PC was. A PC that came with Windows is usually **Home** unless it was sold as a business PC. **N** editions are the same without some media apps, so skip them unless your license says **N**.
6. Accept the license terms.
7. On Windows 10, choose **Custom: Install Windows only (advanced)**.
   * The other choice, **Upgrade**, keeps your files and apps and only works when started from inside Windows, so it isn't the one for a fresh install.
8. Pick the drive to install to:
   * To wipe it, select each partition on that drive and click **Delete** until it shows as **Unallocated Space**. Use the sizes to make sure you've got the right drive.
   * Select the **Unallocated Space** and click **Next**. On Windows 11, then click **Install**.
   * Drives show as **Drive 0**, **Drive 1** and so on. The number doesn't tell you which drive is which, so go by the **Total size** of each one.
   * **If it says it can't find any drives:** some PCs (often laptops with Intel RST or VMD storage) need a storage driver loaded with **Load driver** from the PC maker's support page (unsure for your PC). Search the maker's site for your model's storage or RST driver.
9. The PC will restart a few times. Remove the USB drive when Windows starts setting up.
   * A safe moment is when the first setup question, about your country or region, shows up. You can just pull it out: there's nothing to eject at this point.
   * **If the language screen from step 2 shows up again,** the PC started from the USB drive again. Pull the drive out and restart the PC by holding the power button until it turns off, then pressing it again.
10. Follow the setup prompts for your region, keyboard, and account.

### The Setup Questions, in Order
These come after the restarts. Some only show up on some editions or versions, and Microsoft changes the order now and then, so treat this list as a guide (unsure of the exact order on your version).

| Question | What to pick, and what it means |
|---|---|
| **Is this the right country or region?** | Where you live. It sets the formats for dates and money, and which Microsoft Store you get. |
| **Is this the right keyboard layout or input method?** | The layout printed on your keyboard. **US** is the common one in the US. |
| **Want to add a second keyboard layout?** | **Skip**, unless you type in two languages. You can add one later. |
| **Let's connect you to a network** | Your Wi-Fi and its password, or plug in a network cable. Windows 11 needs this (see the note below). |
| **Let's name your device** (Windows 11) | The PC's name, as other devices on your network see it. **Skip for now** keeps a random name. |
| **How would you like to set up this device?** (Pro only) | **Set up for personal use** for a home PC. **Set up for work or school** is for a PC an employer or school manages. |
| Microsoft account sign-in | Sign in with your Microsoft account email, or create one. On Windows 10 with no internet, it asks for a name for a local account instead (see the note below). |
| **Create a PIN** | A short code to sign in to this PC only. It isn't your Microsoft account password. |
| **Choose privacy settings for your device** | One switch each for location, Find my device, diagnostic data, inking and typing, tailored experiences and advertising ID. Turning a switch off shares less with Microsoft. Windows works either way. Click **Accept** at the bottom when done (you may need to scroll or click **Next** first). |
| Offers for OneDrive backup, Microsoft 365, Game Pass and your phone | Optional extras. Each has a skip button, such as **Skip**, **No thanks** or **Not now** (the label differs by screen). |

Setup is finished when you reach the Windows desktop with the taskbar at the bottom.

> **Windows 11 setup:** Microsoft says Home and Pro for personal use need internet and a Microsoft account during setup, so have your Wi-Fi password ready. Windows 10 can still use a local account, usually by setting it up with the internet unplugged.

## Activating Windows
Go to **Settings** and search for **Activation** to see where you stand. To get there, press the **Windows key**, type `activation`, and press **Enter** to open **Activation settings**. On Windows 11 it's also under **Settings** ▸ **System** ▸ **Activation**; on Windows 10, **Settings** ▸ **Update & Security** ▸ **Activation**.

* **Went well:** the activation state reads **Active**, or says Windows is activated (the wording differs between Windows 10 and 11).
* **Not active:** see the cases below.

* **Same PC, same edition:** It should activate by itself once it's online. This works for Windows 11 on a Windows 10 PC that qualifies.
* **Says it isn't activated:** Connect to the internet and give it a little while. If it still doesn't activate, open the **Activation** page and click **Troubleshoot**, or enter your product key there.
* **New PC or new motherboard:** A big hardware change can stop a license from activating by itself. A retail license linked to your Microsoft account can usually be moved with **Troubleshoot** > **I changed hardware on this device recently**. A license that came with a prebuilt PC stays with that PC, so you'll need your own key. See [Move Windows to a New PC](https://github.com/ImmuneMoon/Move-Windows-to-a-New-PC#5-reactivate-windows) for how to check your license type and reactivate.

## Installing Your Apps With Ninite
Ninite is an all in one app installer for new pc setups!

1. On your new install, go to https://ninite.com/. Open Microsoft Edge (the blue and green wave icon on the taskbar, or press the **Windows key**, type `Edge`, and press **Enter**), click in the address bar at the top, type `ninite.com`, and press **Enter**. Edge may show some welcome screens first; you can skip them.
2. Check off the apps you want, like your browser, media player, and anything else on the list.
3. Click **Get Your Ninite** to download your custom installer.
4. Open the file and click **Yes** if Windows asks for permission. To find it, press **Windows key + E** to open File Explorer, click **Downloads** on the left, and double-click the file whose name starts with `Ninite`.
5. Let it finish. It installs everything for you, then you can close it.
   * **Went well:** the Ninite window says it's finished and lists each app as installed (unsure of the exact wording). Click **Close**.
   * **If an app shows as failed or skipped:** run the same file again. If it still fails, install that app from its own website.

Keep that file. Running it again later updates the same apps.

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
