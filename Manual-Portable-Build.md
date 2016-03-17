## EmulationStation

First download emulationstation from [**HERE**](http://emulationstation.org/downloads/releases/emulationstation_win32_latest.zip)

http://emulationstation.org/#download

create a folder called `emulationstation` in your USB drive or external harddrive and extract the zip file into the `emulationstation` folder you just created.

### Missing DLLs:

When you try to start emulationstation you may have errors saying you are missing DLL's- the links below should cover for the major missing dlls. save them in the `emulationstation` folder. 

**msvcp120.dll**

32 Bit: [Download](http://download.dll-files.com/fd5cabbe52272bd76007b68186ebaf00/msvcp120.zip?0XGeSAYDdS)

64 Bit: [Download](http://download.dll-files.com/46060c35f697281bc5e7337aee3722b1/msvcp120.zip?0XGeSAYDdS)

**msvcr120.dll**

32 Bit: [Download](http://download.dll-files.com/034ccadc1c073e4216e9466b720f9849/msvcr120.zip?0XGeSAYDjO)

64 Bit: [Download](http://download.dll-files.com/9c861c079dd81762b6c54e37597b7712/msvcr120.zip?0XGeSAYDjO)

**D3DX9_43.dll**

32 Bit: [Download](http://download.dll-files.com/86e39e9161c3d930d93822f1563c280d/d3dx9_43.zip?0XGeSAYEeQ)

64 Bit: [Download](http://download.dll-files.com/7160fc226391c0b50c85571fa1a546e5/d3dx9_43.zip?0XGeSAYEeQ)

### Batch Launch Scripts

**Launch Portable (Windowed).bat**
```
set HOME=%~dp0
emulationstation.exe --windowed --resolution 1280 720
```

**Launch Portable (Fullscreen).bat**

```
set HOME=%~dp0
emulationstation.exe
```

### EmulationStation Configs

You can copy a preset filesystem for your roms provided by the github repo [HERE](https://github.com/Omnija/Portable-Gaming-Environment/archive/master.zip)

merge the `.emulationstation` folder previously created.

### RetroArch

You can either download the stable version from [HERE](http://buildbot.libretro.com/stable/1.3.2/windows/)

For the stable version you can just use the online core updater in retroarch to get your cores.

Or you can download the latest nightly build [**HERE**](http://buildbot.libretro.com/nightly/) be sure to choose **RetroArch_full.7z**

for the nightly build you can either use the online core updater within retroarch or you can download the cores from [**HERE**](http://buildbot.libretro.com/nightly/windows/x86_64/latest/)

Once you have retroarch downloaded you'll create a folder

```
.emulationstation\systems\retroarch
``` 
(Note that the I:\ can be any letter value and it may vary for your setup.)

and extract retroarch into that folder.

If you manually download the cores you'll need to place them here:
```
.emulationstation\systems\retroarch\cores
```

Remember for windows:

x86_64= 64 bit

x86= 32 Bit