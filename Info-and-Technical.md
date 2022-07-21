## General Technical Overview
### Considerations:
* Speech recognition is completely offline and doesn't require an internet connection.
* A speech model is around 40-80mb in size on average and needs to be completely loaded into memory to be used. You should include this in your memory budget when using this plugin.
* The plugin by default only supports recognizing 1 language at a time. You can bypass this limitation by creating speech sessions manually in c++. The plugin was designed this way for simplicity's sake.
* This plugin only supports Windows and Android platforms. Mac and iOS will come at a future time.
* The plugin uses Vosk for voice recognition, but if there is interest / if I feel the need I will add new recognition systems. Vosk is great because it is offline, works on all platforms, and is fast.

### Code Modules:
* SpeechToUnreal (Runtime) Contains a game instance subsystem for globally controlling the current locale (language) used, a component to feed audio for voice recognition and get results, a function library for matching results in different ways, an extended audio device capture source for feeding microphone audio into the recognizer component, a bonus audio generator synth component for taking the microphone (or any audio generator source) and mixing it back into the games audio or to feed through mixers for creating walkie-talkie voice FX for example.
* SpeechToUnrealRecognizers (Runtime) Recognizer implementation, current includes Vosk but might contain more in the future if requested.
* SpeechToUnrealEditor (Editor) For editor settings extension.
* RapidFuzz (Runtime) A fuzzy string matching library

### Extra Notes:
* Blueprint Nativizable Tested (Unreal Engine 4 only)

## Supported Platforms
* Development Platforms: Windows
* Target Build Platforms: Windows, Android, OculusVR, SteamVR

## Third-Party Modules
This plugin would not be possible without the amazing work done on the Kaldi and Vosk projects. This plugin also contains the RapidFuzz C++ library for matching recognizer output strings to developer check strings.
* Vosk : https://alphacephei.com/vosk/
* RapidFuzz : https://github.com/maxbachmann/RapidFuzz