# Servicios de autenticación

## Creacion de Usuario cliente:

*  **Endpoint:** api/cliente

*  **Requiere Token:** No

*  **Method:** POST

*  **Párametros:**

Los campos para crear un cliente en la plataforma son:

```
    {
        "fk_user": {
            "email": "",
            "first_name": "",
            "password": ""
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

## Detalles del Usuario cliente:

*  **Endpoint:** api/cliente/detalles/

*  **Requiere Token:** Si

*  **Method:** GET

*  **Párametros:**

Si el usuario posee registro responde:

*  **HTTP 200 OK**

```
{
    "imagen": null,
    "telefono": "0456317899",
    "fk_user": {
        "email": "",
        "username": "",
        "first_name": "",
        "last_name": ""
    }
}
```

En caso contrario responde:

* **404 Not Found**

```
    {

    }
```

## Actualizar datos del Usuario cliente:

*  **Endpoint:** api/cliente/actualizar/

*  **Requiere Token:** Si

*  **Method:** PUT

*  **Párametros:**

Estos son los parametros que puede actualizar
```
    {
        "telefono": "454545",
        "imagen": null,
        "fk_user":{
            "email": "usuario@usuario.com",
            "first_name": "Prueba",
            "last_name": "Actualizada"
            }
    }
```
Si lo datos son correctos responde:
*  **HTTP 200 OK**

y el objeto actualizado:
ejemplo

```
    {
        "telefono": "454545",
        "imagen": null,
        "fk_user":{
            "email": "usuario@usuario.com",
            "username": "nombre_usuario",
            "first_name": "Prueba",
            "last_name": "Actualizada"
            }
}
```

## Inicio de sesión u obtención del token:

*  **Endpoint:** api/auth/token/login

*  **Requiere Token:** No

*  **Method:** POST

*  **Párametros: Si**

Los campos que son obligatorio para crear u obtener el Token son:

```
    {
        "username": "",
        "password": ""
    }
```

Sí las credenciales son correctas, emite el token de la siguiente manera:

ejemplo:

*  **HTTP 200 OK**

```
    {
        "auth_token": "a65bd4ae1da4297a85c1cc25e568d360167c8fcf",
        "user": {
            "username": "admin",
            "groups": [
                {
                    "id": 1,
                    "name": "Admin",
                    "permissions": []
                }
            ]
        }
    }
```

En caso contrario emite el siguiente mensaje:

*  **HTTP 400 Bad Request**

```
    {
        "non_field_errors": [
          "Unable to log in with provided credentials."
        ],
    }
```

## Cierre de sesión y borrado del token:

*  **Endpoint:** api/auth/token/logout

*  **Requiere Token:** Si

*  **Method:** POST

*  **Header:**
**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: NO**

En caso de que el token sea valido envia la siguiente respuesta

*  **HTTP 204 No Content**  y se destruye el token

En caso contrario si obtiene la siguiente respuesta 

*  **401 Unauthorized**

```
    {
        "detail": "Invalid token."
    }
```

## Recuperar cuenta o restaurar contraseña:

*  **Endpoint:** api/auth/users/reset_password/

*  **Requiere Token:** No

*  **Method:** POST

*  **Header:**
**Content-Type: application/json**

*  **Párametros: SI**

```
    {
        "email": "cuenta@cuenta.com"
    }
```
En caso de que el email sea valido envia la siguiente respuesta
* **HTTP 204 No Content**

El cual enviare un email a el usuario, donde debe seguir los pasos.

En caso contrario, si el email que se introduce no se encuentra registrado responde:
*  **HTTP 400 Bad Request**

```
{
    "email": [
        "Este email no se encuentra asociado a ninguna cuenta"
    ]
}
```

Y en caso de que se introduzca un email donde el formato no coincida, responde:
*  **HTTP 400 Bad Request**

```
{
    "email": [
        "Introduzca una dirección de correo electrónico válida."
    ]
}
```

## Confirmar recuperacion de cuenta:
*  **Endpoint:** /api/auth/users/reset_password_confirm/

*  **Requiere Token:** No

*  **Method:** POST

*  **Header:**
**Content-Type: application/json**

*  **Párametros: SI**

Los parametros son los siguientes:

```
    {
        "uid": "",
        "token": "",
        "new_password": ""
    }
```
Donde uid es la primera parte de la cadena enviada en el correo 
ejemplo: /MQ/
y el token es la cadena final enviada al correo:
ejemplo: 5a6-69f2d0031ce9357b7cdb
new_password: es el nuevo valor que tendra la contraseña del usuario

Por lo tanto si se envia con exito los paramtros se obtiene la siguiente respuesta:
*  **HTTP 204 No Content**


En caso contrario puede se pueden obtener las siguientes repuestas:
para el uid ivalido se obtiene:
*  **HTTP 400 Bad Request**

```
    {
        "uid": [
            "Invalid user id or user doesn't exist."
        ]
    }
```

para el token ivalido o vencido se obtiene:
*  **HTTP 400 Bad Request**

```
    {
        "token": [
            "Invalid token for given user."
        ]
    }
