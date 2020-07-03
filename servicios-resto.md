# Servicios para el Resto

## Creacion de Usuario resto:

*  **Endpoint:** api/restaurant/

*  **Requiere Token:** No

*  **Method:** POST

*  **Párametros:**

Los campos para crear un cliente en la plataforma son:

```
    {
        "nombre_local": "Mi Resto",
        "telefono": "0000000000",
        "direccion": "Direccion de mi restaurante",
        "fk_user": {
            "email": "miresto@gmail.com",
            "username": "miresto",
            "first_name": "Resto",
            "last_name": "Restaurante",
            "password": '1234comun123',
            "password2": '1234comun123',
        }
    }
```

Sí todos lo valores son correctos envia la siguiente respuesta:

*  **HTTP 201 Created**

En caso contrario responde los siguientes errores:

```
{
    'fk_user':
        {
            'username':
                [
                    'A user with that username already exists.'
                ],

            'password': 
                [
                    "This field may not be blank.",
                    "This password is too common.",
                    "This password is entirely numeric.",
                    "The password is too similar to the username.",
                    "The password is too similar to the first name.",
                    "This password is too short. It must contain at least 8 characters.",
                ],

            'email':
                [
                    "There is already a user with this email!",
                ]
        }
}
```

## Inicio de sesión u obtención del token:

*  **Endpoint:** api/auth/token/login

*  **Requiere Token:** No

*  **Method:** POST

*  **Párametros:**

```
{
    'username':'miresto',
    'password':'clave1234',
}
```

Si todos los valores son correctos envia la siguiente respuesta
```
{
    "auth_token":"ee0e52094339dce0ec423624d75d444408518cf2",
    "user":
        {
            "username":"miresto",
            "groups":[
                {    
                    "id":2,
                    "name":"Restaurant",
                    "permissions":[]
                }]
        }
}
```
en caso de que el objeto no exista responde:
* **400 Bad Request**
```
    {
        "non_field_errors":["No puede iniciar sesiÃ³n con las credenciales proporcionadas."]
    }
```
## Cierre de sesión y borrado del token:

*  **Endpoint:** api/auth/token/logout

*  **Requiere Token:** Si

*  **Method:** POST

*  **Header:** Content-Type: application/json Authorization: Token

*  **Párametros:** NO

## Restaurantes del usuario resto:

*  **Endpoint:** api/restaurant-atributes/

*  **Requiere Token:** Si

*  **Method:** GET

*  **Párametros:** NO

Si todos los valores son correctos envia la siguiente respuesta
```
[
   {"id_resto":2,
    "fk_user":{
        "email":"miresto@gmail.com",
        "username":"miresto",
        "first_name":"Resto",
        "last_name":"restaurante"},
    "soft_delete":false,
    "logo":"/sources/resto/miresto/logo.png",
    "nombre_local":"Mi resto",
    "nro_tarjeta":"",
    "telefono":"(000) 000 - 000000000",
    "direccion":"Direccion de mi restaurante",
    "reservas":false,
    "takeaway":false,
    "tips":false,
    "has_waiter":true,
    "avg_permanence":"0.00",
    "stop_orders":false,
    "application_fee":"0.00",
    "wait_time":0,
    "receive_noti":true,
    "mp_active":false},

   {"id_resto":1,
    "fk_user":{
        "email":"miresto_2@gmail.com",
        "username":"miresto2",
        "first_name":"Mi Restaurante",
        "last_name":"Otro"},
    "soft_delete":false,
    "logo":"/sources/resto/miresto2/logo2.png",
    "nombre_local":"Mi restaurante Otro Sucursal",
    "nro_tarjeta":"",
    "telefono":"(000) 000 - 0000000",
    "direccion":"Mi otra direccion",
    "reservas":false,
    "takeaway":false,
    "tips":false,
    "has_waiter":true,
    "avg_permanence":"0.00",
    "stop_orders":false,
    "application_fee":"0.00",
    "wait_time":0,
    "receive_noti":true,
    "mp_active":false}
 ]

```
## Info de un Restaurante perteneciente a Usuario Resto

*  **Endpoint:** api/restaurant-atributes/pk

*  **Requiere Token:** Si

*  **Method:** GET

*  **Párametros:** Si, solo en la url el pk del resto solicitado

Si todos los valores son correctos envia la siguiente respuesta
```
{
    [
        {
            "id_resto":2,
            "fk_user":{
                "email":"miresto@gmail.com",
                "username":"miresto",
                "first_name":"Resto",
                "last_name":"restaurante"},
            "soft_delete":false,
            "logo":"/sources/resto/miresto/logo.png",
            "nombre_local":"Mi resto",
            "nro_tarjeta":"",
            "telefono":"(000) 000 - 000000000",
            "direccion":"Direccion de mi restaurante",
            "reservas":false,
            "takeaway":false,
            "tips":false,
            "has_waiter":true,
            "avg_permanence":"0.00",
            "stop_orders":false,
            "application_fee":"0.00",
            "wait_time":0,
            "receive_noti":true,
            "mp_active":false
         },
    ]
}
```
en caso de que el objeto no exista responde:
* **403 Forbidden**
```
    {
        "detail":"Este usuario no pertenece al restaurant"
    }
```