Create elementary OS Installer supports localization and will try to use the system language when available. Otherwise it will fallback to English.

Translations are done via Transifex. Start translating [here](https://www.transifex.com/create-elementary-os-installer/create-elementary-os-installer/). You do not require OS X in order to contribute!

(I still have a few things to do before I can accept any translations, although I'll be happy to add you as a contributor on Transifex.)

### Translation Notes
(Add stuff here)

## Testing Translations
Testing translations without creating or restoring elementary OS USBs' is easy as long as you have OS X. Just open any of the apps in Applescript, comment out the whole script, add the contents of ``language-tester.scpt``, and run the script. Do note that you can't edit any translations while Applescript Editor/Script Editor is open as it won't pick up any of the changes made.