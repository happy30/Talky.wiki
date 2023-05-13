![](https://puu.sh/JGEXs/2f597ceb31.png)

TALKY_TalkyStartupHook is the utility blueprint that initializes the editor tools.
Right click and press "Run Editor Utility Blueprint" to modify the engine to show the Talky dropdown menu in the top toolbar.

When running this for the first time in the project, this message will pop up:
![](https://camo.githubusercontent.com/5ce35d79329782cc7f6180571afc2acb6de566530a7939ece5e69eaeeb71870f/68747470733a2f2f7075752e73682f4a47414b4d2f326433346138623934332e706e67)
Press OK to accept the folder structure. To change the folder, press cancel and create a data asset of DA_TalkySettings in the preferred folder and click the Talky Button in the toolbar again. The Talky windows should now open.

DA_TalkySettings is a file containing project settings related to Talky. This needs to be setup in the project's content folder so that the plugin folder remains unchanged.

# Extra
## Show the Talky toolbar button on Project Startup

* In your project's content folder. Right click and create a new **Editor Utility** Blueprint. Set parent to TALKY_TalkyStartupHook.

![](https://puu.sh/JGAJU/8fc4a30d62.png)

* In File Explorer, go to the config folder of your project (Project/Config)
* Create a new file (DefaultEditorPerProjectUserSettings.ini) 
* In the file add this:

`[/Script/Blutility.EditorUtilitySubsystem]
StartupObjects=/Game/**Folder in which you placed the new blueprint**/TALKY_TalkyStartupHook_Project.TALKY_TalkyStartupHook_Project` 

Replace the path and blueprint name with what you chose.