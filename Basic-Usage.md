This document contains the basic steps to set up voice recognition on a game pawn. A full example of usage can be found in the example project [here](https://github.com/SolarStormInteractive/SpeechToLife_Example) which contains locale switching, error reporting, and action events from results.

## Setup Voice Recognition Models
Follow the steps to add some voice recognition models [here](https://github.com/SolarStormInteractive/SpeechToLife_Docs/wiki/Adding-Speech-Models). This is a requirement for all further steps.

Ensure your package settings is setup to package the models by opening project settings and under Project->Packaging add 'SpeechToLife' to the 'Additional Non-Asset Directories to Copy' array like so:

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/package_settings.png">

## Add a SpeechToLife Component to your actor, pawn, or character
Find SpeechToLife in the drop-down

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/add_component.png">

## Set Locale
Before recognition can occur a locale needs to be set so the recognizer knows what language to try and recognize.

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/setlocale_to_en.png">

## Create a microphone audio generator
Create an Audio Capture audio generator using "Create Audio Capture Extended". Assign it to a variable so you can use it later. Set the "Audio Generator" of the SpeechToLife component to this audio capture object.

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/create_audio_generator.png">

## Start capturing audio, start recognizing!
Now call "Start Capturing Audio" on the Audio Capture object, and activate SpeechToLife

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/activate_capture.png">

Also, you want to know what was recognized, so bind "On Final Result" on the SpeechToLife component

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/bind_result_event.png">

I added a Text Render component in front of the character and set the text when a result comes in. This way you will see the result on the screen.

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/using_speech_result.png">

And that is it! Basic speech recognition. Here is my screen playing in editor and saying "and that is how you set up basic speech recognition".

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/basic_speech_recognition.png">

If you want to fuzzy match results you can use the calls "GetFuzzyMatchBestResult" and "GetFuzzyMatchSimilarities". These functions let you check a result sentence or single word against an array of sentences or words. They return the best result index OR an array of similarity values.

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/fuzzy_matchers.png">