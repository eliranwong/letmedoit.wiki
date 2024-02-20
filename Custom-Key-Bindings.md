# Custom Key Bindings

From version 2.1.26 onwards, you can customize key bindings for frequently used features.

1. Select 'edit configuration settings' from LetMeDoIt action menu or enter '.editconfigs' directly into LetMeDoIt prompt, to edit configurations.

2. Locate entries that starts with 'hotkey_'

![hotkey](https://github.com/eliranwong/letmedoit/assets/25262722/ec168a88-90f8-49e6-a665-56c3881ae3ad)

3. Edit values according to your preference.

4. When you finish editing, press 'Ctrl+S' to save settings

5. Press 'Ctrl+Q' to return to LetMeDoIt AI prompt

Remarks: Values key binding configs are lists of strings, representing key sequences, e.g.

* ['c-q'] means pressing 'control' key and 'q' together

* ['escape', 'r'] means pressing 'escape' key, followed by 'r'

LetMeDoIt AI key binding features are built upon prompt toolkit, read https://python-prompt-toolkit.readthedocs.io/en/master/pages/advanced_topics/key_bindings.html for valid key combinations.