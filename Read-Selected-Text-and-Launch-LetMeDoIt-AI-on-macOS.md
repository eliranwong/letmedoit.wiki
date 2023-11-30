# Read Selected Text and Launch LetMeDoIt AI on macOS

<img width="1167" alt="automator_1" src="https://github.com/eliranwong/letmedoit/assets/25262722/ce170960-1a57-488d-9d38-7a20fa1a1beb">
<img width="1167" alt="automator_2" src="https://github.com/eliranwong/letmedoit/assets/25262722/e45e9291-011f-484f-a50b-71b607de892a">

```
mkdir -p ~/letmedoit
echo "$1" > ~/letmedoit/selected_text.txt
osascript -e 'tell application "Terminal" to do script "~/apps/letmedoit/bin/python3 ~/apps/letmedoit/lib/python3.10/site-packages/letmedoit/main.py -f ~/letmedoit/selected_text.txt"' in window 1
osascript -e 'tell application "Terminal" to activate'
```

<img width="1167" alt="automator_3" src="https://github.com/eliranwong/letmedoit/assets/25262722/77de8e64-c786-47cb-a53a-6664bc43aedb">

<img width="1167" alt="automator_4" src="https://github.com/eliranwong/letmedoit/assets/25262722/ecc33372-50b9-4d0f-85ca-c14ad41565b9">
<img width="832" alt="automator_5" src="https://github.com/eliranwong/letmedoit/assets/25262722/bb7a3fc1-6788-426c-ae96-81710a90243f">
<img width="857" alt="automator_6" src="https://github.com/eliranwong/letmedoit/assets/25262722/c39a83fb-6913-401f-8f23-3c043aaba438">
