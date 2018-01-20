In any message in ngPAWS, whether is an object text, location text, message, texts made by [WRITE](WRITE) condact, etc. you can add sequence tags. A sequence tag is a group of special characters that when are about to be printed will be changed into something else.

For instance, we only have a message for taking an object ("You take ") so in order to use that message for any object the message is actually defined as "You take {OREF}", and when is about to be printed that {OREF} is replaced by the description of the object referenced by the current player order.

Please see below for the list of sequence tags avaliable, each one illustrated with an example. Sequence tags can be nested, check below the table to understand what that means.

| SEQUENCE TAG        | DESCRIPTION           |
| ------------- |-------------|
|{URL&#124;http://www.google.com &#124;google}|displays a link to Google with text "google", opens in a different tab|
| {CLASS&#124;testclass&#124;hello} | displays "hello" using the "testclass" class |
| {STYLE&#124;display:block;margin:3px&#124;hello}| displays "hello" using the CSS inline style "display:block;margin:3px"|
| {INK&#124;red&#124;hello} | displays "hello" using text color red. You can use any CSS color (either color names like red, blue, yellow or RGB described color like #77AA89). For details about color selection see: http://www.w3schools.com/cssref/css_colornames.asp and http://www.w3schools.com/cssref/css_colors.asp|
| {PAPER&#124;blue&#124;hello} | displays "hello" using blue background color. Same rules for color than on INK applies.|
| {FLAG&#124;38} | displays flag flagno value .|
| {OREF} | Displays the object description for the object referred by the current player order. It can also be obtained by using the underscore character '_', for original PAWS compatibility but is not recommended.|
| {OBJECT&#124;flagno} | displays the object description for the object referred by the contents of flag flagno. Please note the flag must be specifiead by number (can't use [txtpaws](txtpaws) identifiers). {OREF} is sohrtcut for {OBJECT&#124;51}|
| {WEIGHT&#124;flagno} | displays the weight of object referred by flag flagno contents|
| {OLOCATION&#124;flagno} | displays the current location of object referred by flag flagno contents|
| {LOCATION&#124;flagno} | displays the location description for location referred by flag flagno contents|
| {EXITS&#124;locno&#124;mesno} | displays the same text as the [EXITS](EXITS) condact|
| {MESSAGE&#124;flagno} | displays the message referred by flag flagno contents|
| {SYSMESS&#124;flagno} | displays the system message referred by flag flagno contents|
| {TEXTPIC&#124;sample.jpg&#124;orientation} | draws image sample.jpg. Image must be at the "dat" folder. Check [TEXTPIC](TEXTPIC) condact to understand orientation parameter|
| {ACTION&#124;examine key&#124;key} | Displays a link with text "key" that when clicked automatically sends the order "examine key"|
| {RESTART&#124;restart} | displays a link with text "restart" that when clicked restarts the game|
| {PROCESS&#124;value} | runs process number "value". Please notice that it's not recommended that the process displays any text as it will be printed before the message been evaluated. Common use of this sequence tag is ensuring that every time a given message is displayed some background action is executed too|
| {EXTERN&#124;ACCsave()&#124;SAVE} | displays a link "SAVE" that launches the javascript "ACCSave()". If you know how to use javascript you can put whatever javascript code to be run by the link,and you can add new functionalities using libraries (see [[expanding ngPAWS libraries]] section)|
| {OPRO}| It's replaced by the pronoun that may refer to the currently referenced object. In general is used for sentences like "You don't think punching {OPRO} is a good idea", where {OPRO} would be replaced by him/her/it/them depending on [[object attributes]](aMale, aFemale/aNeuter/aPlural).
| {TOOLTIP &#124;tooltip text &#124; text} | Allows a tooltip to appear when player moves mouse over some text. There is a short version of this sequence tag named just TT {TT &#124; tooltip text &#124; text}

Notes:

* Sequence tags can be nested, what means if for instance we want yellow background and red text we can do:

{PAPER|yellow|{INK|red|hello}} that is nesting {INK|red|hello} into  {PAPER|yellow|_____}.

* If you know how to program in javascript (or someone else can help you), you can create your own sequence tags. Plase see the [hooks](hooks) section in order to know how.


### Legacy sequence tags

* For compatibility with PAWS, the underscore char will be replaced by the current referred object if any, just as {OREF} does, but withouth replacing "a" with "the", "some" with "the" articles, etc.

* Also, to allow writing blank spaces at the end of lines, when the editor used does not save them, you can use the ¬ character, that will be replaced by a space.

* Finally, adding \n to text forces a line break.