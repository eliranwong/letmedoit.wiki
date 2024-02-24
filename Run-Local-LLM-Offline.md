# Run Local LLM Offline

LetMeDoIt AI support running local LLM offline with 'ollama'

# Requirement

LLM server: Install 'Ollama' first.  Read https://ollama.com

Memory: You should have at least 8 GB of RAM available to run the 7B models, 16 GB to run the 13B models, and 32 GB to run the 33B models.

# Ollama Chat

Launch Ollama Chat and select a model.

Find model information at https://ollama.com/library

![hugging_face_models](https://github.com/eliranwong/letmedoit/assets/25262722/e85036a0-ced3-4cfc-a567-ea85942bad92)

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