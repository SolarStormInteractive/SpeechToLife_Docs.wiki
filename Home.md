# Welcome to the Speech-To-Unreal wiki!

Here you will find written documentation for the plugin. The example project can be found here: TBD

## General Technical Overview
### Code Modules:
* SpeechToUnreal (Runtime) Contains a game instance subsystem for globally controlling the current locale (language) used, a component to feed audio for voice recognition and get results, a function library for matching results in different ways, an extended audio device capture source for feeding microphone audio into the recognizer component, a bonus audio generator synth component for taking the microphone (or any audio generator source) and mixing it back into the games audio or to feed through mixers for creating walkie-talkie voice FX for example.
* SpeechToUnrealRecognizers (Runtime) Recognizer implementation, current includes Vosk but might contain more in the future if requested.
* SpeechToUnrealEditor (Editor) For editor settings extension.
* RapidFuzz (Runtime) A fuzzy string matching library

## Supported Platforms
* Development Platforms: Windows
* Target Build Platforms: Windows, Android, OculusVR, SteamVR

## Third-Party Modules
This plugin would not be possible without the amazing work done on the Kaldi and Vosk projects. This plugin also contains the RapidFuzz C++ library for matching recognizer output strings to developer check strings.
* Vosk : https://alphacephei.com/vosk/
* RapidFuzz : https://github.com/maxbachmann/RapidFuzz
