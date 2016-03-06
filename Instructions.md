If you're using a recent Mac that was made within a few years ago, this should work. Older Intel Macs don't support booting Linux from USB drives without a complicated GRUB configuration. The [Mac Linux USB Loader](https://github.com/SevenBits/Mac-Linux-USB-Loader) should help with creating bootable USB installers with Macs older than the ones below and is a great option to use overall. Alternatively, create a DVD based installer instead. Please report any mistakes in this list, although please don't create bug reports of this not working if your Mac is below the system requirements. *Create elementary OS Installer* v0.3 should warn if the Mac isn't supported.

Only the following Macs are known to be capable of starting up elementary OS/Linux from a USB drive natively. A few older Macs might work in combination with rEFInd.

- Macbook7,1 (Mid 2010) or newer
- MacBook Pro7,1 (Mid 2010) or newer
- MacBook Air3,1 (Late 2010) or newer
- Mac Mini5,1 (Mid 2011) or newer
- iMac13,1 (Late 2012) or newer
- Mac Pro5,1 (Mid 2010) or newer

Then, follow the instructions below:

- (Semi-optional) Find out what Mac you have. Open the Apple menu and select "About this Mac". In OS X Mavericks and below, select "More Info" afterwards. Check the "Model Identifier" to see whether or not your Mac is supported.

- (semi-optional) Make sure you have all firmware updates installed. To check for available updates, open the Apple Menu and select either "Software Update…" or "App Store…" Make sure to install any updates labeled with "Firmware" and "Boot Camp". Updates to OS X itself also sometimes include firmware updates, so it's advised to install those too.

- [Download](https://github.com/linusbobcat/create-elementary-os-installer/releases) the latest version and unarchive it.

- Select the elementary OS ISO file you downloaded

![](https://raw.githubusercontent.com/linusbobcat/create-elementary-os-installer/master/Screenshots/Select%20File.png)

- Select the USB drive you wish to use and confirm you want to use it. It will wipe the **entire** disk, not just the partition it references.

![](https://raw.githubusercontent.com/linusbobcat/create-elementary-os-installer/master/Screenshots/Select%20Drive.png)
![](https://raw.githubusercontent.com/linusbobcat/create-elementary-os-installer/master/Screenshots/Drive%20Warning.png)

- Wait. Grab a cup of coffee or watch cat videos while the disk is being written. On OS X Mavericks and below, no progress is shown. On OS X Yosemite and above, an undetermined progress bar is shown.

![](https://raw.githubusercontent.com/linusbobcat/create-elementary-os-installer/master/Screenshots/progress%20bar.png)

- Enjoy your Installer. The resulting drive will work on the Macs listed above, and any PC capable of booting USB drives.

![](https://raw.githubusercontent.com/linusbobcat/create-elementary-os-installer/master/Screenshots/notification.png)

![](https://raw.githubusercontent.com/linusbobcat/create-elementary-os-installer/master/Screenshots/Success.png)

![](https://raw.githubusercontent.com/linusbobcat/create-elementary-os-installer/master/Screenshots/diskunreadable.png)

- You might get a warning that the resulting USB drive cannot be read. This is normal. If you choose to initialize it, it will be erased.

(Note: the UI text might differ from shown.)

## Administrative Privileges
This app requires administrative privileges because of the use of dd.

## Restoring USB Drives

On OS X Yosemite and below, open Disk Utility and choose the "Partition" or "Erase" function. If you've stopped the app while it was busy writing the disk, Disk Utility might refuse to reformat it the first time. If this happens, wait a few minutes and try again. If it still doesn't work after then, keep trying at least 5 times. It might be wise to play around with partitioning it using "free space" as the partition type.

There's a bug in El Capitan and above that prevents Disk Utility from restoring drives. In the meantime, use the included "Restore USB Drive" tool. This should also work on partial-dded disks as long as it mounts.