# Plugins - Predefined Instructions

Predefined instructions save users from typing frequently used commands. For example, during an ongoing conversation, when multiple pieces of information have been discussed, you can use the instruction "Write a summary" to summarize the previous discussion.

You can write predefined instructions in a plugin.

For example, in plugins "[instructions](https://github.com/eliranwong/letmedoit/tree/main/package/letmedoit/plugins/instructions.py)":

```
from letmedoit import config
config.predefinedInstructions["Write a Summary"] = "Write a summary"
config.predefinedInstructions["Explain its Meaning"] = "Explain its meaning to me."
```

# Run a Predefined Instruction

1. Enter a blank entry '' to launch LetMeDoIt AI action menu

2. Select "run an instruction"

3. Select an instruction

4. Select "OK"

# More about LetMeDoIt AI Plugins

https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Overview