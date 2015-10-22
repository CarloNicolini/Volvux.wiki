# Wiki per Volux
# FATTO
1. Installato Visual Studio 2013 Community per avere i link a Qt5.5 (linkano a msvc2012)
2. Visual Studio 2010 non compila correttamente FreeGLUT, abbandonarlo.

# TODOLIST
1. Detect the source file where **unaligned assert** comes http://eigen.tuxfamily.org/dox/group__TopicUnalignedArrayAssert.html and try to fix it moving member variables to pointers initialized in the **.cpp**.
2. Compilare su OSX con clang.
3. Include ALP and SMI on Win32 to compile correctly.
4. Redesign the UI
5. Reinclude BalanceFactor but possibly without boost dependencies (remove boost and its functors for the special DeBrujin randomization procedure).


# TODOLIST WINDOWS
1. Fixare dipendenze da Qt5, capire il motivo di `Application failed to start because it could not find or load the QT platform plugin “windows”` http://stackoverflow.com/questions/21268558/application-failed-to-start-because-it-could-not-find-or-load-the-qt-platform-pl

