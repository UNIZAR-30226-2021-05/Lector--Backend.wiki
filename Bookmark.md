## Bookmark  
### Obtener bookamrks de un usuario en un libro
Endpoint: http://lectorbrainbook.herokuapp.com/bookmark/<<str:username>>/<<str:ISBN>>  
Metodo: GET  
Ejemplo request:
```
http  http://lectorbrainbook.herokuapp.com/bookmark/alonso/123456789123
```
Ejemplo response OK:
```
[
    {
        "Libro": "123456789123",
        "Usuario": 2,
        "cuerpo": "Bastante guapo",
        "esAnotacion": false,
        "id": 2,
        "offset": 420420,
        "titulo": "blaze it"
    },
    {
        "Libro": "123456789123",
        "Usuario": 2,
        "cuerpo": null,
        "esAnotacion": false,
        "id": 1,
        "offset": 696969,
        "titulo": "Niice"
    }
]
```
Nota: El campo Usuario es el id del usuario al que pertenece en vez del ISBN ya que en los usuarios se han usado modelos predefinidos.



### Modificar datos de un bookmark 
Endpoint: https://lectorbrainbook.herokuapp.com/bookmark/<<str:id>>  
Metodo: POST  
Ejemplo request:  
```
http -f POST http://lectorbrainbook.herokuapp.com/bookmark/2 Libro="123456789123" Usuario="2" offset="420421" titulo="Oooh, que pena"
```

Ejemplo response OK:

```
{
    "Libro": "123456789123",
    "Usuario": 2,
    "cuerpo": "Bastante guapo",
    "esAnotacion": false,
    "id": 2,
    "offset": 420421,
    "titulo": "Oooh, que pena"
}


```
Notas: El titulo es una cadena de longitud máxima 20. El cuerpo es opcional y es tiene longitud máxima 500. 
Los atributos Usuario, Libro, offset y titulo son obligatorios para que funcione, el resto son opcionales.
