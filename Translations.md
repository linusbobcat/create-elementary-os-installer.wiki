Create elementary OS Installer supports localization and will try to use the system language when available. Otherwise it will fallback to English.

Translations are done via Transifex. Start translating [here](https://www.transifex.com/create-elementary-os-installer/create-elementary-os-installer/). You do not require OS X in order to contribute!

(I still have a few things to do before I can accept any translations, although I'll be happy to add you as a contributor on Transifex.)

## Translation Notes
Please read these notes carefully before translating.

### App Names
**Some** app names need to be translated, this includes:
- "Create elementary OS Installer"
- "Restore USB Drive"
- "Disk Utility", however be sure to use the actual name of it as given by Apple. Use Google to find out what it is if you don't have access to OS X.

Do not translate "elementary OS" obviously. Don't translate any other name either.

### About Quotation marks and Guillemets (« »)
Quotations have to be escaped, like so "\"this is a translation,\" said Linus". Applescript will treat the line in quotations as a string, while the quotations with a bash slash before are treated as a normal character.

Guillements are treated as normal characters and don't need to be escaped.

There are a few translation strings that literally only contain a quotation mark. If your language needs guillemets instead, do replace them.

### Translating Buttons
Applescript apparently doesn't like having multi-worded buttons in translations. Try to make everything into one string.

### Ellipses
Use the proper ellipse symbol, "…" instead of three dots or periods.

### NonZeroErrorWarning
Seriously, do not translate this. Just leave it the way it is. Linus will translate this himself.

### LocalizedUSBDriveName
This is the default name that "Restore USB Drive" will use for the resulting USB drives. If the text ends up using Unicode characters, do not translate it. This is unfortunately a technical limitation.

## Testing Translations
Testing translations without creating or restoring elementary OS USBs' is easy as long as you have OS X. Just open any of the apps in Applescript, comment out the whole script, add the contents of ``language-tester.scpt``, and run the script. Do note that you can't edit any translations while Applescript Editor/Script Editor is open as it won't pick up any of the changes made.