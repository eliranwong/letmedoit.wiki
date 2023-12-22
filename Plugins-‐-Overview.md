# Plugins - Overview

Tailor LetMeDoIt AI to suit your unique needs and preferences. With support for Python plugins, you can extend and customize LetMeDoIt's functionalities. Build plugins that integrate with external services, automate repetitive tasks, or enhance specific features. The possibilities are endless, allowing you to create a truly personalized virtual assistant experience.

# Recent Additions

[Modify your images with simple words](https://github.com/eliranwong/letmedoit/wiki/Modify-your-images-with-simple-words)

![Modify images](https://github.com/eliranwong/letmedoit/assets/25262722/0aff4481-9f72-41db-865f-36dc7fcc46ae)

[Create a map anytime](https://github.com/eliranwong/letmedoit/wiki/Create-Maps)

![Map Creation](https://github.com/eliranwong/letmedoit/assets/25262722/90971eef-4943-4ef2-8f2b-34e80ee1fd0e)

LetMeDoIt AI just got smarter with memory retention!

[Plugin - memory](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/memory.py)

![memory_after_restarted](https://github.com/eliranwong/letmedoit/assets/25262722/6bd4a839-89fe-4691-b7af-8150209f082b)

[Plugin - create statistical graphics](https://github.com/eliranwong/letmedoit/wiki/Create-Statistical-Graphics)

![create_statistical_graphics](https://github.com/eliranwong/letmedoit/assets/25262722/3b7337ad-5eba-4761-8037-b245b9d78311)

[Plugin - anaylze images](https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Analyze-Images)

![analyze_image_demo](https://github.com/eliranwong/letmedoit/assets/25262722/e8767d02-bcc7-47f7-8169-29a0325e9ef9)

[Plugin - anaylze files](https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Analyze-Files)

![integration_autogen_retriever](https://github.com/eliranwong/letmedoit/assets/25262722/0e31735c-5126-41ac-881c-eb8abce2aace)

[Speak in Multiple Dialects](https://github.com/eliranwong/letmedoit/tree/main/package/letmedoit/plugins/pronunce%20words.py)

[![Watch the video](https://img.youtube.com/vi/XxZCYKk0E0Q/maxresdefault.jpg)](https://youtu.be/XxZCYKk0E0Q)

# How to Create a Plugin?

1. Write python code in a file

2. Save the file in *.py extension

3. Place the file in directory "\~/letmedoit/plugins", where "\~" is your home directory.

LetMeDoIt AI executes enabled plugins when it starts and when plugin selection is changed.

# How to Modify a Built-in Plugin?

1. Copy the original plugin from package folder and save a copy in directory "\~/letmedoit/plugins"

2. You may rename the plugins in "\~/letmedoit/plugins"

3. Modify the content of the file to suit your needs.

# Enable / Disable Individual Plugins

1. Enter a blank entry '' to launch action menu.

2. Select "change plugins".

3. Select / unselect individual plugins to enable / disable them.

4. Select "OK" to make changes effective.

<img width="859" alt="enable_disable_plugins" src="https://github.com/eliranwong/letmedoit/assets/25262722/14440c0b-f49b-4558-b712-caa08cb207a9">

# How does Plugins Work with LetMeDoIt AI?

LetMeDoIt AI utilizes 'config' modules to interact with plugins. Developers can write plugins in Python to modify or add functionalities to LetMeDoIt AI by working with the following variables:

* config.aliases [read more](https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Add-Aliases)

* config.inputSuggestions [read more](https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Input-Suggestions)

* config.chatGPTTransformers [read more](https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Transform-Text-Output)

* config.predefinedContexts [read more](https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Predefined-Contexts)

* config.predefinedInstructions [read more](https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Predefined-Instructions)

* config.chatGPTApiFunctionSignatures [read more](https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Function-Calling)

* config.chatGPTApiAvailableFunctions [read more](https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Function-Calling)

# Install Additional Packages with Plugins

https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Install-Additional-Packages

# Work with LetMeDoIt AI Configurations

https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Work-with-LetMeDoIt-AI-Configurations

# Run Codes with Specific Packages

https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Run-Codes-with-Specific-Packages

# Work with Non-conversational Model

https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Work-with-Non%E2%80%90conversational-Model

# Integrate Text-to-speech Feature

https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Integrate-Text%E2%80%90to%E2%80%90speech-Feature

# Integrate Other Shared Utilities

https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Integrate-Other-Shared-Utilities

# Cookbook

Check our built-in plugins at https://github.com/eliranwong/letmedoit/tree/main/package/letmedoit/plugins