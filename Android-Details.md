## Permissions

Optional:
* android.permission.RECORD_AUDIO

It requires audio permissions only if you are feeding audio from the microphone audio generator source.

In the Project settings Android section, ensure the microphone permission is added by setting "Add permissions to support Voice chat (RECORD_AUDIO)" to true:

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/android/quest2_and_microphone.png">

NOTE: In the image above if you are using Quest ensure the Quest and or Quest 2 device support is added to the list of oculus mobile devices.

When booting your app check if the user has the microphone permission with this node:

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/android/check_microphone_permission.png">

And if not, request permission like this:

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/android/full_request_permission.png">

A good example of this logical flow can be found in the example project [here](https://github.com/SolarStormInteractive/SpeechToLife_Example)

## Things to consider
* Once you get permission from the user to use the microphone using the above steps set a small 3-second delay before trying to open a microphone feed. It seems there is a small period of time where things need to settle on the permissions front before you can actually open a microphone feed.
* Once you open a microphone feed using "Create Audio Capture" or an audio component, re-use that capture object or component for all microphone pulling, don't create more than one audio capture object or component as they usually conflict and leave the microphone stuff in an unresolvable state where you can never pull microphone audio again. This is a bug internally in the engine at the time of writing this (4.27-5.0).

## Models
The models that you include with your project will be put into the APK itself. This will bloat the APK file size by a decent amount, 50-80 mb per model depending on the models you include. It is best to only include the models your project needs.

It is also important to note that the model needs to be copied out of the APK at runtime into the external files directory since Vosk loads from folder location, not from memory. This introduces more storage space usage on the device at runtime. Models are copied on a per-usage basis so if your application only uses the locale of the user's device and only that locale is loadable, only the one model for that locale will have been copied.