TALKY_Camera is used for the Camera node. 
The player camera can blend with this camera during dialogues to set various dialogue angles.

![](https://puu.sh/JGLqR/ee21aca40c.png)
## Linked Camera Nodes
The node(s) that are linked to this camera position. If the node is linked, this camera will activate once that node is reached in the dialogue.
This is automatically set if you press the Create TALKY_Camera button in the [Camera node](https://github.com/happy30/Talky/wiki/CameraNode) in the editor.

## WaitForSeconds
Wait x amount of settings before this camera is activated, after this node was reached in the dialogue.

## PanCameraToTarget
Turn this on if the camera should blend with another camera position while it is activated.

## PanCameraToTarget
The target TALKY_Camera to blend with.

## Camera Blending
The blendtype for the Pan Camera to Target function.

## Blend Exp
The Blend exponent for the blend type.

## Blend duration
The amound of seconds the blend will take.

## Follow Actor
Make this camera follow an actor on tick. If the actor moves, the delta of the movement will also be applied to this TALKY_Camera, keeping the initial distance to the follow actor as offset.