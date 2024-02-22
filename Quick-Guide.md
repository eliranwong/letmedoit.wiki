# Quick Start

# Installation

https://github.com/eliranwong/letmedoit/wiki/Installation

# Obtain API Keys

OpenAI API: https://github.com/eliranwong/letmedoit/wiki/ChatGPT-API-Key

Google Vertex AI API: https://github.com/eliranwong/letmedoit/wiki/Google-API-Setup

# Launch LetMeDoIt AI

Double-click the desktop shortcut created when LetMeDoIt is first launched.

Alternately, run in terminal:

> letmedoit

When virtual environment is applied, e.g.

> source letmedoit/bin/activate

> letmedoit

# Enter your OpenAI API Key for the First Launch

<img width="857" alt="EnterOpenAI_API_key" src="https://github.com/eliranwong/letmedoit/assets/25262722/5e57ee82-49eb-4ea2-a7f0-87df542fc5a0">

# Prompt Interface

Simply enter your request in the prompt interface.

<img width="857" alt="prompt" src="https://github.com/eliranwong/letmedoit/assets/25262722/cbf63cf3-29ec-4c75-9c6f-b08f5ea4f5b1">

# CLI Options

https://github.com/eliranwong/letmedoit/wiki/Command-Line-Interface-Options

# Quick Actions

* Enter "" (blank entry) to change open action menu

* Enter ".cancel" or press "ctrl+z" to cancel

* Enter ".exit" or press "ctrl+q" to quit app or exit currently opened feature

* Press "ctrl+k" to display keyboard shortcuts

# Multiline Input

You can toggle between "single-line" and "multi-line" entry modes by pressing "Escape+l"

"Enter" and "Escape+Enter" behave differently in these two entry modes.

In "single-line" entry mode, pressing "Enter" completes an entry whereas pressing "Escape+Enter" starts a new line.

In "single-line" entry mode, pressing "Escape+Enter" completes an entry whereas pressing "Enter" starts a new line.

To have more control over editing, you can also use our built-in text editor "eTextEdit" to edit your entry by pressing "ctrl+e".  After you finish editing, press "ctrl+s" to save and "ctrl+q" to return to LetMeDoIt AI prompt.

# Action Menu

https://github.com/eliranwong/letmedoit/wiki/Action-Menu

# Use ChatGPT-4 Model

By default, LetMeDoIt AI uses "gpt-3.5-turbo".  You can change to gpt-4 or gpt-4* models.

<img width="857" alt="function_call_model" src="https://github.com/eliranwong/letmedoit/assets/25262722/479e7ccb-51eb-49ec-b15c-0b6e6dab8961">

1. Select "change function call model" from action menu.

2. Select a gpt-4 model

3. Select "OK"

Remarks: gpt-3* models are cheaper, but gpt-4* models are better in understanding and analysis in some cases. For example, gpt-4* models are better in calculating relative dates.

# Run Python Code Directly

You can enter python codes directly into LetMeDoIt prompts.

To evaluate, e.g.

> 1 + 1

> config.currentMessages

To execute a python script, e.g.:

> import pendulum; print(pendulum.now().to_date_string())

Alternately, including triple backquote works as well (with auto-heal feature enabled), e.g.

'''python<br>
import pendulum<br>
print(pendulum.now().to_date_string())<br>
'''

or 

'''<br>
import pendulum<br>
print(pendulum.now().to_date_string())<br>
'''

Remarks: Auto-healing feature is enabled with if you use ``` before and after your code.  Read https://github.com/eliranwong/letmedoit/wiki/Python-Code-Auto%E2%80%90heal-Feature#running-python-code-directly

# Run System Command Directly

To run system command directly via LetMeDoIt prompts, prefix system commands with "!", e.g.:

> !ls

> !pwd

Alternately, use our full-featured integrated system command prompt by pressing "escape+t" or "escape+!" or running:

> .system

![system_command_prompt](https://github.com/eliranwong/letmedoit/assets/25262722/3ddd1987-0304-4ee3-ab06-49ef5d2a65de)

# Special Entries

[NO_FUNCTION_CALL] - run without function call even function call is enabled

[CALL_\<function\>] - call a particular function, e.g.

> Convert "Hello.docx" into pdf format [CALL_execute_python_code]

Tips: enter "[" to display related input suggestions

Shortcut entries that starts with ".", read https://github.com/eliranwong/letmedoit/wiki/Action-Menu#shortcut-entries

Tips: enter "." to display related input suggestions

# Developer Mode

https://github.com/eliranwong/letmedoit/wiki/Developer-Option

# Upgrade

You can manually upgrade by running:

> pip install --upgrade letmedoit

You can also enable [Automatic Upgrade Option](https://github.com/eliranwong/letmedoit/wiki/Automatic-Upgrade-Option)