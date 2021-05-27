## Libro  
### Obtener datos de un libro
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
    "autor": null,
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
    "autor": null,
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

```
Notas: Todos los campos excepto autor son cadenas con cierta longitud máxima.  
ISBN: max_length = 13. formato: max_length = 5. pathLibro: max_length = 200. portada: max_length = 200. sinopsis: max_length = 1000. titulo: max_length = 30.  
Los atributos ISBN, formato, pathLibro y titulo son obligatorios para que funcione, portada, sinopsis y autor son opcionales. Además, el ISBN no se puede cambiar y el autor debe existir.
En caso de que el libro no exista en la base de datos se creará. En caso de crear el libro será necesario pasarle el campo de autor. Al igual que con el libro, si el autor existe se le asigna el libro, si no existe se crea el autor.



### Obtener lista de libros
Endpoint: http://lectorbrainbook.herokuapp.com/libro/todos/  
Metodo: GET  
Ejemplo request:
```
http  http://lectorbrainbook.herokuapp.com/libro/todos/
```
Ejemplo response OK:
```
[
    {
        "ISBN": "123465789124",
        "autor": "Anon",
        "formato": "txt",
        "pathLibro": "/libros/libroP.txt",
        "portada": "",
        "sinopsis": "",
        "titulo": "prueba54651"
    },
    {
        "ISBN": "123456789123",
        "autor": "Paco",
        "formato": "pdf",
        "pathLibro": "libros/LPrueba_zanvh02.pdf",
        "portada": "Foto.jotapege",
        "sinopsis": "Un poco meh en verdad",
        "titulo": "prueba"
    }
]
```



### Obtener datos de un autor
Endpoint: http://lectorbrainbook.herokuapp.com/libro/autor/<<str:nombre>>  
Metodo: GET  
Ejemplo request:
```
http  http://lectorbrainbook.herokuapp.com/libro/autor/Paco
```
Ejemplo response OK:
```
{
    "nombre": "Paco"
}

```



### Obtener datos de un genero
Endpoint: http://lectorbrainbook.herokuapp.com/libro/autor/<<str:nombre>>  
Metodo: GET  
Ejemplo request:
```
http  http://lectorbrainbook.herokuapp.com/libro/genero/terror
```
Ejemplo response OK:
```
{
    "Libro": [
        "123456789123",
        "123465789124"
    ],
    "genero": "terror"
}
```