# How to Install
Prerequisites
* Tested with Unreal Engine 5.0

***
The plugin is currently in alpha testing. Join the [Discord](https://discord.gg/HH9tcCMn) to get the alpha release. 
***

Steps
1. Unzip in /YourUEProject/Plugins/ or /UnrealEngine/Engine/Plugins 
2. Open your project and enable the plugin if it isn't enabled yet.

![](https://puu.sh/JGAJr/82702366a1.png)

3. Make sure the *Content Browser View Options* has *Show Plugin Content* enabled.
4. Navigate to Talky Content folder. Right click on *TALKY_TalkyStartupHook* and press *Run Editor Utility Blueprint*.

![](https://puu.sh/JGAJH/8db2b94412.png)

5. A Talky button should now appear in the toolbar. Click this button to open the tool.

![](![image](https://github.com/happy30/Talky/assets/17626374/bda713dd-8cd2-487f-a62c-b62048cbabf2))

6. This message will appear the first time you run Talky in the project. Press OK to accept the folder structure. 
To change the folder, press cancel and create a data asset of DA_TalkySettings in the preferred folder and click the Talky Button in the toolbar again.
The Talky windows should now open.

# Extra
## Show the Talky toolbar button on Project Startup

* In your project's content folder. Right click and create a new **Editor Utility** Blueprint. Set parent to TALKY_TalkyStartupHook.

![](![image](https://github.com/happy30/Talky/assets/17626374/e6409525-59f0-4524-abbc-bf0970568512))

* In File Explorer, go to the config folder of your project (Project/Config)
* Create a new file (DefaultEditorPerProjectUserSettings.ini) 
* In the file add this:

`[/Script/Blutility.EditorUtilitySubsystem]
StartupObjects=/Game/ChildOfLothian/GameData/DialogueSystem/BPU_TalkyStartupHook_Project.BPU_TalkyStartupHook_Project` 
 
but replace the path with the path to your created BP.