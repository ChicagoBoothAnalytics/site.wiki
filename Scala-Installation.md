[`Scala`]() is a powerful programming language combining functional programming and object-oriented programming. `Scala` is known for very high performance and is widely used in building large-scale distributed computing frameworks.

Go [__here__](http://www.scala-lang.org/download) to download a copy of `Scala` appropriate for your computer. Unpack / unzip the downloaded compressed file, and move the unpacked / unzipped folder to a location of your choice.

Then you need to add the path to the folder containing your `Scala` executable files to your system `PATH` so that your computer knows where to find them:

- __Mac__:
    - locate the __`.bash_profile`__ file in your home folder 
    - open the __`.bash_profile`__ file in a text editor
    - add the following line: __`export PATH="<path to your Scala folder>/bin:PATH"`__
    - save the __`.bash_profile`__ file and exit the text editor
    - launch a new command-line terminal window and verify by running command: __`which scala`__, which should return the path to the `scala` executable file.

- __Windows__:
    - Go to ___Control Panel___ > ___System___ > ___Advanced System Settings___ > ___Environment Variables___, look under the ___System Variable___ section for the variable __`Path`__, and append the following path to the existing text: __`;<path to your Scala folder>/bin`__;
    - launch a new command-line terminal window and verify by running command: __`where scala`__, which should return the path to the `scala.bat` executable file.
