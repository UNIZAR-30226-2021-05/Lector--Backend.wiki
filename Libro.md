## Libro  
### Obtener datos de 
Endpoint: http://lectorbrainbook.herokuapp.com/libro/<<str:ISBN>>  
Metodo: GET  
Ejemplo request:
```
 http http://lectorbrainbook.herokuapp.com/libro/1234567890123 'Authorization: Token 071338cfcb51d8ee88daea85d968357f8c47cf89'
```
Ejemplo response OK:
```
{
    "ISBN": "1234567890123",
    "formato": "epub",
    "pathLibro": "jaja ya funciona.risas",
    "portada": "",
    "sinopsis": "Hola",
    "titulo": "prueba4"
}
```
Ejemplo response ERROR: token invalido
```
{
    "detail": "Invalid token."
}
```



### Modificar datos de un libro 
Endpoint: https://lectorbrainbook.herokuapp.com/libro/<<str:ISBN>>  
Metodo: POST
Ejemplo request:  
```
http -f POST http://lectorbrainbook.herokuapp.com/libro/1234567890123 'Authorization: Token 36dca51b97033b158de13a4ecf785af5211c2a15' formato="txt" titulo="Titulo del libro" ISBN="1234567890123" pathLibro="/libros/archivo.extension"
```

Ejemplo response OK:

```
{
    "ISBN": "1234567890123",
    "formato": "txt",
    "pathLibro": "/libros/archivo.extension",
    "portada": "",
    "sinopsis": "Hola",
    "titulo": "Titulo del libro"
}

```
Ejemplo response ERROR: token invalido
```
{
    "detail": "Invalid token."
}

Notas: Todos los campos son cadenas con cierta longitud máxima. ISBN: max_length = 13. formato: max_length = 5. pathLibro: max_length = 200.
portada: max_length = 200. sinopsis: max_length = 1000. titulo: max_length = 30.
Los atributos ISBN, formato, pathLibro y titulo son obligatorios para que funcione, portada y sinopsis son opcionales. Además, el ISBN no se puede cambiar.
```

