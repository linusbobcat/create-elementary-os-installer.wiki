Macs made before 2010s may have issues booting elementary OS/Linux USB drives using this app. Create elementary OS Installer will, as of v0.3 and higher, check whether the Mac is older than the following Mac models and give a warning:

- Macbook7,1 (Mid 2010)
- MacBook Pro7,1 (Mid 2010)
- MacBook Air3,1 (Late 2010)
- Mac Mini5,1 (Mid 2011)
- iMac13,1 (Late 2012)
- Mac Pro5,1 (Mid 2010)

## How to find out your Mac model
On OS X 10.10 and above, open the Apple menu and select ``About this Mac`` to compare it to the list.

On OS X Mavericks (10.9) and below, select ``More Info`` afterward selecting ``About this Mac``. Check the ``Model Identifier`` to compare it to the list.

## Options for Older Macs
There are three options for older Macs that don't normally allow booting USB drives out of the box:

- The [Mac Linux USB Loader](https://sevenbits.github.io/Mac-Linux-USB-Loader/) is an app that allows creating bootable USB installers on OS X. It supports many older Macs that Create elementary OS Installer doesn't. It's also a great alternative to this project in general.

- DVD based installers are incredibly reliable and should work on every Intel-based Mac with a DVD drive. External USB DVD drives are also supported. To burn elementary OS to a DVD, right click on the ISO file you downloaded and select "Burn elementaryos-freya-xx.xx.iso to Disc"

- A few older Macs might work when used in combination with [rEFInd](http://www.rodsbooks.com/refind/). Do note that this method is somewhat more advanced. 

## How did you generate this list?
The list was generated on three sources: 

- Bootcamp and its internal list of USB booting supported Macs
- Apple's list of firmware updates (everything equal or above EFI 2.0 should work)
- Intense Googling.

Although I found some Mac models below these requirements that may have success booting Linux/elementary OS USB drives, MacBook Pros from late 2008-2009 in particular, I kept the list on the safe side.