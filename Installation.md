There are two ways to install DKLang: run the build_all.bat file in the Packages folder or do it manually:

1. Unpack the package files into a directory.
1. Start the Delphi IDE.
1. Open Pakcages\LibSuffix.inc and make sure there is an entry for the version of Delphi you are installing to. Add it if necessary.
1. Open the runtime package: Packages\dklang.dpk.
1. Compile it for each platform that you might want it for. In other words, compile once each for: Win32, Win4, OSX, Android, iOS Device, & iOS Simulator by selecting the platform and compiling each in turn.
1. Open the design time package: Packages\dcldklang.dpk.
1. Compile it.
1. Install it. The IDE should report that 2 components were installed.
1. Close the files (don't save the changes if any).
1. Add the path to DKLang.pas to the IDE library path. 