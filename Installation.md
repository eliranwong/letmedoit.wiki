# Install a Supported Python Version

https://github.com/eliranwong/letmedoit/wiki/Install-a-Supported-Python-Version

# Install

## Install with pip

We have distributed four packages for this project, they are "letmedoit", "myhand", "cybertask" and "taskwiz".

To install, e.g.

> pip install --upgrade letmedoit

> letmedoit

Tips: You can [change the assistant's name](https://github.com/eliranwong/letmedoit/wiki/Change-Assistant-Name) regardless of the package you choose to install. For example, the "myhand" package is designed to showcase this flexibility.

# Install with pip and venv

Recommendation: We recommend installing the "LetMeDoIt AI" assistant with a virtual environment. This will ensure that the code execution feature can installnew packages to enhance its functionalities. By installing the assistant in a virtual environment, the installed packages will remain independent from others.

## macOS / Linux Users

> python3 -m venv letmedoit

> source letmedoit/bin/activate

> pip install --upgrade letmedoit

> letmedoit

## Windows Users

Remarks: On Windows, Microsoft Visual C++ 14.0 or greater is required. Get it with "Microsoft C++ Build Tools": https://visualstudio.microsoft.com/visual-cpp-build-tools/

1. Download Visual Studio Installer from https://visualstudio.microsoft.com/visual-cpp-build-tools/

2. Install "Desktop development with C++

<img width="960" alt="image" src="https://github.com/eliranwong/letmedoit/assets/25262722/8ebfb7cb-b4f8-45d7-8031-e355ba9f2474">

3. Launch terminal application to install python package "letmedoit"

> python -m venv letmedoit

> .\letmedoit\Scripts\activate

> pip install --upgrade letmedoit

> letmedoit

# Command Line Interface (CLI)

> letmedoit # launch LetMeDoIt AI

> letmedoit "Hi!" # launch LetMeDoIt AI with default entry "Hi!"

> letmedoit -r "Hi!" # launch LetMeDoIt AI and run default entry "Hi!"

> etextedit # launched built-in text editor eTextEdit

> etextedit "file.txt" # open "file.txt" with built-in text editor eTextEdit

> autoassist # launch a simple chat built on "AutoGen Assistant"

> automath # launch a simple chat built on "AutoGen MathChat"

> autoretriever # launch a simple chat built on "AutoGen Retriever"

> autoteachable # launch a simple chat built on "AutoGen Teachable"

More ...

> myhand # launch "MyHand Bot" if package "myhand" is installed

> cybertask # launch "CyberTask AI" if package "cybertask" is installed

> taskwiz # launch "TaskWiz AI" if package "taskwiz" is installed

Remarks: "myhand", "cybertask" and "taskwiz" support the same arguments as "letmedoit"

# Setup of Multiple Assistant on the Same Device

https://github.com/eliranwong/letmedoit/wiki/Setup-of-Multiple-Assistants

# Quick Quide

https://github.com/eliranwong/letmedoit/wiki/Quick-Guide

## Android Users

Read https://github.com/eliranwong/letmedoit/wiki/Android-Support
