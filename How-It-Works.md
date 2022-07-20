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
<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/set_locale_call.png">
This call sets the current locale and once complete 

### CreateSpeechRecognitionSession (Advanced)
This is an internal call only. It allows you to create a speech recognition session object in the C++ and handle it yourself. The SpeechToLifeComponent already does this for you and handles all of the feeding of audio sources, switching locale, etc so it is better to use that instead, but if you want to manage the session yourself you can call this to get a unique pointer to a new session (if one can be created using the current locale).

## SpeechToLife Component

## SpeechToLife Session

## Audio Capture Extended

## Audio Generator Synth Component