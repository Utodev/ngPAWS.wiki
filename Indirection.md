Most [[condacts]] have parameters, and they may be of many types (a message number, an object number, flag number, etc.). In general, you will use them straight ahead but there is one feature in ngPAWS that releases a lot of versatility: the indirection.

Basically, when using indirection you can replace any parameter with the content of a flag, for instance if this order creates object 89:

`CREATE 89`

This other order creates object whose number is the value of flag 89:

`CREATE @89`

So if flag 89 value is 3, then object 3 would be created, if flag 89 value is 14, then object 14 is created, etc.

You can use indirection in all parameters that accept a number, but not on those that accept a word or string.

Example:

Let's say we want to allow players to directly drop items they are wearing, without having to remove them first. In the response table, and before the entry with the AUTOD call, we can do the following, knowing that if the player references any object in his/her order, the number of that object will be stored at flag 51 by default, and also knowing current location is stored at flag 38:
```
DROP _
 NOTEQ 51 255  ; Is there any referenced object in the player order? 
 WORN @51      ; Is it worn?
 PLACE @51 @38 ; Place the object whose number is at flag 51 at the location currently at flag 38
 SYSMESS 39    ; You drop xxx
 DONE
```

Indirection is a powerful tool, that allows many automatizations and reduces the code in many cases, but you need to know what you are doing, cause indirection may lead to unexpected situations. For instance, in the first example, what would happen if flag 89 contains 120 and object 120 is not defined? Situations like that, unexpected for ngPAWS, have different results: some times nothing will happen (nor good, nor bad, nothing), other times an error message will be shown, etc.

Many times [[system flags]] are used for indirection, but you can also use your own user flags for that.


