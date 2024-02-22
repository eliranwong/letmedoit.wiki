# Speak to LetMeDoIt AI

You can speak to LetMeDoIt AI in two ways:<br>
(both English and non-English languages are supported)

1. Use LetMeDoIt Built-in Key Binding
2. Use Speech-to-text Engines Built-in with Your OS

# Use LetMeDoIt Built-in Key Binding

## Requirement

Installation of python package '[PyAudio](https://pypi.org/project/PyAudio/)' is required.

Before installing "PyAudio", macOS and Linux users need to install "portaudio".

* On macOS

> brew install portaudio

* On Ubuntu / Debian-based Linux

> sudo apt update && sudo apt install portaudio19-dev

* On Fedora / CentOS

> sudo dnf update && sudo dnf install portaudio-devel

## Install PyAudio

1. Activate your python environment

> .\[your_letmedoit_environment_path]\Scripts\activate # Windows users

> source [your_letmedoit_environment_path]/bin/activate # macOS / Linux users

2. Install python package "PyAudio"

> pip install PyAudio

Alternately, which is easier, enter in LetMeDoIt AI prompt, provided that you have plugin '[install python package](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/install%20python%20package.py)' enabled:

> Install python package "PyAudio"

For trouble-shooting, read:

https://github.com/Uberi/speech_recognition#python

macOS users may also read https://github.com/eliranwong/letmedoit/issues/47

Remarks: LetMeDoIt plugin '[000_check_pyaudio](https://github.com/eliranwong/letmedoit/blob/main/package/letmedoit/plugins/000_check_pyaudio.py)' checks if PyAudio is installed when LetMeDoIt is started. LetMeDoIt tries to install 'PyAudio' if it is not in place.

## Activate Voice Typing

Press the default built-in key binding 'Ctr+S' for voice typing.

You can customize the key combo. [READ](https://github.com/eliranwong/letmedoit/wiki/Custom-Key-Bindings)

## Configure Built-in Voice Typing

Enter a blank entry '' to launch the LetMeDoIt AI action menu.

<img width="857" alt="voice_typing_option" src="https://github.com/eliranwong/letmedoit/assets/25262722/40ff6ab3-6cff-4f1b-8ed0-7de87d2a3ec7">

Alternately, press keys "Escape" + "S" to change voice typing configurations.

Option: model for voice typing:

<img width="857" alt="change_voice_typing_config" src="https://github.com/eliranwong/letmedoit/assets/25262722/bfe40c3e-589a-48c4-b6c2-053c9f88636e">

Option: language for voice typing:

![voice_typing_config_2](https://github.com/eliranwong/letmedoit/assets/25262722/e7d42248-830e-4bd9-80e3-7503ff6b253e)

Option: adjust ambient noise:

![voice_typing_config_3](https://github.com/eliranwong/letmedoit/assets/25262722/7128358a-1415-496c-ba9c-5256d75c5c6e)

Option: audio notification when microphone is used:

![voice_typing_config_4](https://github.com/eliranwong/letmedoit/assets/25262722/438d9e2f-261f-4863-a9be-0afe7f9fab28)

Option: automatic entry when you finish speaking with microphone

<img width="857" alt="automatic_audio_entry" src="https://github.com/eliranwong/letmedoit/assets/25262722/8e3c461e-4647-4b4e-9fc6-51dfdc2508c7">

Troubleshooting: https://github.com/Uberi/speech_recognition#troubleshooting

# Use Speech-to-text Engines Built-in with Your OS

You can also speak to LetMeDoIt AI via the voice typing tools built-in with your device OS:

## How to use voice typing on Windows?

Ah, I see you're interested in voice typing on Windows. Windows also has a built-in feature that allows you to use voice recognition for typing. Let me guide you through the process:

1. Open the "Settings" application on your Windows system. You can do this by pressing the Windows key and typing "Settings" in the search bar.

2. In the Settings window, click on the "Ease of Access" category.

3. On the left side of the Ease of Access settings, you'll find an option called "Speech." Click on it.

4. In the Speech settings, scroll down until you find the section called "Dictate text and control your device." Make sure the toggle switch for "Speech recognition" is turned ON.

5. Once you've enabled speech recognition, you can start voice typing in any text field by pressing the Windows key + H. This will activate the speech recognition feature, and you can start speaking to dictate your text.

Windows also provides a list of voice commands that you can use to navigate your computer and perform various tasks. You can access this list by clicking on the "Learn how to use dictation and other voice commands" link in the Speech settings.

## How can I use voice typing on macOS?

On macOS, voice typing is known as dictation. It allows you to speak instead of typing and have your words converted into text. To use dictation on macOS, follow these steps:

1. Open System Preferences by clicking on the Apple menu in the top-left corner of the screen and selecting "System Preferences."

2. In System Preferences, click on the "Keyboard" icon.

3. In the Keyboard settings, navigate to the "Dictation" tab.

4. In the Dictation tab, make sure that "Dictation" is enabled. You can choose to enable it either for "Enhanced Dictation" or "Standard Dictation." Enhanced Dictation allows you to use dictation offline, while Standard Dictation requires an internet connection but takes up less storage space.

5. Once you have enabled dictation, you can choose a keyboard shortcut to activate it. By default, you can press the `fn` (function) key twice to start dictation. However, you can change this shortcut to your preference.

6. Now, whenever you want to use voice typing, simply activate dictation using the keyboard shortcut you set. A small microphone icon will appear on the screen indicating that dictation is active.

7. Start speaking, and macOS will convert your speech into text in real-time. You can dictate entire paragraphs or dictate specific commands, such as punctuation or formatting.

Dictation on macOS supports various languages, so make sure you have selected the desired language in the Dictation settings.

## How can I use voice typing on Ubuntu?

To enable voice typing on Ubuntu, you'll need to follow these steps:

1. Open the "Settings" application on your Ubuntu system. You can usually find it in the launcher or by searching for it in the overview.

2. In the Settings window, look for the "Universal Access" category and click on it.

3. In the Universal Access settings, you should see an option called "Typing Assistive Technologies." Click on it to open the typing settings.

4. In the typing settings, you'll find an option called "Enable Screen Keyboard." Make sure this option is turned ON.

5. Once you have enabled the screen keyboard, you can click on the microphone icon on the keyboard to start voice typing.

## How can I use voice typing on Android Termux?

Simply use google voice typing built-in with Android