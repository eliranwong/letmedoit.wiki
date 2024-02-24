# Run Local LLM Offline

LetMeDoIt AI support open source [Hugging Face](https://huggingface.co/) language models, with running local LLM server 'ollama'.

An Ollama chatbot is designed for users to chat with various [open source offline models](https://ollama.com/library).

We also created some plugins for users to seamlessly integrates the offline chatbot with LetMeDoIt AI prompt. 

# Requirement

LLM server: Install 'Ollama' first.  Read https://ollama.com

Memory: You should have at least 8 GB of RAM available to run the 7B models, 16 GB to run the 13B models, and 32 GB to run the 33B models.

# Ollama Chat

Launch Ollama Chat and select a model.

Find model information at https://ollama.com/library

![hugging_face_models](https://github.com/eliranwong/letmedoit/assets/25262722/e85036a0-ced3-4cfc-a567-ea85942bad92)

During the initial execution of a newly chosen model, LetMeDoIt AI will automatically download it for you.

![gemma1](https://github.com/eliranwong/letmedoit/assets/25262722/f17f6802-c582-4384-967e-5834a3e4b1e3)

After the initial download, you can enter your query in the Ollama chat prompt

![gemma2](https://github.com/eliranwong/letmedoit/assets/25262722/5ad58ac0-e923-453f-ae3c-3bce84432945)

# Plugins

Related plugins are: [ask ollama](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/ask%20ollama.py), [ask gemma](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/ask%20gemma.py), [ask mistral](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/ask%20mistral.py), [ask llama2](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/ask%20llama2.py), [ask llava](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/ask%20llava.py)

The [ask ollama](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/ask%20ollama.py) is the wildcard option, as you can choose any language models supported by ollama.
 
[Enable these plugins](https://github.com/eliranwong/letmedoit/wiki/Plugins-%E2%80%90-Overview#enable--disable-individual-plugins) allows you to ask Ollam / Gemma / Mistral / Llama2 / Llava directly from LetMeDoIt AI prompt, e.g.:

> ask mistral the same question

![ask_mistral](https://github.com/eliranwong/letmedoit/assets/25262722/89de9dc8-08c9-4881-9b58-12ea1cbd2c94)

# Launch from Tray Menu

You can launch ollama chat models from tray menu.

![tray_menu_updated](https://github.com/eliranwong/letmedoit/assets/25262722/945d3685-0487-4a4d-a339-3e68775c9997)

## Edit Tray menu

You can modify extended items displayed on LetMeDoIt AI tray menu:

1. Run '.editconfigs' in LetMeDoIt AI prompt

2. Locate and edit item 'customTrayCommands' # default: ['mistral', 'llama2', 'gemma7b', 'lava']

3. Press ctrl+s & ctrl+q to save and return to LetMeDoIt AI prompt

# Launch from CLI commands

Available CLI commands: 'ollamachat', 'mistral', 'llama2', 'llama213b', 'llama270b', 'gemma2b', 'gemma7b', 'llava', 'phi', 'vicuna'

All the commands support default argument as default entry.

Only 'ollamachat' accepts -m to specify a model.