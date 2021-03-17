## Usuario  
### Obtener perfil de usuario  
Endpoint: http://lectorbrainbook.herokuapp.com/usuario/<<str:username>>  
Metodo: GET  
Ejemplo request:
```
 http http://lectorbrainbook.herokuapp.com/usuario/pepe 'Authorization: Token 071338cfcb51d8ee88daea85d968357f8c47cf89'
```
Ejemplo response OK:
```
{
    "email": "j@j.com",
    "first_name": "",
    "last_name": "",
    "username": "pepe"
}
```
Ejemplo response ERROR: token invalido
```
{
    "detail": "Invalid token."
}
```



### Modificar perfil de usuario  
Endpoint: https://lectorbrainbook.herokuapp.com/usuario/<<str:username>>  
Metodo: PUT  
Ejemplo request:  
```
http -f PUT http://lectorbrainbook.herokuapp.com/usuario/pepe 'Authorization: Token 071338cfcb51d8ee88daea85d968357f8c47cf89' username=test5 first_name=jhon last_name=kenedy email=j@j.com
```

Ejemplo response OK:

```
{
    "email": "j@j.com",
    "first_name": "jhon",
    "last_name": "kenedy",
    "username": "test5"
}

```
Ejemplo response ERROR: token invalido
```
{
    "detail": "Invalid token."
}

```
