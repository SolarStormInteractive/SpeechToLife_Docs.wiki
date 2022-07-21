This document describes the plugin's runtime execution flow in detail. It might not be useful for general users who just want to get recognition up and running.

Feel free to skip this document and move on to [Basic usage steps](https://github.com/SolarStormInteractive/SpeechToLife_Docs/wiki/Basic-Usage) and
[Adding new speech models](https://github.com/SolarStormInteractive/SpeechToLife_Docs/wiki/Adding-Speech-Models).

## SpeechToLife Subsystem
The SpeechToLife Subsystem is the baseline for creating recognition sessions, defining locales (and their speech models), and setting the current locale.

When you add a locale to the plugin you are modifying the SpeechToLifeSubsystem variable "Locales".

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/example_plugin_config.png">

When the SpeechToLifeSubsystem gameinstance subsystem starts it runs through all defined locales in configuration and determines which ones can be used by looking for the models folder and its contents. If the platform is Android, it checks to see if the model is in the OBB and if it is ready to be used. If it is not ready to be used it will still be added to the list of usable locales and will be made ready to use when SetLocale is called.

If 'DefaultLocale' is set, once all locales are determined SetLocale will be called with 'DefaultLocale' as the parameter, basically setting the locale as early as possible, and you will no longer need to call SetLocale manually. It is probably a better approach to call SetLocale yourself instead of setting 'DefaultLocale' as this will let you set the locale for the user's preferred language instead of having SpeechToLife start with a locale and have to immediately switch afterward.

### SetLocale
<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/setlocale_call.png">

This is the primary set locale function call. This is how you switch the current global locale/model being used by speech recognition. When this is called if there is currently no other locale switch operation in progress the locales model will be prepared (and copied in the case of Android) and all SpeechToLife components will be told the model changed which causes them to tell their created speech recognition session to switch models to the newly set recognition model.

### CreateSpeechRecognitionSession (Advanced)
This is a native call only and not available in blueprint. It allows you to create a speech recognition session object and handle it yourself. The SpeechToLifeComponent already does this for you and handles all of the feeding of audio sources, switching locale, etc so it is better to use that instead, but if you want to manage the session yourself you can call this to get a unique pointer to a new session (if one can be created using the current locale). You can optionally pass in the recognizer and locale you want to use to create a session for a specific locale.
It might be useful to do this if you want to recognize in many languages at once, however, there is a processing and memory cost when loading more than one model and having multiple recognizers.

## SpeechToLife Component
This component wraps the underlying complexity of creating a voice recognition session, setting the model, and pulling results. You set the component to 'Active' when you want it to recognize and push results through the results callbacks, and 'Deactive' when you want it to stop recognizing. When SetLocale is called the component notices the change and updates its session with the new model.

There are two advanced properties here 'LocaleOverride' and 'RecognizerOverride' which can be used to force this component to use a specific locale. This isn't advised as it is easier to let the component update with global locale changes from the game instance subsystem.

## SpeechToLife Session
The base class SpeechToLifeSession contains the baseline interface to implement recognizers. The speech recognition session is where the magic happens. Currently, only Vosk is implemented but in the future, I might add other recognizers.

Recognition sessions are Runnables so are threaded to prevent slowdown on the main game thread. All communication to them goes through queues and critical sections.

## Audio Capture Extended
The Audio Capture Extended is a class that closely mocks Epics UAudioCapture object, however, contains a microphone level detector and allows switching the audio input device at runtime. The microphone detector is useful for presenting to the user that they are talking (highlighting a microphone icon for example) and setting the input device is great on Desktop where the user can have many microphones and you can setup a settings window to allow the user to choose the current device.

## Audio Generator Synth Component
Audio Generator Synth Component is something I noticed was missing from Unreal Engine. It simply allows playing audio from an audio generator source, you can then pump this through submixes to create effects. I use this to make the 'Audio Capture Extended' generated microphone audio have a filter to make it sound like it is coming from a walkie-talkie.