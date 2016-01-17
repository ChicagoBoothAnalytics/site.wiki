# __`R` Installation__

Go [__here__](http://cran.r-project.org) to download a graphical installer of the latest `R` version (__at least v3.2.2__) appropriate for your machine’s

* processor (32-bit / 64-bit), and
* operating system (Mac / Windows).

Run the installer and follow its instructions to install the software into a folder you prefer.

It is preferred that the `R` installation folder path __DO NOT CONTAIN BLANK SPACES__, _e.g._, `/Applications/R-3.2.3` or `C:/Applications/R-3.2.3`, because spaces occasionally cause bugs in dependent open-source software packages.


## _Extra Steps for Windows Users Only_

Windows users need one extra step to make sure you can run the command __`Rscript.exe`__ from the command-line terminal.

- Go to ___Control Panel___ > ___System___ > ___Advanced System Settings___ > ___Environment Variables___, look under the ___System Variable___ section for the variable __`Path`__, and append the following path to the existing text:

    __`;<Your R Installation Folder>/bin`__
    
    (note that there should be a semi-colon (__`;`__) separating the existing path and the appended path, and that there must be no space between that semi-colon and the appended path)

- Open the Windows command-line terminal via, enter the following command and verify that it returns the folder path containing the __`Rscript.exe`__ file:

    __`where Rscript`__


# `Rtools` Installation

`Rtools` comprises a set of supporting software necessary for installing several advanced `R` packages.

In the same navigation flow you've gone through the obtain your `R` graphical installer, you would have seen a link to obtain a graphical installer for `Rtools`. Follow that link to download and run a latest `Rtools` installer appropriate for your machine's operating system (Mac / Windows).

Again, install `Rtools` into a __folder path with NO SPACES__, _e.g._, `/Applications/Rtools` or `C:/Applications/Rtools` to avoid bugs.
