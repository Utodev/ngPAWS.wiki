Muchos [[condactos]] tienen parametros, y pueden ser de muchos tipos (un número de mensaje, de objeto, de flag, etc.) En general, los usaras directamente pero hay una funcionalidad de ngPAWS que libera un montón de versatilidad: la indirección. 

Básicamente, cuando se usa la indirección puedes reemplazar cualquier parámetro con el valor de un flag. Por ejemplo esta orden crea el objeto 89:

`CREATE 89`

Esta otra crea el objeto cuyo número contenga el flag 89:

`CREATE @89`

Así que si el flag 89 vale 3, se crea el objeto 3, si vale 14, se crea el objeto 14, etc.

Puedes usar la indirección en todos los parámetros que acepten un número, pero no en aquellos que requieran una palabra o un texto.

Ejemplo:

Digamos que queremos que los jugadores  puedan dejar objetos que lleven puestos directamente, sin quitárselos antes. En la tabla de respuestas, antes de la entrada con la llamada a AUTOD, podemos hacer lo siguiente, sabien que si el jugador se refiere a un objeto en sus órdenes, su número quedará guardado en el flag 51 por defecto, y que el flag 38 contiene el número de localidad en la que está el jugador:

```
DEJAR _
 NOTEQ 51 255  ; Hay algún objeto referenciado por la orden del jugador?
 WORN @51      ; Si es así, lo llevamos puesto?
 PLACE @51 @38 ; Pon el objeto cuyo número está en el flag 51 en la localidad cuyo número está en el flah 38.
 SYSMESS 39    ; Dejas xxxx
 DONE
```

La indirección es una herramienta poderosa, que permite muchas automatizaciones y reduce el código en muchos casos, pero necesita saber lo que haces, porque puede llevar a situaciones inesperadas. Por ejemplo, en el primer ejemplo, que pasaría si el flag 89 contiene 120 y no hay 120 objetos en la aventura? En situaciones como esa, ngPAWS responde diferente dependiendo del caso: a veces no hace nada (ni malo, ni bueno, nada) y a veces se muestra un mensaje de error que verá el jugador.

Muchas veces los [[flags del sistema]] se usan para la indirección, pero también puedes usar tus propios flags de usuario.