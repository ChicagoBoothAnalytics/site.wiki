[`Julia`](http://julialang.org) is a new, increasingly popular scientific computing language, combining friendly syntaxes like those of `Matlab` / `Octave` and a powerful compiler that achieves performance in the order of `C` / `C++`.

Go [__here__](http://julialang.org/downloads) and download a compressed copy of the __`Julia` + `Juno` IDE Bundle__ appropriate for your machine's

- operating system (Mac / Windows); and
- processor (32-bit / 64-bit).

Unpack / unzip the downloaded compressed file and move the unpacked / unzipped folder to a location of your choice on your computer. __NOTE: your eventual `Julia` folder path SHOULD NOT CONTAIN SPACES__; that would help avoid bugs.

Then you need to add the path to the folder containing your `Julia` executable files to your system `PATH` so that your computer knows where to find them:

- __Mac__:
    - locate the __`.bash_profile`__ file in your home folder 
    - open the __`.bash_profile`__ file in a text editor
    - add the following line: __`export PATH="<path to your Juno.app folder>/resources/app/julia/bin:PATH"`__
    - save the __`.bash_profile`__ file and exit the text editor
    - launch a new command-line terminal window and verify by running command: __`which julia`__, which should return the path to the `julia` executable file.

- __Windows__:
    - Go to ___Control Panel___ > ___System___ > ___Advanced System Settings___ > ___Environment Variables___, look under the ___System Variable___ section for the variable __`Path`__, and append the following path to the existing text: __`;<path to your Julia folder>/resources/app/julia/bin`__;
    - launch a new command-line terminal window and verify by running command: __`where julia`__, which should return the path to the `julia.exe` executable file.