```

para una contraseña incorrecta se puede obtener:
*  **HTTP 400 Bad Request**

```
    {
        "new_password": [
            "Esta contraseña es demasiado corta. Debe contener al menos 8 caracteres.",
            "Esta contraseña es demasiado común.",
            "Esta contraseña es completamente numérica."
        ]
    }
```
## Cambiar Contraseña de Usuario:

*  **Endpoint:** api/auth/users/set_password/

*  **Requiere Token:** Si

*  **Method:** POST

*  **Párametros:**

Los campos para cambiar la contraseña de un usuario son:

```
    {
        current_password: 'current1234',
        new_password:'newpass1234',
    }
```
Por lo tanto si se envia con exito los parametros se obtiene la siguiente respuesta:
*  **HTTP 204 No Content**

En caso contrario puede se pueden obtener las siguientes repuestas:
para contraseña actual invalida:
```
    {
        current_password: ["Invalid password."]
    }
```
para nueva contraseña invalida:
```
    {
        new_password: 
            [
                "This password is too common.",
                "This password is entirely numeric.",
                "The password is too similar to the username.",
                "The password is too similar to the first name.",
                "This password is too short. It must contain at least 8 characters.",
            ]
    }
```

# Autenticación por redes Sociales

## Facebook:

Para lograr vincular la cuenta de la red social de facebook, la plataforma tiene habilitado un endpoint para dicha red social.

*  **Endpoint:** api/login/social/token_user/{provider}

*  **Requiere Token:** No

*  **Method:** POST

*  **Header:**
**Content-Type: application/json**

*  **Párametros: SI**

Los parametros que recibe son:

Ejemplo:

```
    {
      "provider": "facebook",
      "code": "AQBPBBTjbdnehj51"
    }
```


Donde code es el parametro que se obtiene al detectar los parametros que responde por url la pagina de autorizacion de facebook.

Los parametros de salida son:

Ejemplo:

```
    {
      "username": "nombreusuario",
      "email": "user@email.com",
      // other user data
      "token": "68ded41d89f6a28da050f882998b2ea1decebbe0"
    }
```

Se recomienda usar Satellizer en el frontend o en la api mobil si se usa JavaScript para integrar de manera correcta la vinculacion con facebook aca un ejemplo de integracion con facebook:

```
    <script src="https://cdn.jsdelivr.net/satellizer/0.15.5/satellizer.min.js"></script>

    angular.module('TokenApp', ['satellizer'])
    .constant('API_URL', 'http://localhost:8000') // la url de la api api
    .config(function($authProvider) {
        $authProvider.facebook({
          url: API_URL + "api/login/social/token_user/facebook",
          clientId: 'facebook_key' //Aqui debe agregar el SOCIAL_AUTH_FACEBOOK_KEY que esta definido en el settings de django o el que esta configurado en el servidor
        });
    })
```
* client_id: 2653625911540101
* secret_key: 9731b367e6afdfcf1f7352d2bb24a135

## Google:

Para lograr vincular la cuenta de la red social de Google, la plataforma tiene habilitado un endpoint para dicha red social.

*  **Endpoint:** api/login/social/token_user/{provider}

*  **Requiere Token:** No

*  **Method:** POST

*  **Header:**
**Content-Type: application/json**

*  **Párametros: SI**

Los parametros que recibe son:

Ejemplo:

```
    {
      "provider": "google-oauth2",
      "code": "AQBPBBTjbdnehj51"
    }
```


Donde code es el parametro que se obtiene al detectar los parametros que responde por url la pagina de autorizacion de google.

Los parametros de salida son:

Ejemplo:

```
    {
      "username": "nombreusuario",
      "email": "user@email.com",
      // other user data
      "token": "68ded41d89f6a28da050f882998b2ea1decebbe0"
    }
```

Se recomienda usar Satellizer en el frontend o en la api mobil si se usa JavaScript para integrar de manera correcta la vinculacion con google aca un ejemplo de integracion con google:

```
    <script src="https://cdn.jsdelivr.net/satellizer/0.15.5/satellizer.min.js"></script>

    angular.module('TokenApp', ['satellizer'])
    .constant('API_URL', 'http://localhost:8000') // la url de la api api
    .config(function($authProvider) {
        $authProvider.google({
              url: API_URL + 'api/login/social/token_user/google-oauth2',
              clientId: 'googleoauth2_key',
              redirectUri: 'https://elresto.com.ar/'   //window.location.origin + '/'
            });
    })
```

* googleoauth2_id: 558538329876-k8hk2mg4hnlde4tpnim1v35vqji6gj01.apps.googleusercontent.com
* googleoauth2_secret: TQK37948KFXEiEXR96gLQssV

Si es necesario tener mayor conocimiento de satellizer, aca se encuentra el enlace al Repositorio [Satellizer](https://github.com/sahat/satellizer)

## Verificación de Authenticacion:

*  **Endpoint:** api/token-auth/check-authentication/

*  **Requiere Token:** Si

*  **Method:** POST

*  **Párametros:** NO

Por lo tanto si el usuario se encuentra autenticado se obtiene la siguiente respuesta:
*  **HTTP 200 OK**

En caso contrario se obtine la siguiente repuesta:

*  **HTTP 401 UNAUTHORIZED**
```
    {
        "detail":"Token invalido."
    }
```