# Wiki per Volux
# THINGS DONE
1. Installed Visual Studio 2013 Community to correctly link Qt5.5 (msvc2012)
2. Visual Studio 2010 doesn't compile correctly FreeGLUT, abandoned.
3. Fixed error MSB8031

# TODOLIST
1. Implement correctly the back button for the Calibration Widget, so that it stops the projection.
2. Include SMI
3. Change ui of VolvuxMainWindow in order to adapt it to the new ui


OLD

1. Detect the source file where **unaligned assert** comes http://eigen.tuxfamily.org/dox/group__TopicUnalignedArrayAssert.html and try to fix it moving member variables to pointers initialized in the **.cpp**.
    Avviene nella funzione `VolumetricSurfaceIntersection.cpp:109` e viene prodotto a sua volta nella `VolumetricExpWidget::initializeGL`.

3. Include ALP and SMI on Win32 to compile correctly.
4. Redesign the UI
5. Reinclude BalanceFactor but possibly without boost dependencies (remove boost and its functors for the special DeBrujin randomization procedure).


# TODOLIST WINDOWS
1. Fixare dipendenze da Qt5, capire il motivo di `Application failed to start because it could not find or load the QT platform plugin “windows”` http://stackoverflow.com/questions/21268558/application-failed-to-start-because-it-could-not-find-or-load-the-qt-platform-pl.
2. To fix the `freeglut.dll missing` check http://stackoverflow.com/questions/7747857/in-cmake-how-do-i-work-around-the-debug-and-release-directories-visual-studio-2

# TIPS:
1. Includere nella cartella `build/Debug` la copia di `platforms` che si trova in `C:\Qt\5.5\msvc2012` che contiene le `qwindows.dll` ed altre sminchionate del genere.

# BUILDING WITH VISUAL STUDIO 2013 - Common errors and how to fix them

1. If you get the error: `Error	1	error MSB8031: Building an MFC project for a non-Unicode character set is deprecated. You must change the project property to Unicode or download an additional library. See http://go.microsoft.com/fwlink/p/?LinkId=286820 for more information.` You can fix it clicking on the properties of your project (ALT+Enter) -> `Configuration Properties -> General -> Project Defaults -> Character Set`  and change it to `Use Unicode Character Set`

2. If after building `freeglut.dll is missing`, go to freeglut -> `Properties -> Configuration Properties -> General -> Output Directory` and change it to your main project debug folder.

3. If you get the error `This application failed to start because it could not find or load the Qt Platform plugin Windows` copy/paste the platform folder that you find in `Qt/yourVersionofQt/yourCompiler/plugins/platforms` into your building folder.

4. If you get the error `Error	14	error LNK1107: invalid or corrupt file: cannot read at 0x2C8 \libs\drivers\SMI\IntegMotorInterface.dll` go to volvux -> `Properties -> Configuration Properties -> Linker -> Input -> Additional Dependencies` click `Edit` and delete `..\..\libs\drivers\SMI\IntegMotorInterface.dll`


