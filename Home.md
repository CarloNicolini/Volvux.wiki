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