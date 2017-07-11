Build steps for windows
=======================

1. Download visual studio 2010 from `https://my.visualstudio.com/Downloads?q=visual%20studio%202010`
2. Download qt 4.8.6 from `https://download.qt.io/archive/qt/4.8/4.8.6/qt-opensource-windows-x86-mingw482-4.8.6-1.exe`
3. Download mingw32 4.8 build toolset from `https://excellmedia.dl.sourceforge.net/project/mingw-w64/Toolchains targetting Win32/Personal Builds/mingw-builds/4.8.2/threads-posix/dwarf/i686-4.8.2-release-posix-dwarf-rt_v3-rev3.7z`
4. Download merge tool from https://github.com/MPExtended/MPExtended/blob/master/Libraries/Installer/Microsoft_VC100_CRT_x86.msm and paste to folder `C:\Program Files (x86)\Common Files\Merge Modules`
5. Download `mingwm10.dll` from `https://www.dllme.com/dll/files/mingwm10_dll.html` and paste to qt `bin` folder.
6. Download wix 3.8 from `https://wix.codeplex.com/releases/view/115492`
7. clone branch `v1.8.8-stable`
8. Open file `ZeroconfService.h` and add `#include <stdint.h>` before `#include "ZeroconfServer.h"` line.
9. Open git clone folder and open file `src\setup\win32\Include.wxi` and define `<?define QtPath="C:\Qt\4.8.6\bin" ?>` path to your relevant path.
10. Now open shell and execute below command 

```
hm conf -g1
hm build 
hm package win
```

### Things to remember

The project was ment to build with qt 4.6.2 version, but for that we need mingw32 4.4 compile toolset which is not available currently on mingw32.org, so we follow step 5 and 8. 

And project has to build with visual studio 2010 professional edition, but due to license issue we use visual studio 2010 Express edition, so we follow step 4.

!Thanks