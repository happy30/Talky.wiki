![](https://puu.sh/JGFjf/59d35dc615.png)
> Waypoint node as of 13-5-2023

Waypoints are setup using the **TALKY_Waypoint** LDIngredient. Learn more [here](https://github.com/happy30/Talky/wiki/TALKY_Waypoint)

Additionally, Dialogue actor has to be setup using the **TALKY_ParticipantComponent**. Learn more [here](https://github.com/happy30/Talky/wiki/TALKY_ParticipantComponent)


## Dialogue Actor
Select the actor that should move towards the waypoint.

Requires [TALKY_ParticipantComponent](https://github.com/happy30/Talky/wiki/TALKY_ParticipantComponent) set-up 

## Copy Other Waypoint
Select if you want to copy the TALKY_Waypoint from another node.

## Find TALKY_Waypoint
Searches for a TALKY_Waypoint in the currently opened level that as a link to this node. selects the actor if one is found.

## Create TALKY_Waypoint
Creates a new TALKY_Waypoint to where the viewport camera is pointing towards and link it with this node.