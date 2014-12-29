In order to build a GTK+ based application for Android, you should:

1. Download [Android Studio](http://developer.android.com/sdk/index.html)/SDK and [Android NDK](https://developer.android.com/tools/sdk/ndk/index.html) (version r10c is recommended, r10d causes crashes in _cairo_ sometimes)

2. pull the latest sources from this repo. 

3. run `python clibs/getLibs.py`. This command downloads all the necessary library sources from their original locations.
On Windows Python2.7 can be found inside NDK distribution: %NDK_ROOT%/prebuilt/windows-x86_64/bin/python2.7.exe

4. 