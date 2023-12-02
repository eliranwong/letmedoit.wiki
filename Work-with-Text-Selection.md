# Work with Text Selection

# macOS Users

<img width="844" alt="macOS_service2" src="https://github.com/eliranwong/letmedoit/assets/25262722/5253fe8d-00ee-4885-ad85-7f5a2b0d62d5">

1. Select text in a third party application, "Microsoft Word" in this example

2. Select "Service" from the third party application menu

3. Select "LetMeDoIt Text"

## Set up keyboard shortcut

1. Launch "Settings" app

2. Go to "Keyboard" > "Keyboard Shortcuts"

<img width="827" alt="mac_keybord_shortcuts" src="https://github.com/eliranwong/letmedoit/assets/25262722/505efeab-2088-4647-be95-cf7e7a1f5422">

3. Locate "Services" > "Text" > "LetMeDoIt Text"

<img width="827" alt="text_selection_shortcut" src="https://github.com/eliranwong/letmedoit/assets/25262722/178060dd-c530-49aa-ac7c-04739985b26d">

4. Change the kind binding to launch "LetMeDoIt Text" service

# Linux

Take Ubuntu as an example:

When it is launch in the first time, LetMeDoIt AI creates a script to work with xsel for text selection. The script is saved in:

> ~/letmedoit/LetMeDoIT

Install xsel and set up keyboard shortcut to work text selection:

1. sudo apt install xsel

2. Launch "Settings"

3. Go to "Keyboard" > "Keyboard Shortcuts" > "View and Customise Shortcuts" > "Custom Shortcuts"

4. Select "+" to add a custom shortcut and enter the following information:

```
Name: LetMeDoIt AI
Command: /usr/bin/gnome-terminal --command ~/letmedoit/LetMeDoIT
Shortcut: Ctrl + Alt + L
```

![shortcut_on_ubuntu](https://github.com/eliranwong/letmedoit/assets/25262722/61010282-bc25-4275-8794-ef51ac415a71)

5. Select text in a third-party application and press 'Ctrl+Alt+L'