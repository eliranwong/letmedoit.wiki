# Overview

Tailor myHand to suit your unique needs and preferences. With support for Python plugins, you can extend and customize myHand's functionalities. Build plugins that integrate with external services, automate repetitive tasks, or enhance specific features. The possibilities are endless, allowing you to create a truly personalized virtual assistant experience.

# How to make a plugin?

1. Write a python file

2. Save the file in *.py extension

3. Place the file in directory "plugins"

myHand AI execute enabled plugins when it starts and when plugin selection is changed.

# Enable / Diable Individual Plugins

1. Enter a blank entry '' to launch action menu.

2. Select "change plugins".

3. Select / unselect individual plugins to enable / disable them.

4. Select "OK" to make changes effective.

<img width="859" alt="enable_disable_plugins" src="https://github.com/eliranwong/myHand.ai/assets/25262722/14440c0b-f49b-4558-b712-caa08cb207a9">

# How does plugins work?

myHand AI utilizes 'config' modules to interact with plugins. Developers can write plugins in Python to modify or add functionalities to myHand AI by working with the following variables:

* config.inputSuggestions

* config.chatGPTTransformers

* config.predefinedContexts

* config.predefinedInstructions

* config.chatGPTApiFunctionSignatures

* config.chatGPTApiAvailableFunctions

# Other Shared Utilities

Developers may also make use of other shared utilities, such as https://github.com/eliranwong/myHand.ai/blob/main/utils/shared_utils.py

# Cookbook

Check our built-in plugins at https://github.com/eliranwong/myHand.ai/tree/main/plugins