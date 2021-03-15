## Usuario  
### Obtener perfil de usuario  
Endpoint: https://rocky-waters-55301.herokuapp.com/usuario/<str:username>  
Metodo: GET  
Ejemplo request:
```
 http http://127.0.0.1:8000/usuario/test5 'Authorization: Token 071338cfcb51d8ee88daea85d968357f8c47cf89'
```
Ejemplo response OK:
```
{
    "email": "j@j.com",
    "first_name": "",
    "last_name": "",
    "username": "test5"
}
```
Ejemplo response ERROR: token invalido
```
{
    "detail": "Invalid token."
}
```



### Modificar perfil de usuario  
Endpoint: https://rocky-waters-55301.herokuapp.com/usuario/<str:username>
Metodo: PUT  
Ejemplo request:  
´´´
http -f PUT http://127.0.0.1:8000/usuario/test5 'Authorization: Token 071338cfcb51d8ee88daea85d968357f8c47cf89' username=test5 first_name=jhon last_name=kenedy email=j@j.com
´´´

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
