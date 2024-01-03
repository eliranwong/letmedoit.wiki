# Create a Team of Assistants

LetMeDoIt AI integrates Microsoft AutoGen agents for task execution or problem solving. Read https://github.com/eliranwong/letmedoit/wiki/Integration-with-AutoGen

# AutoBuilder

One of the integrated tools is autobuilder, which can create a team of AI assistants based on a requested task.

You can run it directly from terminal:

> autobuilder

Or you can call a standalone instance from LetMeDoIt AI prompt, starting with "!":

> ! autobuilder

Alternately, you can enable our LetMeDoIt AI plugin "[create ai assistants](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/create%20ai%20assistants.py)" to seamlessly call autobuilder to execute your task, e.g.

> create a team of AI assistants to write a python-based text-editor

> create a team of AI assistants to write a Christmas drama

# Re-use Agent Configurations

Agents configurations are saved in directory \~//letmedoit/autogen/builder after a task is executed.

You can simply re-use the configurations or modify it for further execution, by using -c flag.

Start your LetMeDoIt AI prompt with "!autobuilder -c", e.g.:

> !autobuilder -c /Users/username/letmedoit/autogen/builder/2024-01-03_00_00_00_915135_demo.json
