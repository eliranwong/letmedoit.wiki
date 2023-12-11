# Quick Start

Double-click the desktop shortcut created when LetMeDoIt is first launched.

Alternately, run in terminal:

> letmedoit

When virtual environment is applied, e.g.

> source letmedoit/bin/activate

> letmedoit

# Quick Actions

* Enter "" (blank entry) to change open action menu

* Enter ".cancel" or press "ctrl+z" to cancel

* Enter ".exit" or press "ctrl+q" to quit app or exit currently opened feature

* Press "ctrl+k" to display keyboard shortcuts

# Multiline Input

Press "ctrl+r" to insert a linebreak

Alternately, switch between single and multiline input by pressing "ctrl+l"

In multiline input, press "escape+enter" to complete an entry.

You can also use our built-in text editor "eTextEdit" to edit your entry by pressing "ctrl+e".  After you finish editing, press "ctrl+s" to save and "ctrl+q" to return to LetMeDoIt AI prompt.

# Run Python Code Directly

Simply enter python script and run, e.g.:

> print("Hello World!")

Alternately, including triple backquote works as well (with auto-heal feature enabled), e.g.

'''python<br>
print("Hello World!")<br>
'''

or 

'''<br>
print("Hello World!")<br>
'''

# Run System Command Directly

Prefix system commands with "!", e.g.:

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

# Upgrade

You can manually upgrade by running:

> pip install --upgrade letmedoit

You can also enable [Automatic Upgrade Option](https://github.com/eliranwong/letmedoit/wiki/Automatic-Upgrade-Option)