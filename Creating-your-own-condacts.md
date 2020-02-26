To create your own condacts you will need:

1. To know how to program in javascript
2. To know what functions ngPAWS provides you (if you need to interact with objects, locations, etc.)

To create a new condact, just create a new file in the jsl folder, named after the condact, with .jsp extension (javascript plugin). 

Since ngPAWS beta 6 you can also create a "jsl" folder inside your game folder and put plugin files inside. If you do that, those plugins will only be loaded when compiling that game, if you add them to the ngPAWS main JSL folder, then all games will include the plugins, whether they use it or not.

Lets check this sample:

```
//CND SAMPLECONDACT A 0 0 0 0

function ACCsamplecondact()
{
   // Do something here
}
```

First line is the header, it should be a javascript comment line with double slash, followed by the CND characters. Just after that, in capital letters, the condact name, then if the condact is an action, the A character, and if it's a condition, the C character. Also, you can set that value to "W" for waitkey condacts (see below). Finally three values for the parameter types and one last value, always zero, as finalizer. Parameter type 0 means "no parameter".

After the header, a javscript function whose name starts by ACC if condact is action and CND if condact is condition, plus the condact name, in this case in lowercase. If condact is a condition the function should return true (success) or false (fail).

In the sample above we have a condact that does nothing and has no parameters. Let's see a more complicated one:

```
//CND ADDSUM A 1 2 2 0

function ACCaddsum(flagno, value1, value2)
{
 setFlag(flagno, value1+value2)
}
```

In this case the addition of value1 and value2 is stored in flag flagno. Parameter type 1 means it is a flagno, and parameter type 2 means its a "value".

These are the different types for the parameter:

|Type| Function|
|---|----|
|0 | no parameter|
|1 | flagno|
|2 | value |
|3 |percent|
|4 |objno|
|5 |mesno|
|6|sysno|
|7|procno|
|8|locno|
|9|locno+|
|10|adjective|
|11|adverb|
|12|preposition|
|13|noun|
|14|string|
|15|verb|

Should you have any questions about how  make the functions, please check other plugin condacts in the JSL folder, and even the standard condacts found at condacts.js

Important notes:

* The whole condact file is added to the game, if you need global vars, auxiliary functions os whatever, you can add them before or after the condact function, but header must always be first line.
* When using the condacts, try to use standar functions provided by runtime.js (see below)
* Try not to make the condacts CPU intensive.
* If your condacts contain data (global vars) that needs to preserved in a savegame, please check the [hooks](Hooks) section.
* In general, try not to access the objects/locations/flags reading or writing directly the arrays that contain their data. There are several functions made to do that, and though right now they do nothing special ( setFlag function just writes the flag content), in the future they may be doing something else, and your plugin may become outdated.

### Useful functions

|function|used for|
|----|----|
|getFlag(flagno)| gets value of a flag|
|setFlag(flagno, value)| sets valur of a flag|
|loc_here()|gets current player location|
|setConnection(locno1, dirno, locno2)| sets connection from locno1 to locno2 via direction dirno|
|getConnection(locno, dirno)|gets connection from locno in direction dirno|
|filterText(text)|applies sequence tags to a text|
|writeText(text)|writes text|
|writelnText(text)|writes text, then carriage return|
|writeText(filterText(text))|writes text, appliying escape sequences|
|writeObject(objno)|writes object description as it's defined in the database|
|writeText(getObjectFixArticles(objno))| writes object description, replacing articles for more natural speech. i.e. object is named "a pencil", this function returns "the pencil"|
|writeLocation(locno)|writes location description|
|clearScreen()|clears the screen|
|getResourceById(resource_type, id)| gets the filename of a resource by number, or false if not found|
|objectIsNPC(objo)|returns true if objects is NPC|
|objectIsLight(objo)|returns true if objects has light|
|objectIsWearable(objo)|returns true if objects is wearable|
|objectIsContainer(objo)|returns true if objects is container|
|objectIsAttr(objno, attrno)| returns true if object has that attribute (see variables.js for a list of attribute contants|
|objectIsNPC(objno)| Shortcut for objectIsAttr(objno, ATTR_NPC)|
|setObjectLowAttributes(objno, attrs)|sets first 32 attributes of object objno alltogether|
|setObjectHighAttributes(objno, attrs)|sets last32 attributes of object objno alltogether|
|getObjectLowAttributes(objno)|gets first 32 attributes of object objno alltogether|
|getObjectHighAttributes(objno)|gets last 32 attributes of object objno alltogether|
|getObjectLocation(objno)|gets object location|
|setObjectLocation(objno, locno)|moves object to location|
|getObjectWeight(objno)|gets weight of an object|
|getNextFreeAttribute()|gets the number of the first free object attribute (*)|

There are many more, look at runtime.js for more info. Also, remember you can call any other condact that may be of use (CNDat, CNDcarried, ACCprint, ACCoset, etc.)


(*) This function is quite useful if you want to implement a plugin library that allows the writer to handle a new attribute: if your library is being used to handle a new attribute (i.e. aBig for big objects) and you decide to implement it so the aBig attribute is internally the attribute #44, what happens if another library decides to do the same and use #44 as well?. To avoid that, you can use getNextFreeAttribute() in the initialization part of your library, to get a single free attribute number, and from that very moment use it. Another library trying to implement another attribute (i.e. aLiquid) that does the same will receive a different number every time getNexFreeAttribute is called.

### Waitkey condacts

Waitkey condacts are condacts that wait for a key press. They are considered actions so the function inside should start by ACC. ASK plugin condact is a good sample for this kind of condacts.