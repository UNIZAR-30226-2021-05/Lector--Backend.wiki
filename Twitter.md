## Bot de Twitter  
### Publicar en twitter la valoración de un libro
Endpoint: http://lectorbrainbook.herokuapp.com/twitter/<<str:ISBN>>/<<int:puntuacion>>  
Metodo: PUT  
Ejemplo request:
```
http -f PUT http://lectorbrainbook.herokuapp.com/twitter/1312312312312/4
```
Ejemplo response OK:
```
"Libro valorado"
```
Ejemplo response mal:
```
"Error en valoracion, puntuacion incorrecta"
```