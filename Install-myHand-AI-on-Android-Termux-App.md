# Install myHand AI on Android Termux App

This wiki page describes how to install Termux App, Termux App API and myHand.ai on Android

There may be different ways to install Termux App, we share briefly below what we tested fine.

1. Allow Chrome to install apk package file

* Open 'Settings > Apps > Social app access > Install unknown apps' (alternately, search for 'Install unknown apps' in 'Settings')

![SpecialAppAccess](https://github.com/eliranwong/myHand.ai/assets/25262722/8347ff75-33be-4b35-8bc5-e6b5259f976d)

* Select 'Chrome' and turn on 'Allow from this source'

![AllowChrome](https://github.com/eliranwong/myHand.ai/assets/25262722/3a2103e7-6b33-476d-8bbc-a9c25859ed04)

Remarks: We will turn off this option later for security reasons.

2. Install Termux App

* Open https://github.com/termux/termux-app/releases in Chrome browser

* Select and download the apk package file that ends with "*_universal.apk"

* Open and install the file with Chrome after download is finished.

3. Setup Termux Repo

* Launch Termux App and run:

> pkg install root-repo x11-repo

> pkg upgrade

4. Setup Termux Storage

Run 'termux-setup-storage' on Termux app and grant permissions when the dialog pops up. This will create a $HOME/storage directory with symlinks to respective paths of sdcard(s).

> termux-setup-storage

Read more at https://wiki.termux.com/wiki/Sharing_Data

5. Install Termux:API app

* Open https://github.com/termux/termux-api/releases in Chrome browser

* Select and download the apk package file that ends with "*.apk"

* Open and install the file with Chrome after download is finished.

6. Install termux-api package

* Run on Termux App:

> pkg install termux-api

7. Turn off 'Allow from this source' for 'Chrome'

At this point, we finished downloading and installing apk files with Chrome, we can now turn off 'Allow from this source' for 'Chrome'.

* Open 'Settings > Apps > Social app access > Install unknown apps' (alternately, search for 'Install unknown apps' in 'Settings')

* Select 'Chrome' and turn off 'Allow from this source'

8. Install Basic Packages on Termux

* Run on Termux App:

> pkg install which git python rust binutils libxslt libjpeg-turbo libpng build-essential clang make pkg-config curl wget lynx w3m elinks vlc xclip xsel vim libxml2 libxslt python-apsw nano micro

Remarks: some packages above are required for installing some packages, e.g. rust is required for installing tiktoken on Termux

9. Download and Set up myHand.ai

* Run on Termux App:

> git clone https://github.com/eliranwong/myHand.ai

> cd myHand.ai

> python -m venv venv

> python myHand.ai

It takes some time in the first run, as it install required packages automatically.

After myHand.ai is launched, run in myHand.ai input:

- Enter 'ChatGPT API key' (read https://github.com/eliranwong/myHand.ai/wiki/ChatGPT-API-Key)

- Enable Termux API integration

To enable Termux API Integration:

* run a blank entry to open up "actions"

* select "change Termux API Integration"

* select "enable"

Exit myHand.ai by pressing key combo 'ctrl+q' or running:

> .quit

New changes are saved on exit.

10. Run myHand.ai

> cd myHand.ai

> python myHand.py

You may set up an alias 'myhand' to run myHand.ai quickly:

On Termux app, run:

> cd

> micro .bashrc

Enter the following line at the end of the file:

> alias myhand="python ~/myHand.ai/myHand.py"

save and close the file by pressing 'ctrl+s', followed by 'ctrl+q'

With alias setup, simply run the alias to launch myHand.ai

> myhand