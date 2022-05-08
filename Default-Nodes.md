# BaseNode
![](https://puu.sh/IZ5Xk/934fb97114.png)
1. Insert. Insert a node between two nodes.
2. Move Up. Switch the node with the parent node.
3. Node ID. Shows the ID of this node in this dialogue.
4. Remove. Removes the node. This does not delete the asset. Use the Clean Up button in the editor to remove the asset.
5. Move Down. Switch the node with the child node, if there's any.
6. Create Node. Create a new node at the end of this branch.

# Dialogue Node
![](https://puu.sh/IZ5YF/ec98255628.png)

This is the node that shows the text on the screen as spoken by a dialogue actor.
Use the preview to test if the dialogue works properly with the rich text tags.
### Rich Text Tags

![](https://puu.sh/IZ5ZV/10df22555c.png)

There are a number of options to enhance how the text is displayed.
Custom tags will be available soon.

# Wait Node
![](https://puu.sh/IZ61q/e3970e59bb.png)

This node pauses the dialogue for a duration. Useful during camera pans.

# Event Node
![](https://puu.sh/IZ61U/d9ac8d57e1.png)

A "catch all" node for custom blueprint events. Simply add a DA_EventNode variable to your blueprint, set the default value to this node, and bind an event to the DialogueEventDispatcher.

# Choice Node
![](https://puu.sh/IZ62J/c0b1fc93e5.png)

Branches the dialogue by a choice made by the player. Talky supports up to 4 choices. If more are needed, let me know as a feature request.
Tick "Use time limit" to made it a timed choice. If the time runs out, the first choice branch will activate.

# Camera Node
![](https://puu.sh/IZ647/026ea02662.png)

Changes the camera angle. To use the camera angle system, please read the BPTALKY_CameraPosition page to learn more.

# Open Level Node
![](https://puu.sh/IZ64E/39db42a267.png)

Closes the dialogue and opens the level specified.

# Route to Node
![](https://puu.sh/IZ64X/4f99227126.png)

Used to converge branches. Useful after choice nodes to bring the branches back to a single main branch.

# Sequencer Node
![](https://puu.sh/IZ65B/6468fc3c3a.png)

Plays a level sequencer. The dialogue can be paused till the sequencer has finished.

# Set bool & Set Int
![](https://puu.sh/IZ66t/3cf7277ea2.png)

Sets global booleans and integers to be used later for branching dialogues. These can be created in the TalkySettings window.

# Branch Node
![](https://puu.sh/IZ66Z/8c059ba41d.png)

Branches the dialogue by a bool, integer or isValid check. These have to be set up in the TalkySettings window except for the IsValid.
The IsValid checks if an actor with the given tag currently exists in the level.

# Sound Node
![](https://puu.sh/IZ67J/64ad126f25.png)

Plays a sound (One shot or loop). Note, these are only 2D sounds.

