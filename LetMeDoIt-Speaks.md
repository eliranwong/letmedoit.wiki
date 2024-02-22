# LetMeDoIt Speaks

Users can use voice typing to talk to LetMeDoIt AI.

LetMeDoIt AI can speak to response.

# Video Demonstration

[![Watch the video](https://img.youtube.com/vi/Eeat6h_ktbQ/maxresdefault.jpg)](https://youtu.be/Eeat6h_ktbQ)

# Input and Response Audio

![response_audio](https://github.com/eliranwong/letmedoit/assets/25262722/eb5541e5-ef86-4aa6-a4c7-0028350b47c9)

## Response Audio

LetMeDoIt AI utilizes text-to-speech feature to speak, as chat responses are streamed. To toggle this feature, select "toggle response audio" from action menu or press 'ctrl+y'.

## Input Audio

LetMeDoIt AI can also speak as you enter your input. To toggle this feature, select "toggle input audio" from action menu or press 'escape+y'.

# Configurations

Select "Change Text-to-Speech configurations" from action menu and follow the dialog and options, to choose text-to-speech engine and languages / voices.

<img width="857" alt="text-to-speech_config" src="https://github.com/eliranwong/letmedoit/assets/25262722/c7f2d982-98b7-4b8b-8798-c814d06025e2">

# API Setup



# Custom Text-to-Speech Command [advanced]

You can use custom text-to-speech command, supported on your local devices.

1. Press 'Enter' to enter a blank entry.

2. Select 'Configure text-to-speech command' from the opened action menu.

3. Enter a command of your own choice

4. Enter a command suffix (optional, leave it blank if not applicable)

For examples:

* on macOS ['say -v "?"' to check voices]:<br>
Simply enter:<br>
> say

To specify voice and speaking rate, eg.:<br>
> say -v Daniel -r 200<br>
[leave suffix command 'blank']

* on Ubuntu ['espeak --voices' to check voices]:<br>
Simply enter:<br>
> espeak

To specify voice and speaking rate, eg.:<br>
> espeak -v en-gb -s 175<br>
[leave suffix command 'blank']

* on Windows, try:<br>
Command:<br>
> Add-Type -TypeDefinition 'using System.Speech.Synthesis; class TTS { static void Main(string[] args) { using (SpeechSynthesizer synth = new SpeechSynthesizer()) { synth.Speak(args[0]); } } }'; [TTS]::Main(

Suffix:<br>
> )

# Install VLC player for Audio Playback

VLC player is required on Termux (Android) and optional on Windows / macOS / Linux.

[pygame](https://pypi.org/project/pygame/) is used for audio playback by default but pygame is not available on Termux.

With VLC player, you can also control the audio playback rate.

To install on Termux (Android), run:

> pkg install which vlc

For other platforms, read https://www.videolan.org/vlc/