Several advanced scripts provided by the Chicago Booth Analytics Club need to be Unix-compliant, and this requires a utility to convert Windows-style line-endings in text files to those of the Unix style.

Go [__here__](http://waterlan.home.xs4all.nl/dos2unix.html) to download a zipped installation of `dos2unix` for Windows, appropriate for your Windows machine's processor (32-bit / 64-bit).

Unzip the installation and move the unzipped folder to a location you prefer.

Go to ___Control Panel___ > ___System___ > ___Advanced System Settings___ > ___Environment Variables___, look under the ___System Variable___ section for the variable __`Path`__, and append the following path to the existing text:

- __`;<Your dos2unix Installation Folder>/bin`__
