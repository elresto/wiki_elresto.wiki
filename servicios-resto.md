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
