# Quick Start
* Make sure you have a version of Wwise with the WAAPI (currently only 2017.1 Alpha) - enable it by going to Project -> User Preferences -> Enable Wwise Authoring API (you may need to restart wwise)
* Open the Wwise session you would like to import into.
* Render your audio in Reaper however you normally do, but add it to the render queue - currently the output filename (without .wav) will be the imported wwise object name.
* Open the WAAPI Transfer window in the extensions menu. Any audio files that are due to be rendered from the queue will automatically pop-up.
* In the Wwise authoring application, select the parent objects you would like to import audio into then hit Add Selected Wwise Objects.
* Select the Wwise object you would like to import into in the extension menu. Then select all of the render items you would like to be imported to the selected wwise object, hit Set Wwise Import Location and their parents will be set to the corresponding Wwise object.
* When you are ready to render hit Render and Import All and the extension will render and import all of the audio. If there is an error in importing something the render queue project will be re-created with the same Wwise parents.
* During the import process you can also hit Cancel to stop it - this will not stop the render queue (you will need to do that separately)