# Integration with AutoGen

We have created a few interactive chat powered by AutoGen:

* "AutoGen Assistant": a simple chat to run task with AutoGen assistant

* "AutoGen Retriever": a simple chat to extract information from documents

* "Autogen Teachable": a simple chat to interact with AutoGen teachable

* "Autogen Math": a simple math chat

* "AutoGen Agent Builder": build a group of AI assistants to accomplish a task

# Standalone CLI options:

You can launch the following cli options directly from a LetMeDoIt prompt:

To launch "AutoGen Assistant" from LetMeDoIt AI, run:

> !autoassist

To launch "AutoGen Retriever" from LetMeDoIt AI:

> !autoretriever

To launch "AutoGen Teachable" from LetMeDoIt AI:

> !autoteachable

To launch "AutoGen Math" from LetMeDoIt AI:

> !automath

To launch "AutoGen Agent Builder" from LetMeDoIt AI:

> !autobuilder

> !autobuilder -h

> !autobuilder "write a dummpy PySide6 app" # specify a task

> !autobuilder -c "saved_building_config.json" # load saved building config file

> !autobuilder -a 5 # specify the maximum number of agents

> !autobuilder -r 12 # specify the maximum round of group chat

> !autobuilder -o true # enable OpenAI Assistant API

> !autobuilder -o false # disable OpenAI Assistant API

Tips: Enter "!auto" to get related input suggestion

# Integrated Plugins

We have integrated AutoGen functionalities in two plugins:

* [build agents](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/build%20agents.py) - create a team of AI assistants to accomplish a task

* [analyze files](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/analyze%20files.py) - retrieve information from a file or directory

# Screenshots

## Integrated Plugin - analyze files

![integration_autogen_retriever](https://github.com/eliranwong/letmedoit/assets/25262722/0e31735c-5126-41ac-881c-eb8abce2aace)

## Input suggestions

![integrate_autogen_retriever_1](https://github.com/eliranwong/letmedoit/assets/25262722/9ab39e40-d51e-44d4-9266-eba1dd3b5f97)
![integrate_autogen_retriever_2](https://github.com/eliranwong/letmedoit/assets/25262722/d2908166-15b1-41f4-9f34-6d9d77464549)