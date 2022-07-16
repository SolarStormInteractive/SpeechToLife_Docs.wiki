## Permissions
The plugin requires these permissions:
* android.permission.READ_EXTERNAL_STORAGE
* android.permission.WRITE_EXTERNAL_STORAGE

It requires the external storage permissions to copy models out to be used. See the 'Models' section below for details.

Optional:
* android.permission.MODIFY_AUDIO_SETTINGS
* android.permission.RECORD_AUDIO

It requires audio permissions only if you are feeding audio from the microphone audio generator source.

## Models
The models that you include with your project will be put into the APK itself. This will bloat the APK file size by a decent amount, 50-80 mb per model depending on the models you include. It is best to only include the models your project needs.

It is also important to note that the model needs to be copied out of the APK at runtime into the external files directory since Vosk loads from folder location, not from memory. This introduces more storage space usage on the device at runtime. Models are copied on a per-usage basis so if your application only uses the locale of the user's device and only that locale is loadable, only the one model for that locale will have been copied.