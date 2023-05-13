![](https://puu.sh/JGF9c/1f33476722.png)
>Event node as of 13-5-2023

An event node can be used to call any function in a blueprint that is subscribed to this event node.

![](https://puu.sh/JGF9C/747e515ff2.png)
In any blueprint, add a DA_EventNode variable. Compile and set its default value to the event node from the dialogue. (_test_EventNode_7 in above example).
In this blueprint's BeginPlay and Enplay, Bind and Unbind to a custom event.
During the dialogue, when it reaches the event node, the logic in the custom event will fire.