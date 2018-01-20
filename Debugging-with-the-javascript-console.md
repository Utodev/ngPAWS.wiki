Sometimes when creating a new game, something goes wrong and doesn't work as expected. In order for the author to check what's going wrong other authoring tools have what may be called a debugger. ngPAWS relies on browsers for running games, and we are lucky, as most browsers have their own javascript console included.

I'm not going to explain how to use the javascript console, but I will provide you some links. On the other hand, I will let you know which javascript variables contain the ngPAWS flags, objects, connections, etc. so you can check their value or even change it when needed.

Interesting links for learning how to use console:

* [Chrome console](https://developers.google.com/chrome-developer-tools/docs/console)
* [Firefox console](https://developer.mozilla.org/en-US/docs/Tools/Web_Console)
* [Internet Explorer](http://msdn.microsoft.com/es-es/library/gg589507(v=vs.85).aspx)


### ngPAWS internal variables

* You will find the flag values in the flags[] array
* You will find the last player order in the last_player_order variable.
* You will find the remaining player orders buffer in the player_order_buffer variable.
* You will find information about sounds being played in the soundChannels[] array, and number of loops pending in the soundLoopCount[] array.
* Connections are in the connections[] array, and initial connections are at the connections_start[] array
* Multimedia resources are at the resources[] array.
* Object locations are at the objectsLocation[] array, and initial locations at objectsLocation_start[] array.
* Object weights at objectsWeight[] and objectsWeight_start[] arrays.
* Object attributes at objectsAttrLO[], objectsAttrHI[], objectsAttrLO_start[] and objectsAttrHI_start[] arrays. LO is for attributes 0 to 31 and HI for 32 to 64.


To perform the most usual check while debugging an adventure (check value of flag), just write this in the console:

```
flags[34]
```

To change value of a flag, just do:

```
flags[34]=7
```

Please notice that the console doesn't know about [txtpaws](txtpaws) identifiers so you will always need to use the numeric value in the console.

### Switching rooms

The easiest way to move to another room in the game is to type this in the console:

```
ACCgoto(34); // change this to the room you're going to
orderEnteredLoop('LOOK'); // or whatever the "look" command is in your game

```
