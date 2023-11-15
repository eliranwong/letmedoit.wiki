# Integration with Open Interpreter

Users can run system command directly with myHand AI, by adding "!" at the beginning.

Therefore, assuming you have open interpreter installed on their system, you can launch open interpreter by running in myHand AI:

> !interpreter

# Launching Open Interpreter Installed with Virtual Environment

For example, we have installed open interpreter in home directory "~"

> cd ~

> python3 -m venv venv

> source venv/bin/activate

Check the path of the interpreter command:

> source venv/bin/activate

> which interpreter

In this case,

> "~/open-interpreter/venv/bin/interpreter"

# Create a simple plugin to add an alias

Open a text editor, add the following content and save it plugin folder, e.g. myHand.ai/plugins/open_interpreter.py:

```
import config
config.aliases["!interpreter"] = f"!env OPENAI_API_KEY={config.openaiApiKey} ~/open-interpreter/venv/bin/interpreter"
```

These two simple lines enables you to run open interpreter from myHand AI by entering "!interpreter"
