# Read Selected Text and Launch LetMeDoIt AI on Linux

For example, on Ubuntu:

1. Install "xsel"

> sudo apt install xsel

2. Save this script as ~/letmedoit.sh

```
#!/usr/bin/env bash
selected_text=$(echo "$(xsel -o)" | sed 's/"/\"/g')
~/apps/letmedoit/bin/python3 ~/apps/letmedoit/lib/python3.10/site-packages/letmedoit/main.py "$selected_text"
```

Remarks: Change the python path "\~/apps/letmedoit/bin/python3" and the LetMeDoIt AI path "\~/apps/letmedoit/lib/python3.10/site-packages/letmedoit/main.py" to your own one if you install them in other locations.

3. Make the script executable, by running:

> chmod +x ~/letmedoit.sh

4. Run "chmod +x ~/letmedoit.sh"

5. Launch "Settings"

6. Go to "Keyboard" > "Keyboard Shortcuts" > "View and Customise Shortcuts" > "Custom Shortcuts"

7. Select "+" to add a custom shortcut and enter the following information:

```
Name: LetMeDoIt AI
Command: /usr/bin/gnome-terminal --command ~/letmedoit.sh
Shortcut: Ctrl + Alt + L
```

![shortcut_on_ubuntu](https://github.com/eliranwong/letmedoit/assets/25262722/61010282-bc25-4275-8794-ef51ac415a71)

8. Select text in a third-party application and press 'Ctrl+Alt+L'