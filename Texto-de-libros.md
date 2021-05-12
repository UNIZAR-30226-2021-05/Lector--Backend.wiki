# Offset
Endpoit: http://lectorbrainbook.herokuapp.com/libro/offset/<str:file>/<int:ini_offset>/<int:characters>


Metodo: GET 

Ejemplo request:
```
https://lectorbrainbook.herokuapp.com/libro/offset/Don_Quijote_de_la_Mancha-Cervantes_Miguel.epub/100/900
```

Ejemplo response OK:
```
{
         "text": "ico¡Esperamos que lo disfrutéis!\n\nEl ingenioso hidalgo Don Quijote de la Mancha\nMiguel Cervantes\n\nEl ingenioso hidalgo Don Quijote de la Mancha\nMiguel Cervantes\nEl ingenioso hidalgo Don Quijote de la Mancha\n\n\nTASA\n\nYo, Juan Gallo de Andrada, escribano de Cámara del Rey nuestro\nseñor, de los que residen en su Consejo, certifico y doy fe que,\nhabiendo visto por los señores dél un libro intitulado El ingenioso\nhidalgo de la Mancha, compuesto por Miguel de Cervantes Saavedra,\ntasaron cada pliego del dicho libro a tres maravedís y medio; el\ncual tiene ochenta y tres pliegos, que al dicho precio monta el\ndicho libro docientos y noventa maravedís y medio, en que se ha de\nvender en papel; y dieron licencia para que a este precio se pueda\nvender, y mandaron que esta tasa se ponga al principio del dicho\nlibro, y no se pueda vender sin ella. Y, para que dello conste, di\nla presente en Valladolid,",
    "finalOffset": 999,
    "realCharacters": 899
 }
```

Otros ejemplos:
```
https://lectorbrainbook.herokuapp.com/libro/offset/sample1.txt/20/90
https://lectorbrainbook.herokuapp.com/libro/offset/sample.pdf/20/90
```