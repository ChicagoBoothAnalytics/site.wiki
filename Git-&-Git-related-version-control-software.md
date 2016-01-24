# `Git`

Git is the _de facto_ go-to solution for version control.

Go [__here__](http://git-scm.com/downloads) to download a graphical Git installer appropriate for your machine’s operating system (Mac / Windows).

Run the installer and follow its instructions to install the software:

- For Mac, the default options are all we need for configuring `Git`;

- For __Windows__:
    - select option "___Use Git from the Windows Command Prompt___" when asked about _"Adjusting your PATH environment"_;
    - after `Git` installation, please open your command-line terminal and run the following code: __`git config --system core.longpaths true`__;
    - note that `Git` on Windows comes with __`Git Bash`__, a command-line terminal environment that enables you to run Unix-style commands.


# `SourceTree`

Atlassian's __`SourceTree`__ is one of the best desktop apps for managing `Git` repositories online and offline.

- Go [__here__](http://www.sourcetreeapp.com) to download a graphical installer of `SourceTree` appropriate for your machine’s operating system (Mac / Windows);

- Run the installer and follow its instructions to install the software into a folder you prefer;

- Launch SourceTree after installation, follow the default recommended basic configurations, and log in with your GitHub account if you have one;

__Important Note for Windows Users__: make sure `SourceTree` uses the "system" `Git` software (and ___NOT___ its own "embedded" `Git` software), by:
 
- Installing `Git` as instructed above; and

- In `SourceTree`, adjust the following setting: go to _**Tools** > **Options** > **Git** > **Git Version**_  and select "**Use System Git**".
