# Read Selected Text and Launch LetMeDoIt AI on macOS

1. Open Automator. You can find it in the Applications folder.

2. Create a new document by clicking on "New Document" when the Automator window appears.

3. Select the "Quick Action" template and click on "Choose".

<img width="1167" alt="automator_1" src="https://github.com/eliranwong/letmedoit/assets/25262722/ce170960-1a57-488d-9d38-7a20fa1a1beb">

4. In the search bar at the top of the Automator window, type "Run Shell Script" and drag the action to the workflow area on the right.

<img width="1167" alt="automator_3" src="https://github.com/eliranwong/letmedoit/assets/25262722/77de8e64-c786-47cb-a53a-6664bc43aedb">

5. In the Run Shell Script action, make sure that "Pass input" is set to "as arguments".

<img width="1167" alt="automator_2" src="https://github.com/eliranwong/letmedoit/assets/25262722/e45e9291-011f-484f-a50b-71b607de892a">

6. In the script area, delete the default script and enter the following command:

```
mkdir -p ~/letmedoit
echo "$1" > ~/letmedoit/selected_text.txt
osascript -e 'tell application "Terminal" to do script "~/apps/letmedoit/bin/python3 ~/apps/letmedoit/lib/python3.10/site-packages/letmedoit/main.py -f ~/letmedoit/selected_text.txt"' in window 1
osascript -e 'tell application "Terminal" to activate'
```

Remarks: Change the python path "\~/apps/letmedoit/bin/python3" and the LetMeDoIt AI path "\~/apps/letmedoit/lib/python3.10/site-packages/letmedoit/main.py" to your own one if you install them in other locations.

7. Save the workflow by giving it a name, such as "LetMeDoIt AI".

<img width="1167" alt="automator_4" src="https://github.com/eliranwong/letmedoit/assets/25262722/ecc33372-50b9-4d0f-85ca-c14ad41565b9">

8. To launch LetMeDoIt AI with selected text as default entry, select text in a third-party application and select "Service > LetMeDoIt AI" from the application menu.

<img width="832" alt="automator_5" src="https://github.com/eliranwong/letmedoit/assets/25262722/bb7a3fc1-6788-426c-ae96-81710a90243f">

<img width="857" alt="automator_6" src="https://github.com/eliranwong/letmedoit/assets/25262722/c39a83fb-6913-401f-8f23-3c043aaba438">
