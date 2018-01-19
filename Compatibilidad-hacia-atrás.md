### Compatibilidad hacia atrás, o convirtiendo de PAWS o Superglús a ngPAWS

ngPAWS es un fork de Superglus, un clon de PAWS con extensiones que fue a su vez derivado de Paguaglús, un clon de PAW puro. Durante los años de desarollo y debido a las diferencias de las plataformas, la compatibilidad con el PAWS original no es del 100%, e incluso con Superglús hay diferencias (aunque muchas menos).

Si quieres convertir un juego de PAWS a ngPAWS lee el artículo [[Conversión de PAWS a ngPAWS]]. Si quieres convertir de Superglús a ngPAWS lee [[Conversión de Superglús a ngPAWS]]. Probablemente después quieras volver a este artículo para ver los detalles.


### Compatibilidad de los flags del sistema

|FLAG en PAW|FUNCIÓN|SOPORTADO|NOTAS|
|------|------|-------|-------|
|0|FLAG_LIGHT|SI||
|1|FLAG_OBJECTS_CARRIED_COUNT|SI||
|2|FLAG_AUTODEC2|SI||
|3|FLAG_AUTODEC3|SI||
|4|FLAG_AUTODEC4|Ver notas|Decrementado cuando está oscuro y todos los objetos que dan luz estánn ausentes|
|5|FLAG_AUTODEC5|SI||
|6|FLAG_AUTODEC6|SI||
|7|FLAG_AUTODEC7|SI||
|8|FLAG_AUTODEC8|SI||
|9|FLAG_AUTODEC9|SI||
|10|FLAG_AUTODEC10|Ver notas|Decrementado cuando está oscuro y todos los objetos que dan luz estánn ausentes|
|29|FLAG_PICTURE_SETTINGS|NO||
|30|FLAG_SCORE|SI||
|31|FLAG_TURNS_LOW|SI||
|32|FLAG_TURNS_HIGH|SI||
|33|FLAG_VERB|SI||
|34|FLAG_NOUN1|SI||
|35|FLAG_ADJECT1|SI||
|36|FLAG_ADVERB|SI||
|37|FLAG_MAXOBJECTS_CARRIED|SI||
|38|FLAG_LOCATION|SI||
|39|FLAG_TOPLINE|NO||
|40|FLAG_MODE|NO||
|41|FLAG_PROTECT|NO||
|42|FLAG_PROMPT|NO||
|43|FLAG_PREP|SI||
|44|FLAG_NOUN2|SI||
|45|FLAG_ADJECT2|SI||
|46|FLAG_PRONOUN|SI||
|47|FLAG_PRONOUN_ADJECT|SI||
|48|FLAG_TIMEOUT_LENGTH|SI||
|49|FLAG_TIMEOUT_SETTINGS|Ver notas|Solo los bits 0 y 7 son soportados|
|50|FLAG_DOALL_LOC|SI||
|51|FLAG_REFERRED_OBJECT|SI||
|52|FLAG_MAXWEIGHT_CARRIED|SI||
|53|FLAG_OBJECT_LIST_FORMAT|Ver notas|Los bit 7 y 6 funcionan igual, el bit 5 funciona igual que el 7 pero para el condacto [LITSNPC](LITSNPC)|
|54|FLAG_REFERRED_OBJECT_LOCATION|SI||
|55|FLAG_REFERRED_OBJECT_WEIGHT|SI||
|56|FLAG_REFERRED_OBJECT_LOW_ATTRIBUTES|Ver notas|Contiene los 32 atributos de objeto más bajos en lugar de si el objeto es prenda|
|57|FLAG_REFERRED_OBJECT_HIGH_ATTRIBUTES|Ver notas|Contiene los 32 atributos de objeto más altos en lugar de si el objeto es contenedor|

|FLAG de Superglús|FUNCIÓN|SOPORTADO|NOTAS|
|------|------|-------|-------|
|11|FLAG_ESCAPE|Ver notas|Usado por [OBJFOUND](OBJFOUND_ES) y [OBJNOTFOUND](OBJNOTFOUND_ES) pero no usado por [[tags de secuencia]]|
|12|FLAG_PARSER_SETTINGS|SI||


### Compatibilidad de condactos

