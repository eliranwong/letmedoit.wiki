# Integration with Google AI Tools

LetMeDoIt AI integrates the use of Google AI tools, e.g. Gemini Pro and PaLM 2

<img width="1440" alt="geminipro_palm2" src="https://github.com/eliranwong/letmedoit/assets/25262722/dc6f874e-ae11-4514-9ed0-3d22f2b1985c">

# Features

* Gemini Pro multi-turn chat 

* PaLM 2 multi-turn chat 

* Codey multi-turn chat

# Requirement

Set up Google Vertex AI API keys

Read https://github.com/eliranwong/letmedoit/wiki/Google-API-Setup

# Standalone Apps

Install one of our packages:

* [letmedoit](https://github.com/eliranwong/letmedoit/wiki/Installation)

* [myhand](https://github.com/eliranwong/letmedoit/wiki/Installation)

* [taskwiz](https://github.com/eliranwong/letmedoit/wiki/Installation)

* [cybertask](https://github.com/eliranwong/letmedoit/wiki/Installation)

* [googleaistudio](https://github.com/eliranwong/googleaistudio)

You can run the multi-turn chats directly on terminal, by running the following commands:

> geminipro

> palm2

> codey

# Integration with LetMeDoIt Plugins

We have integrated use of Gemini Pro and PaLM 2 with LetMeDoIt AI plugins in the following packages:

* [letmedoit](https://github.com/eliranwong/letmedoit/wiki/Installation)

* [myhand](https://github.com/eliranwong/letmedoit/wiki/Installation)

* [taskwiz](https://github.com/eliranwong/letmedoit/wiki/Installation)

* [cybertask](https://github.com/eliranwong/letmedoit/wiki/Installation)

You can either:

1) Launch standalone apps from LetMeDoIt AI assistants

e.g. launch Gemini Pro standalone app:

> !geminipro

<img width="857" alt="geminipro_standalone" src="https://github.com/eliranwong/letmedoit/assets/25262722/0512eb6f-74c4-4ab1-a0de-3d4c07a5084c">

2) Launch with LetMeDoIt AI plugins

Launching the Google AI models via plugins integrates any responses into the main message chain handled by LetMeDoIt AI.

e.g. launch Gemini Pro by calling it from LetMeDoIt AI prompts:

> ask Gemini Pro to calculate one plus one

<img width="857" alt="geminipro_via_plugin" src="https://github.com/eliranwong/letmedoit/assets/25262722/c677099c-bbe4-4099-b9c6-83bd8d5efe6e">

# CLI Options

> !geminipro -h

> !geminipro -t 0.5 -o 1024 "Hello!"

> !palm2 -h

> !palm2 -m "chat-bison" -t 0.5 -o 1024 "Hello!"

> !codey -h

> !codey -m "codechat-bison" -t 0.5 -o 1024 "How to use decorators in python?"