## Libros de un usuario
### Obtener todos los libros de un usuario
Endpoint: http  http://lectorbrainbook.herokuapp.com/usuario/guardar/<<str:username>>  
Metodo: GET  
Ejemplo request:
```
http  http://lectorbrainbook.herokuapp.com/usuario/guardar/alonso
```
Ejemplo response OK:
```
[
    {
        "currentOffset": 0,
        "leyendo": true,
        "libro": "1234567890123"
    },
    {
        "currentOffset": 9993,
        "leyendo": true,
        "libro": "1234567890124"
    }
]
```

### Guardar o crear un libro de un usuario
Endpoint: http  http://lectorbrainbook.herokuapp.com/usuario/guardar/<<str:username>>/<<str:ISBN>>  
Metodo: POST  
Ejemplo request:
```
http  -f POST http://lectorbrainbook.herokuapp.com/usuario/guardar/alonso/1234567890126 currentOffset='123'
```

Ejemplo response OK:
```
{
    "currentOffset": 123,
    "leyendo": true,
    "libro": "1234567890126"
}

```
Nota: En caso de que el usuario no tenga el libro en la lista de guardados se añadirá con los parámetros puestos en la petición.
En caso de que el usuario ya tenga el libro en su lista se modificarán los datos. Además del offset, también es posible cambiar el estado de lectura (leyendo='True' o leyendo='False') y la puntuación del usuario al libro (puntuacion=<<int:0-10>>), aunque la puntuación de momento no sirve para nada.


### Mirar datos de un libro de la lista de un usuario
Endpoint: http  http://lectorbrainbook.herokuapp.com/usuario/guardar/obtener/<<str:username>>/<<str:ISBN>>  
Metodo: GET  
Ejemplo request:
```
http  http://lectorbrainbook.herokuapp.com/usuario/guardar/obtener/alonso/1234567890123
```
Ejemplo response OK:
```
{
    "ISBN": "1234567890124",
    "currentOffset": 123,
    "leyendo": true
}
```

Ejemplo response mal:
```
{
    "error": "El usuario no tiene el libro"
}
```
### Comprobar si un usuario tiene un libro guardado
Endpoint: http  http://lectorbrainbook.herokuapp.com/usuario/guardar/<<str:username>>/<<str:ISBN>>  
Metodo: GET  
Ejemplo request:
```
http  http://lectorbrainbook.herokuapp.com/usuario/guardar/alonso/1234567890123
```
Ejemplo response si:
```
{
    "correcto": "El usuario tiene el libro"
}
```

Ejemplo response no:
```
{
    "error": "El usuario no tiene el libro"
}
```

### Borrar un libro de un usuario
Endpoint: http  http://lectorbrainbook.herokuapp.com/usuario/guardar/delete/<<str:username>>/<<str:ISBN>>  
Metodo: POST  
Ejemplo request:
```
http  -f POST http://lectorbrainbook.herokuapp.com/usuario/guardar/delete/alonso/1234567890126
```

Ejemplo response OK:
```
{
    "Correcto": "Libro eliminado de la lista"
}
```
Ejemplo response mal:
```
{
    "error": "El usuario no tiene guardado el libro"
}
```