|Condactos de PAW|SOPORTADO|NOTAS|
|-----------|-----------|----------|
|[AT](AT)|SI||
|[NOTAT](NOTAT)|SI||
|[ATGT](ATGT)|SI||
|[ATLT](ATLT)|SI||
|[PRESENT](PRESENT)|SI||
|[ABSENT](ABSENT)|SI||
|[WORN](WORN)|SI||
|[NOTWORN](NOTWORN)|SI||
|[CARRIED](CARRIED)|SI||
|[NOTCARR](NOTCARR)|SI||
|[CHANCE](CHANCE)|SI||
|[ZERO](ZERO)|SI||
|[NOTZERO](NOTZERO)|SI||
|[EQ](EQ)|SI||
|[GT](GT)|SI||
|[LT](LT)|SI||
|[ADJECT1](ADJECT1)|SI||
|[ADVERB](ADVERB)|SI||
|[INVEN](INVEN)|SI||
|[DESC](DESC)|SI||
|[QUIT](QUIT)|SI||
|[END](END)|SI||
|[DONE](DONE)|SI||
|[OK](OK)|SI||
|[ANYKEY](ANYKEY)|PARCIALL|La implementación es complicada, y el funcionamiento puede ser difícil. Comprueba cada aparición y si no funciona bien considera reemplazarlo por  [BLOCK](BLOCK_ES) o [SOFTBLOCK](SOFTBLOCK_ES)|
|[SAVE](SAVE)|SI||
|[LOAD](LOAD)|SI||
|[TURNS](TURNS)|SI||
|[SCORE](SCORE)|SI||
|[CLS](CLS)|SI||
|[DROPALL](DROPALL)|SI||
|[AUTOG](AUTOG)|SI||
|[AUTOD](AUTOD)|SI||
|[AUTOW](AUTOW)|SI||
|[AUTOR](AUTOR)|SI||
|[PAUSE](PAUSE)|Ver notas|Funciona como en PAWS, pero pausa el juego completamente, así que incluso si hay alguna música sonando se parará|
|[TIMEOUT](TIMEOUT)|SI||
|[GOTO](GOTO)|SI||
|[MESSAGE](MESSAGE)|SI||
|[REMOVE](REMOVE)|SI||
|[GET](GET)|SI||
|[DROP](DROP)|SI||
|[WEAR](WEAR)|SI||
|[DESTROY](DESTROY)|SI||
|[CREATE](CREATE)|SI||
|[SWAP](SWAP)|SI||
|[PLACE](PLACE)|SI||
|[SET](SET)|SI||
|[CLEAR](CLEAR)|SI||
|[PLUS](PLUS)|SI||
|[MINUS](MINUS)|SI||
|[LET](LET)|SI||
|[NEWLINE](NEWLINE)|SI||
|[PRINT](PRINT)|SI||
|[SYSMESS](SYSMESS)|SI||
|[ISAT](ISAT)|SI||
|[COPYOF](COPYOF)|SI||
|[COPYOO](COPYOO)|SI||
|[COPYFO](COPYFO)|SI||
|[COPYFF](COPYFF)|SI||
|[LISTOBJ](LISTOBJ)|SI||
|[EXTERN](EXTERN)|Ver notas|Obviamente, no se puede llamar a código máquina del Z80, el nuevo EXTERN llama a javascript en su lugar, y la sintaxis ha cambiado|
|[RAMSAVE](RAMSAVE)|SI||
|[RAMLOAD](RAMLOAD)|SI||
|[BEEP](BEEP)|Ver notas|Ahora reproduce ficheros de sonido en lugar de tocar notas, y tiene tres parámetros|
|[PAPER](PAPER)|NO|No tiene sentido, se debe hacer con [[tags de secuencia]] o CSS|
|[INK](INK)|NO|No tiene sentido, se debe hacer con [[tags de secuencia]] o CSS|
|[BORDER](BORDER)|NO|No tiene sentido, no existe "borde" como tal|
|[PREP](PREP)|SI||
|[NOUN2](NOUN2)|SI||
|[ADJECT2](ADJECT2)|SI||
|[ADD](ADD)|SI||
|[SUB](SUB)|SI||
|[PARSE](PARSE)|SI||
|[LISTAT](LISTAT)|SI||
|[PROCESS](PROCESS)|SI||
|[SAME](SAME)|SI||
|[MES](MES)|SI||
|[CHARSET](CHARSET)|NO|No tiene sentido, se debe hacer con [[tags de secuencia]] o CSS|
|[NOTEQ](NOTEQ)|SI||
|[NOTSAME](NOTSAME)|SI||
|[MODE](MODE)|Ver notas|El flag 40 se cambia, pero su valor es ignorado|
|[LINE](LINE)|NO|No tiene sentido en HTML|
|[TIME](TIME)|Ver notas|Los flags son modificados, pero solo el primer valor se usa. ngPAWS no produce timeouts en ANYKEY o More..|
|[PICTURE](PICTURE)|SI||
|[DOALL](DOALL)|SI||
|[PROMPT](PROMPT)|Ver notas|El flag 42 se cambia, pero su valor es ignorado|
|[GRAPHIC](GRAPHIC)|Ver notas|Solo 0-1, y funciona como un sistema de haceron/off en los gráficos. El flag 29 no es modificado|
|[ISNOTAT](ISNOTAT)|SI||
|[WEIGH](WEIGH)|SI||
|[PUTIN](PUTIN)|SI||
|[TAKEOUT](TAKEOUT)|SI||
|[NEWTEXT](NEWTEXT)|SI||
|[ABILITY](ABILITY)|SI||
|[WEIGHT](WEIGHT)|SI||
|[RANDOM](RANDOM)|SI||
|[INPUT](INPUT)|NO|Sin sentido en HTML|
|[SAVEAT](SAVEAT)|NO|Sin sentido en HTML|
|[BACKAT](BACKAT)|NO|Sin sentido en HTML|
|[PRINTAT](PRINTAT)|NO|Sin sentido en HTML|
|[WHATO](WHATO)|SI||
|[RESET](RESET)|NO|Para juegos multiparte, no necesario ya|
|[PUTO](PUTO)|SI||
|[NOTDONE](NOTDONE)|SI||
|[AUTOP](AUTOP)|SI||
|[AUTOT](AUTOT)|SI||
|[MOVE](MOVE)|SI||
|[PROTECT](PROTECT)|NO|Sin sentido en HTML|


