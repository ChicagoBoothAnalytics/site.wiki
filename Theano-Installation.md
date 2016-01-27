__`Theano`__ is a `Python` library that enables using a compatible GPU (Graphical Processing Unit) of the computer for numerical computation, which is far superior in performance terms to computation by the computer’s CPU (Central Processing Unit).
- __Currently, the most, if not only, effectively `Theano`-supported GPUs are those by NVIDIA__;
- Even if your machine do not have an NVIDIA graphics card, `Theano` is still useful in compiling complex calculations down to highly efficient C / C++ or machine code that can execute very fast.
￼￼￼
Because of its huge performance-boosting benefits, `Theano` is prominent in extremely data-intensive, large-scale Machine Learning applications such as those in cutting-edge Neural Networks-based Deep Learning.

Having said that, `Theano` is still very young (_"young"_ = nice word for _"buggy"_) and its setup, configuration and usage demand a high degree of risk-taking and perseverance. :( _(It helps if you are good with your friends and hence enjoy good karma)_


# `Theano` Installation and Configuration on Mac

You may refer to the `Theano` installation and configuration guide for Mac [__here__](http://deeplearning.net/software/theano/install.html#mac-os).

Appropriate steps vary from machine to machine. Consult ___Dr. Google___ and ___Prof. Stack Overflow___ whenever you get stuck. In our own experience, the recommended key steps include:

1. Install the [__`Anaconda Python` v2.7__ distribution](https://github.com/ChicagoBoothAnalytics/site/wiki/Anaconda-Python-Installation);

2. Install the __`CLang` compiler__ through installing the __`XCode` app VERSION 6.2__ from the [Apple Developer site](http://developer.apple.com/downloads) and running `XCode` once to install its command-line tools;
    - _if you have `Xcode` version >6.2, uninstall / delete it and install v6.2_;
    - copy the app to the __`/Applications`__ folder and rename it "__`Xcode_6.2.app`__";

3. Install the [__CUDA graphics driver and toolkit v7.5__](http://developer.nvidia.com/cuda-downloads) from NDIVIA in order to use the GPU to perform numerical computation;
    - CUDA Toolkit installation manual [here](http://developer.download.nvidia.com/compute/cuda/7.5/Prod/docs/sidebar/CUDA_Installation_Guide_Mac.pdf);
    - add the following to the __`.bash_profile`__ file in your home folder:
        - __`export PATH=/Developer/NVIDIA/CUDA-7.5/bin:$PATH`__
        - __`export DYLD_LIBRARY_PATH=/Developer/NVIDIA/CUDA-7.5/lib:$DYLD_LIBRARY_PATH`__

4. Copy the **`.theanorc`** file in the **_[Your Course Repository Folder]_/Computing/Python/Theano/Mac** folder to the **/*[Your Username]*/** home folder, customize the copied file (NOT the original file) according to the comments, and save it
6. Restart your machine for changes to take effect

One common source of error in setting up Theano on Mac concerns the BLAS (Basic Linear Algebra Subprograms) libraries
* Refer [**here**](http://deeplearning.net/software/theano/install.html#troubleshooting-make-sure-you-have-a-blas-library) for some troubleshooting guidance on this issue

Verification steps:

Run the **`TheanoTestScript.py`** file in the ***[Your Course Repository Folder]*/Computing/Python/Theano/** folder, either via your Python IDE or through the terminal, and verify that it completes successfully, giving your a comparison of speeds between NumPy and Theano
- if your machine does not have a compatible GPU, the two speeds should be similar
- if your machine does have a compatible GPU, for this small test, the Theano time may be _slower_ than the NumPy time because of data transfer overhead from and to the GPU; Theano saves time for much larger operations


# `Theano` Installation and Configuration on Windows

You may refer to the Theano installation and configuration guide for Windows [__here__](http://deeplearning.net/software/theano/install_windows.html).

Appropriate steps vary from machine to machine. Consult ___Dr. Google___ and ___Prof. Stack Overflow___ whenever you get stuck.

In the Teaching Assistants’ own experience, the recommended key steps include:

1. Install the [__`Anaconda Python` v2.7__distribution](https://github.com/ChicagoBoothAnalytics/site/wiki/Anaconda-Python-Installation);
2. Install the __`MinGW`__ and __`LibPython`__ `Python` packages by running the following command in a command-line terminal window: __`conda install MinGW LibPython`__;
3. Find and install [__Visual Studio Community 2013__](http://www.visualstudio.com/downloads/download-visual-studio-vs);
    _ _do __NOT__ install the 2015 version, which is not compatible with the CUDA software below_;
4. Install the [__CUDA graphics driver and toolkit v7.5__](http://developer.nvidia.com/cuda-downloads) from NDIVIA in order to use the GPU to perform numerical computation;
6. Install a __GNU C Compiler (GCC)__ such as [__this__](http://tdm-gcc.tdragon.net)
9. Copy the __`.theanorc`__ file under ***[Your Course Repository Folder]*/Computing/Python/Theano/Windows/** folder to **C:/Users/*[Your Windows User Name]*/.theano/** folder, customize the copied file (NOT the original file) according to the comments, and save it
￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼
Verification steps: open your ***CygWin terminal**and:

* run **`where gcc`** and verify that the path to your GCC installation’s `gcc.exe` file appears
* run **`where nvcc`** and verify that the path to your CUDA installation’s `nvcc.exe` file appears
* run the **`TheanoTestScript.py`** file under ***[Your Course Repository Folder]*/Computing/Python/Theano/**, either via your Python IDE or through the terminal, and verify that it completes successfully, giving your a comparison of speeds between NumPy and Theano
    - if your machine does not have a compatible GPU, the two speeds should be similar
    - if your machine does have a compatible GPU, for this small test, the Theano time may be _slower_ than the NumPy time because of data transfer overhead from and to the GPU; Theano saves time for much larger operations
￼￼
￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼￼
#￼Theano Configurations *[for info only]*

Theano has a large number of configuration levers, the most common of which are discussed [**here**](http://deeplearning.net/software/theano/library/config.html).

You do not need to pay attention to those for this course.
