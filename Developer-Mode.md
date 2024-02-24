# Developer Mode

You may enable developer mode to activate advanced features designed for developers.

# How to Enable Developer Mode

1. Enter a blank entry

2. Select "change developer option" and click "Ok"

3. Select "enable" and click "Ok"

<img width="439" alt="enable_developer_option" src="https://github.com/eliranwong/letmedoit/assets/25262722/87adaa16-1f2d-4a5a-aab7-88c1f1d66557">

# Developer Features

* python playground [read next session]

* display detailed errors, where applicable

* display Python code before task execution

* file / folder names in the current directory are automatically loaded as input suggestions, so suggestions changes as users change to different directories

* config attributes are added to input suggestions, e.g. type config and use up / down arrow keys to check for available configs

![developer_mode](https://github.com/eliranwong/letmedoit/assets/25262722/02b47363-9942-45ec-a4dd-bc118939a5c5)

# Python Playground

With developer mode enabled, you can evaluate or run Python code directly via LetMeDoIt AI prompt.

You can enter python codes directly into LetMeDoIt prompts.

To evaluate, for examples, enter in LetMeDoIt AI prompt:

> 1 + 1

> config.currentMessages

To execute a python script, e.g.:

> import pendulum; print(pendulum.now().to_date_string())

Alternately, including triple backquote works as well (with auto-heal feature enabled), e.g.

Remarks: Use TAB key to insert a new line.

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
