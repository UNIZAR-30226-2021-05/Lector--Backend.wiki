## Autenticación  
### Login
Endpoint: http://lectorbrainbook.herokuapp.com/rest-auth/login/  
Método: POST  
#### RESPUESTA: "key" es el token de sesión que hay que guardar en la cache del front para poder mantener la sesión del usuario.     
####            Cualquier otra petición a la API requerirá el campo:  
```Authorization: Token 1edc93f46800f0c2016c33c9c31377ca39fe0bdb'```  

Ejemplo request con username:   
```
http -f POST http://lectorbrainbook.herokuapp.com/rest-auth/login/ username=diego password=ejemplopass
```
Ejemplo request con email: 
```
http -f POST http://lectorbrainbook.herokuapp.com/rest-auth/login/ email=ejemplo@hotmail.com password=ejemplopass  
```

Ejemplo response OK:  
```
{
    "key": "1edc93f46800f0c2016c33c9c31377ca39fe0bdb"
}
```
Ejemplo response ERROR: Credenciales invalidas    
```
{
    "non_field_errors": [
        "Unable to log in with provided credentials."
    ]
}

```

### Registro  
Endpoint: http://lectorbrainbook.herokuapp.com/rest-auth/registration/  
Método: POST  
#### RESPUESTA: "key" es el token de sesión que hay que guardar en la cache del front para poder mantener la sesión del usuario.     
####            Cualquier otra petición a la API requerirá el campo:  
```Authorization: Token 1edc93f46800f0c2016c33c9c31377ca39fe0bdb'```  
Ejemplo request:  
```
http -f POST http://lectorbrainbook.herokuapp.com/rest-auth/registration/ username=diego email=ejemplo@e.com password1=ejemplopass password2=ejemplopass
```

Ejemplo response OK:
```
{
    "key": "db5c1ad13d2f3dea39181346b04f9532454e5f09"
}
```

Ejemplo response ERROR:usuario existe
```
{
    "email": [
        "A user is already registered with this e-mail address."
    ],
    "username": [
        "A user with that username already exists."
    ]
}

```
### Cambio contraseña  
Endpoint: http://lectorbrainbook.herokuapp.com/rest-auth/registration/  
Método: POST  
Ejemplo request:  
```
http -f POST http://lectorbrainbook.herokuapp.com/rest-auth/password/change/ 'Authorization: Token dacf1bf591eb3d18b30679f4cf6c7b4563b158e9' new_password1=12345678 new_password2=12345678
```
Ejemplo response OK
```
{
    "detail": "New password has been saved."
}
```