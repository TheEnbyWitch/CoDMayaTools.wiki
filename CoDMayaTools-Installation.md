1) Download the latest version from the [releases section](https://github.com/Ray1235/CoDMayaTools/releases).

2) Unzip and copy the contents (CoDMayaTools.py, Updater.exe and the pycod folder) to:

```
<USER>\Documents\maya\<Your maya version>\scripts
```

![scripts dir](http://i.imgur.com/UZdXYN1.png)

3) Open usersetup.mel (create one if it doesn't exist) and paste this

```
python("import CoDMayaTools");
```

or simply rename the usersetup_example.mel to usersetup.mel if you do not have on.

4) Save and close the file and launch Maya

5) First-time config will occur. The plugin will ask you for your game's root directory and whether you'd like AutoUpdates.

6) You're all set! Be sure to visit this repo often for updates!