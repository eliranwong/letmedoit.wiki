# Install LetMeDoIt AI on Android Termux App

This wiki page describes how to install Termux App, Termux App API and LetMeDoIt AI on Android

There may be different ways to install Termux App, we share briefly below what we tested fine.

1. Allow Chrome to install apk package file

* Open 'Settings > Apps > Social app access > Install unknown apps' (alternately, search for 'Install unknown apps' in 'Settings')

![SpecialAppAccess](https://github.com/eliranwong/myhand/assets/25262722/8347ff75-33be-4b35-8bc5-e6b5259f976d)

* Select 'Chrome' and turn on 'Allow from this source'

![AllowChrome](https://github.com/eliranwong/myhand/assets/25262722/3a2103e7-6b33-476d-8bbc-a9c25859ed04)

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

> pkg install which git python rust binutils libxslt libjpeg-turbo libpng build-essential clang make pkg-config curl wget lynx w3m elinks vlc xclip xsel vim libxml2 libxslt python-apsw nano micro python-numpy matplotlib

Remarks: some packages above are essential for installing letmedoit dependencies, e.g. package 'rust' is required for installing python packages 'openai' 'tiktoken' on Termux

9. Download and Set up LetMeDoIt AI

* Run on Termux App:

> cd

> mkdir apps

> cd apps

> python -m venv --system-site-packages letmedoit

> source letmedoit/bin/activate

> pip install letmedoit_android

> letmedoit

It takes some time in the first run, as it install required packages automatically.

After LetMeDoIt AI is launched, run in LetMeDoIt AI input:

- Enter 'ChatGPT API key' (read https://github.com/eliranwong/myhand/wiki/ChatGPT-API-Key)

- Enable Termux API integration

To enable Termux API Integration:

* run a blank entry to open up "actions"

* select "change Termux API Integration"

* select "enable"

Exit LetMeDoIt AI by pressing key combo 'ctrl+q' or running:

> .quit

New changes are saved on exit.

10. Run LetMeDoIt AI

> letmedoit
