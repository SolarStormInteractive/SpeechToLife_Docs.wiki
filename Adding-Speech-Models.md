Speech recognition uses large databases of information for doing the actual recognition, these are called models. To set up recognition in SpeechToLife we need to add the recognition models for the languages we would like to support. This document describes this process:

## Steps
### Download the models we want to use
First, we grab the models we want to use in our project from [here](https://alphacephei.com/vosk/models). There are many models to choose from but I suggest you use the lightweight versions as the large versions require too high of a memory footprint. Let's grab [vosk-model-small-en-us-0.15](https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip) and [vosk-model-small-es-0.22](https://alphacephei.com/vosk/models/vosk-model-small-es-0.22.zip) for English and Spanish.
### Place the models in your projects content directory folder
In our content directory folder we need to create a folder called 'SpeechToLife' and in that folder create another folder called 'vosk' and in that folder create another folder called 'models' and in this 'models' folder, we can add the models we have downloaded from the Vosk website.
Here is the directory structure from our project, 'Content/SpeechToLife/vosk/models' where we have two folders for our models we have downloaded.

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/models_in_file_explorer.png">

In the English models zip there is a folder called 'vosk-model-small-en-us-0.15', which we place in the models directory and rename to 'en-us' for simplicity. We do the same thing for the Spanish language model.

## Example in the example project
In the example project found [here](https://github.com/SolarStormInteractive/SpeechToLife_Example) we have set up two models to recognize English and Spanish:

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/project_settings_sidebar.png">

And the actual models were added to the content directory as such:

<img src="https://github.com/SolarStormInteractive/SpeechToLife_Docs/blob/main/Images/models_content_dir.png">
