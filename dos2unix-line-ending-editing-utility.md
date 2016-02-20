Several advanced scripts provided by the Chicago Booth Analytics Club need to be Unix-compliant, and this requires a utility to convert Windows-style line-endings in text files to those of the Unix style.


# Mac

Install `dos2unix` on Mac is easy with the [`MacPorts`](https://github.com/ChicagoBoothAnalytics/site/wiki/MacPorts-package-manager-for-Mac) package management system.

With `MacPorts` installed, you can install `dos2unix` by running command: __`sudo port install dos2unix`__. 


# Windows

Go [__here__](http://waterlan.home.xs4all.nl/dos2unix.html) to download a zipped installation of `dos2unix` for Windows, appropriate for your Windows machine's processor (32-bit / 64-bit).

- look under a section named ___Binaries, English only___ to find such zipped files to download

Unzip the installation and move the unzipped folder to a location you prefer.

Go to ___Control Panel___ > ___System___ > ___Advanced System Settings___ > ___Environment Variables___, look under the ___System Variable___ section for the variable __`Path`__, and append the following path to the existing text:

- __`;<Your dos2unix Installation Folder>/bin`__

Verify by launching a new command-line terminal window and run command: __`where dos2unix`__, which should show the path to the relevant executable file.
