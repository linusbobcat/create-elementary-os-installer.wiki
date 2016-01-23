Create elementary OS Installer supports localization and will try to use the system language when available. Otherwise it will fallback to English.

##I'm currently moving the translations to Transifex, although PRs are still appreciated.

## Translating this project to your own language
If you're running elementary OS, any other Linux, or Windows, you can still contribute. 

### OS X is not required for this!

1. Fork the project
2. Find out your language code.
3. Edit the file in the folder ``appname.app/Contents/Resources/en.lproj/Localization.strings``. Substitute "en.lproj" for your own language code.
4. If another folder exists called ``appname.app/Contents/Resources/Yourlanguage.lproj/``, make sure to edit that as well.
5. Optional: Save the files as UTF-16 if possible.
6. Send in your pull request.

Note: Please translate the names of the app themselves, namely "Create elementary OS" and "Restore USB Drive" as well. I'll use that to create a translated plist so that the app will use the localized name in Finder.

Don't know how to use Git or Github? Feel free to make the changes, and email the files to ``linusbobcat (at) gmail (.) com``

## Testing Translations
Testing translations without creating or restoring elementary OS USBs' is easy as long as you have OS X. Just open any of the apps in Applescript, comment out the whole script, add the contents of ``language-tester.scpt``, and run the script. Do note that you can't make edit any translations while Applescript Editor/Script Editor is open as it won't pick up any of the changes made.


## Translation Status

ar

~~ca - Done~~

cs

da

~~de / German - Done~~

Dutch

el

~~en / English - Done~~

~~es_MX - Done~~

~~es / Spanish - Done~~

fi

~~fr / French - Done~~

he

hr

hu

id

Italian / it

Japanese

~~ko - Done~~

ms

no

pl

pt_BR - 1/2 *Restore USB Drive* still needs to be translated

pt_PT - 1/2 *Restore USB Drive* still needs to be translated

pt - 1/2 *Restore USB Drive* still needs to be translated

ro

ru - 1/2 *Restore USB Drive* still needs to be translated

sk

sv

th

tr

~~uk - Should be done?~~

vi

zh_CN

zh_TW