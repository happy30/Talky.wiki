# How to Install
Prerequisites
* Tested with Unreal Engine 4.27
* Editor Scripting Utilities V1.0 (Built-in)

Steps
* Clone the repository or download and unzip the [latest release](https://github.com/BredaUniversityGames/Talky-UEPlugin/releases) in /YourUEProject/Plugins/ or /UnrealEngine/Engine/Plugins 
* Open your project and enable the plugin.

![](https://puu.sh/Izr0O/5be8db0eba.png)

* Make sure the *Content Browser View Options* has *Show Plugin Content* enabled.
* Navigate to Talky Content folder. Right click on *BPU_TalkyStartupHook* and press *Run Editor Utility Blueprint*.

![](https://puu.sh/Izr0q/fb9dc86057.png)

* A Talky button should now appear in the toolbar. Click this button to open the tool.

![](https://puu.sh/IzqZQ/85cf3fb9f3.png)

* This message will appear the first time you run Talky in the project. Click OK

![](https://puu.sh/IZ1Uf/9fbab16422.png)

* Press OK to accept the folder structure. 
To change the folder, press cancel and create a data asset of DA_TalkySettings in the preferred folder and click the Talky Button in the toolbar again.

![](https://puu.sh/IzqWg/12ebf3056a.png)

* The Talky windows should now open.

# Extra
## Show the Talky toolbar button on Project Startup

* In your project's content folder. Right click and create a new **Editor Utlity** Blueprint. Set parent to BPU_TalkyStartupHook.

![](https://puu.sh/IzqR0/dace490861.png)

* In File Explorer, go to the config folder of your project (Project/Config)
* Create a new file (DefaultEditorPerProjectUserSettings.ini) 
* In the file add this:

`[/Script/Blutility.EditorUtilitySubsystem]
StartupObjects=/Game/ChildOfLothian/GameData/DialogueSystem/BPU_TalkyStartupHook_Project.BPU_TalkyStartupHook_Project` 
 
but replace the path with the path to your created BP.