|Condactos Superglús|ESTADO|NOTAS|
|-----------|-----------|----------|
|[SOUND](SOUND)|SI||
|[OZERO](OZERO)|SI||
|[ONOTZERO](ONOTZERO)|SI||
|[OSET](OSET)|SI||
|[OCLEAR](OCLEAR)|SI||
|[ISLIGHT](ISLIGHT)|SI||
|[ISNOTLIGHT](ISNOTLIGHT)|SI||
|[DEBUG](DEBUG)|NO|Ver [[Depurando errores con la consola javascript]]|
|[WRITE](WRITE)|SI||
|[TRANSCRIPT](TRANSCRIPT)|SI||
|[VERSION](VERSION)|SI||
|[WRITE](WRITE)|SI||
|[WRITELN](WRITELN)|SI||
|[RESTART](RESTART)|SI||
|[ATGE](ATGE)|SI||
|[ATLE](ATLE)|SI||
|[BCLEAR](BCLEAR)|SI||
|[BNEG](BNEG)|SI||
|[BNOTZERO](BNOTZERO)|SI||
|[BREAK](BREAK)|SI||
|[BSET](BSET)|SI||
|[BZERO](BZERO)|SI||
|[CLEAREXIT](CLEAREXIT)|SI||
|[DIV](DIV)|SI||
|[EXITS](EXITS)|SI||
|[FADEIN](FADEIN)|SI||
|[GE](GE)|SI||
|[GETEXIT](GETEXIT)|SI||
|[HELP](HELP)|SI||
|[ISMUSIC](ISMUSIC)|SI||
|[ISNOTMUSIC](ISNOTMUSIC)|SI||
|[ISNOTSOUND](ISNOTSOUND)|SI||
|[ISSOUND](ISSOUND)|SI||
|[LE](LE)|SI||
|[LOG](LOG)|SI||
|[MOD](MOD)|SI||
|[MUL](MUL)|SI||
|[NPCAT](NPCAT)|SI||
|[OBJAT](OBJAT)|SI||
|[OBJFOUND](OBJFOUND)|SI||
|[OBJNOTFOUND](OBJNOTFOUND)|SI||
|[ONEG](ONEG)|SI||
|[PICTUREAT](PICTUREAT)|SI||
|[RANDOMX](RANDOMX)|SI||
|[SETEXIT](SETEXIT)|SI||
|[SETWEIGHT](SETWEIGHT)|SI||
|[SILENCE](SILENCE)|SI||
|[TEXTPIC](TEXTPIC)|SI||
|[VOLUME](VOLUME)|SI||
|[WHATOX](WHATOX)|SI||
|[WHATOX2](WHATOX2)|SI||
|[ZONE](ZONE)|SI||
|[STRETCH](STRETCH)|Ver notas|Pendiente|
|[RNDWRITE](RNDWRITE)|SI||
|[RNDWRITELN](RNDWRITELN)|SI||
|[WINSPLIT](WINSPLIT)|NO||
|[GETKEY](GETKEY)|PARTIAL|La implementación de este condacto en javascript es complicada y probablemente no funcionará en todos los casos, comprobar cada uno detalladamente|

