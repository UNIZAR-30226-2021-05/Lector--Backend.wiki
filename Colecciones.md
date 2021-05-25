## Colecciones 

### Obtener lista de colecciones 
Endpoint: http://lectorbrainbook.herokuapp.com/usuario/coleccion/<<str:username>>  
Metodo: GET  
Ejemplo request:
```
 http https://lectorbrainbook.herokuapp.com/usuario/coleccion/diego/comedia
```
Ejemplo response OK:
```
### Obtener colección 
Endpoint: http://lectorbrainbook.herokuapp.com/usuario/coleccion/<<str:username>>  
Metodo: GET  
Ejemplo request:
```
 http https://lectorbrainbook.herokuapp.com/usuario/coleccion/diego/comedia
```
Ejemplo response OK:
```
[
    {
        "titulo": "accion"
    },
    {
        "titulo": "comedia"
    },
    {
        "titulo": "dd"
    },
    {
        "titulo": "de"
    },
    {
        "titulo": "kk"
    }
]

```
Ejemplo response no tienes colecciones
```
[]
```  

### Obtener colección 
Endpoint: http://lectorbrainbook.herokuapp.com/usuario/coleccion/<<str:username>>/<<str:titulo>> 
Metodo: GET  
Ejemplo request:
```
 http https://lectorbrainbook.herokuapp.com/usuario/coleccion/diego/comedia
```
Ejemplo response OK:
```
{
    "libros": [
        {
            "ISBN": "9783552051911",
            "autor": null,
            "formato": "epub",
            "pathLibro": "/",
            "portada": "",
            "sinopsis": "",
            "titulo": "las_uvas_de_la_ira"
        }
    ],
    "titulo": "comedia"
}


```
Ejemplo response ERROR: No existe coleccion
```
{'error': 'No existe coleccion'}
```  

### Crear colección 
Endpoint: http://lectorbrainbook.herokuapp.com/usuario/coleccion/<<str:username>>  
Metodo: PUT  
Ejemplo request:
```
 http https://lectorbrainbook.herokuapp.com/usuario/coleccion/diego 'Authorization: Token 071338cfcb51d8ee88daea85d968357f8c47cf89' titulo=comedia libros=9783552051911,753216987965,12326549878
```
Ejemplo response OK:
```
{
    "correcto": "Coleccion añadida"
}


```
Ejemplo response ERROR: Ya existe coleccion
```
{'error': 'Ya existe coleccion'}
```

### Renombrar colección 
Endpoint: http://lectorbrainbook.herokuapp.com/usuario/coleccion/rename/<<str:username>>  
Metodo: PUT  
Ejemplo request:
```
 http https://lectorbrainbook.herokuapp.com/usuario/coleccion/rename/diego 'Authorization: Token 071338cfcb51d8ee88daea85d968357f8c47cf89' oldTitulo=comedia newTitulo=comediaGriega
```
Ejemplo response OK:
```
{'Correcto':'Coleccion renombrada'}


```
Ejemplo response ERROR: newTitulo está vacío
```
{'error': 'Nuevo titulo vacio'}
```
```
Ejemplo response ERROR: No existe coleccion
```
{'error': 'No existe coleccion'}
```

```
Ejemplo response ERROR: No existe coleccion
```
{'error': 'No existe coleccion'}
```  

### Eliminar colección 
Endpoint: http://lectorbrainbook.herokuapp.com/usuario/coleccion/delete/<<str:username>>  
Metodo: PUT  
Ejemplo request:
```
 http https://lectorbrainbook.herokuapp.com/usuario/coleccion/delete/diego 'Authorization: Token 071338cfcb51d8ee88daea85d968357f8c47cf89' titulo=comedia
```
Ejemplo response OK:
```
{'Correcto':'Coleccion eliminada'}


```
Ejemplo response ERROR: No existe coleccion
```
{'error': 'No existe coleccion'}
```
