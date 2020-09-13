# Servicios disponibles para los clientes del Restaurante


Cuando se escanea el QR se obtiene el identificado del restaurante {resto_id} y el identificador de la silla {sit_id}

Con esos dos parametros se pueden consultar los siguientes servicios como usuario cliente:


## Obtener el menu dado una posicion(silla o mesa):
*  **Endpoint:** api/obtener-menu/{sit_id}/

*  **Requiere Token:** Si

*  **Method:** GET

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Si, solo el de la url {sit_id}**

Si el objeto existe se obtiene la siguiente respuesta:
*  **HTTP 200 OK**

ejemplo:
```
    {
        "id": 3,
        "soft_delete": false,
        "name": "Menu-Prueba",
        "table_service": "0.32",
        "mp_items_id": "476493012-4b9a2ad7-a9d6-4b35-a6e1-c3a5d1a91532",
        "restaurant": 1,
        "occupied": 0 // ocupado: 1 - no cupado: 0
    }
```
en caso de que el objeto no exista responde:
* **404 Not Found**
```
    {
        "detail": "No encontrado."
    }
```

## Listar grupo de categorías:

*  **Endpoint:** api/menu-group/

*  **Requiere Token:** Si

*  **Method:** GET

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Si**

Parametros que se usan para el filtrado son:

"menu": Filtra por el menu
"name": Filtra el nombre la categoria

Responde la lista de categorias (grupo de menu) que se encuentra asociados al menu

*  **HTTP 200 OK**

ejemplo:

```
    {
        "id": 3,
        "name": "bebidas frías",
        "menu": 1,
        "sub_category": None,
        "order": 4
    },
    {
        "id": 4,
        "name": "bebidas calientes",
        "menu": 1,
        "sub_category": None,
        "order": 4
    }
```

Puede Hacer un filtrado por el parametro {menu} de la siguiente manera:
ejemplo:

```
    api/menu/?menu=1
```
responde:
```
    {
        "count": 1,
        "next": null,
        "previous": null,
        "results":[
            {
              "id": 3,
              "name": "bebidas frías",
              "menu": 1,
              "sub_category": None,
              "order": 4
            },
            {
                "id": 4,
                "name": "bebidas calientes",
                "menu": 1,
                "sub_category": None,
                "order": 5
            }
        ]
}
```

## Listar los platos:

*  **Endpoint:** api/dish/

*  **Requiere Token:** Si

*  **Method:** GET

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Si**

Parametros que se usan para el filtrado son:

* "sit": Filtra por el menu del sit
* "menu_group": Filtra el resultado por la categoria 
* "menu_group__menu": Filtra el resultado por el menu
* "menu_group__menu__restaurant": Filtra el resutlado por el restaurante

Parametros que se usan para el paginado son:

* "paginate": Para desactivar la paginacion se envia igual a cero (paginate=0)
```
localhost:8000/api/dish/?sit=999&menu_group=338&paginate=0
```
* "page": numero de pagina
* "size": numero de items por pagina

```
#para recibir los 10 primeros items de la categoria
localhost:8000/api/dish/?sit=999&menu_group=338&page=1&size=10
```
Para el caso del usuario cliente, se debe enviar al menos el parametro "sit" para localizar la busqueda a un menu especifico del "sit", esto hara que se listen los platos asociados al menu para ese sit.

Estos parametros deben enviarse por GET desde la url de la siguiente manera;

*  **Endpoint:** api/dish/?{parametro}

ejemplos:

Si se desea filtrar una por un parametro

```
localhost:8000/api/dish/?sit=1
```

```
localhost:8000/api/dish/?menu_group=1
```

Si se desea filtrar por varios parametros

```
localhost:8000/api/dish/?sit=1&menu_group=1&menu_group__menu=2&menu_group__menu__restaurant=2
```

## Crear ordenes:

*  **Endpoint:** api/ordenes/

*  **Requiere Token:** Si

*  **Method:** POST

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Si**

Status de la orden:

    NUEVO = '1'

    EN_PREPARACION = '2'

    RECHAZADO = '3'

    ENTREGADO = '4'
    
    CIERRE_MESA = '5'

Se permite hacer varias ordenes desde a la misma mesa o silla, se debe enviar un arreglo de la siguiente manera:

```
   {
    "ordenes":  
        [ 
            {
             "fk_sit":1,
             "fk_dish":2,
             "status":2,
             "quantity":1,
             "extra_commentary": "Sin tomates"
            },
            {
             "fk_sit":1,
             "fk_dish":1,
             "status":2,
             "quantity":1,
             "extra_commentary": "Con queso"
            }
       ]
    }
```

Si los parametros son correctos responde:

*  **HTTP 201 Created**

Si el puesto esta ocupado, envia la siguiente respuesta:

*  **HTTP 401 Forbidden**
```
    {
        "detail": "No se puede realizar la orden, el lugar esta ocupado"
    }
```
Si el puesto tiene una orden de pago pendiente, envia la siguiente respuesta:

*  **HTTP 401 Forbiden**
```
    {
        "detail": "No se puede realizar la orden, antes se deben abonar las ordenes pendientes."
    }
```
## Listar orden por asiento:

*  **Endpoint:** api/ordenes/?fk_sit={pk}

*  **Requiere Token:** Si

*  **Method:** GET

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Si**

Parametro que se usan para el filtrado son:

"fk_sit": Filtra por el menu del sit

Para el caso del usuario cliente, se debe enviar al menos el parametro "fk_sit" para localizar la busqueda a un menu especifico del "fk_sit", esto hara que se listen las ordenes asociadas al usuario logeado y a la silla o mesa donde se realizo la orden.

ejemplos:

Si se desea filtrar una por un parametro

```
localhost:8000/api/dish/?fk_sit=1
```
responde:
*  **HTTP 200 OK**

Y la orden que solicito el usuario si no ha sido rechazado o cancelada

```
    [
        {
            "id": 1,
            "soft_delete": false,
            "status": "2",
            "quantity": 1,
            "extra_commentary": "Sin tomates",
            "fk_sit": 1,
            "fk_dish": 10,
            "fk_user_client": 1
        },
        {
            "id": 2,
            "soft_delete": false,
            "status": "2",
            "quantity": 1,
            "extra_commentary": "Con queso",
            "fk_sit": 1,
            "fk_dish": 12,
            "fk_user_client": 1
        }
    ]
```


## Solicitar Mozo:

*  **Endpoint:** api/llamar-mozo/{pk}/

*  **Requiere Token:** Si

*  **Method:** PUT

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Solo el del identificado del asiento (mesa o silla) {pk}**

{pk}: parametro del identificador del asiento.

A nivel general se obtiene la siguiente respuesta si el restaurante no posee mozos:

*  **HTTP 401 Forbidden**

```
    {
        "datail": "Este restaurante no posee mozos"
    }
```

Si el usuario es un cliente, se pueden obtener la siguientes respuestas:

*  **200 OK**

```
    {
        "datail": "Se solicito el mozo para la mesa o silla nueva"
    }
```
Si se hacen varias solicitudes al mismo tiempo. responde

*  **HTTP 226 IM Used**

```
    {
        "detail": "Espera una momento, el mozo pronto estara en la mesa {object}"
    }
```

Si el cliente no ha generador ordenes sobre la mesa o silla responde de la siguiente manera:

*  **HTTP 401 Forbidden**

```
    {
        "detail": "No puede solicitar a un mozo, porque no has generado una orden, en la mesa: {object}."
    }
```

Si la orden se encuentra cerrada o rechazada, responde:

*  **HTTP 401 Forbidden**

```
    {
        "detail": "No puede solicitar a un mozo, la orden ya se encuentra rechaza o la mesa ya se cerro."
    }
```


## Cancelar orden:

*  **Endpoint:** /api/ordenes/{pk}/cancelar-orden/

*  **Requiere Token:** Si

*  **Method:** PUT

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Solo el del identificado de la orden {pk}**

Opcional se puede enviar el parametro:

```
    {
        "extra_commentary": "No me gusto la presentacion del plato"
    }
```

La orden se cancela solo cuando no ha sido aceptada por el restaurante.

*  **HTTP 200 OK**

```
    {
        "status": "Fue cambiado el status de la orden se rechazo o cancelo por parte del cliente"
    }
```


Si la orden fue cancelada y se vuelve a realizar la peticion, responde:

*  **HTTP 401 Forbidden**

```
    {
        "detail": "La orden ya fue cancelada"
    }
```

Si la orden fue aceptada por el restaurante y quiere cancelar, responde:

*  **HTTP 401 Forbidden**

```
    {
        "detail": "La orden no se puede cancelar ya fue aceptada por el restaurante."
    }
```

Si es un usuario distinto al que genero la orden, responde:

*  **HTTP 401 Forbidden**

```
    {
        "detail": "Disculpe usted no realizo esta orden."
    }
```


~~## Generar Preferencia de pago sobre una orden:~~


~~*  **Endpoint:** api/pagar-orden/{pk_orderdish}/~~
~~*  **Requiere Token:** Si~~
~~*  **Method:** GET~~
~~*  **Header:**~~


~~Si el usuario cliente es el que genero la orden se crea la preferencia de pago en mercado pago responde lo siguiente:~~

~~*  **HTTP 200 OK**~~

~~ejemplo:~~
```
    ~~{~~
        ~~"detail": "Se creo el checkout para realizar elpago puede ingresar en la siguiente direccion",~~
        ~~"init_point": "https://www.mercadopago.com.ar/checkout/v1/redirect?pref_id=476493012-4420fc57-2b2e-4974-99da-2e2e0cc8aae8",~~
        ~~"url_modo_prueba": "https://sandbox.mercadopago.com.ar/checkout/v1/redirect?pref_id=476493012-4420fc57-2b2e-4974-99da-2e2e0cc8aae8",~~
        ~~"id_preferences": "476493012-4420fc57-2b2e-4974-99da-2e2e0cc8aae8"~~
    }~~
```

~~Si se quiere generar una preferencia de pago que ya existe, genera la siguiente respuesta:~~

~~*  **HTTP 208 Already Reported**~~

```
    {
        ~~"endpoint": "http://localhost:8000/api/obtener-preferencia-pago/{pk_orderdish}/",~~
        ~~"id_preferences": "476493012-4420fc57-2b2e-4974-99da-2e2e0cc8aae8",~~
        ~~"datail": "Ya existe una preferencia de pago para esta orden, puedes consultar el identificador de la preferenciaes: 476493012-4420fc57-2b2e-4974-99da-2e2e0cc8aae8",~~
        ~~"url": "https://api.mercadopago.com/checkout/preferences/476493012-4420fc57-2b2e-4974-99da-2e2e0cc8aae8/?access_token=TEST-53762141572013-102420-00530277dc925264cfe2dcf6a003226a-476493012"~~
    ~~}~~
```

~~Si es un usuario que no genero la orden da la siguiente respuesta: ~~

~~* **400 Bad Requestd**~~
```
~~    {~~
~~        "datail": "El usuario {{objec_user}}, no creo esta orden"~~
~~    }~~
```



## Crear Preferencia de pago sobre una o N ordenes:

*  **Endpoint:** api/pagar-orden/

*  **Requiere Token:** Si

*  **Method:** POST

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**


Se debe enviar un arreglo como el siguiente para crear el pago de 1 o N ordenes ejemplo:

```
    { 
        "payment_orders": [
            {"pk": 27},
            {"pk": 28},
            .,
            .,
            .,
            {"pk": N}
        ]
    }
```

Donde el parametro "payment_orders" es el arreglo que contiene los pk de las ordenes.

Si el usuario cliente es el que genero la orden se crea la preferencia de pago en mercado pago responde lo siguiente:

*  **HTTP 200 OK**

ejemplo:
```
    {
        "detail": "Se creo el checkout para realizar elpago puede ingresar en la siguiente direccion",
        "init_point": "https://www.mercadopago.com.ar/checkout/v1/redirect?pref_id=476493012-4420fc57-2b2e-4974-99da-2e2e0cc8aae8",
        "url_modo_prueba": "https://sandbox.mercadopago.com.ar/checkout/v1/redirect?pref_id=476493012-4420fc57-2b2e-4974-99da-2e2e0cc8aae8",
        "id_preferences": "476493012-4420fc57-2b2e-4974-99da-2e2e0cc8aae8"
    }
```

Los mensajes de error que puden surgir son los siguientes:

Sí las ordenes que se encuentran en el arreglo pertenecen a diferentes posiciones, responde:

*  **HTTP 401 Forbidden**

```
    {
        "detail": "No puedes crear un pago de una orden que se encuentra en otra posición."
    }
```

*  **HTTP 401 Forbidden**

Sí las ordenes que se envian pertenecen a distintos clientes:

```
    {
        "detail": "No puedes crear un pago de una orden con varios clientes."
    } 
```

*  **HTTP 401 Forbidden**
Sí las ordenes no pertenecen al cliente:

```
    {
        "detail": "No puede crear un pago, usted no es el cliente que realizo la orden."
    } 
```

Si las ordenes ya tienen una preferencia de pago:

*  **HTTP 401 Forbidden**

```
    {
        "detail": "No puede crear un pago de orden con una preferencia ya creada, exiten {count} número de ordenes con preferencias de pago."
    } 
```

Si las ordenes se estan procesando por pago en efectivo:

*  **HTTP 401 Forbidden**

```
    {
        "detail": "No puede crear un pago de orden con una preferencia ya creada, exiten {count} número de ordenes que se procesaron como pago en efectivo."
    } 

```

Si no se envia el arreglo con los pk de la orden:

*  **HTTP 400**

```
    {
        "detail": "Debe enviar el parametro payment_orders con el arreglo ejemplo: {'payment_orders': ['pk':1, 'pk':2]}"
    }

```

## Obtener Preferencia de pago sobre una orden:


*  **Endpoint:** api/obtener-preferencia-pago/{pk_orderdish}/

*  **Requiere Token:** Si

*  **Method:** GET

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

Si el usuario cliente es el que genero la orden puede obtener la preferencia de pago, responde los siguiente:
*  **HTTP 200 OK**

ejemplo:
```
    {
        "response":{
            "expiration_date_from": null,
            "processing_modes":[],
            "payment_methods":{"default_installments": null, "default_payment_method_id": null, "installments": null, "excluded_payment_types":[{"id": ""…},
            "expiration_date_to": null,
            "expires": false,
            "id": "476493012-9ecec82d-5e6b-425a-9e4a-dbadeecca8b9",
            "notification_url": null,
            "payer":{"email": "", "name": "", "surname": "", "phone":{"number": "",…},
            "marketplace": "MP-MKT-53762141572013",
            "external_reference": "",
            "items":[
                {"currency_id": "ARS", "quantity": 1, "unit_price": 10, "category_id": "",…}
            ],
            "operation_type": "regular_payment",
            "client_id": "53762141572013",
            "sandbox_init_point": "https://sandbox.mercadopago.com.ar/checkout/v1/redirect?pref_id=476493012-9ecec82d-5e6b-425a-9e4a-dbadeecca8b9",
            "collector_id": 476493012,
            "additional_info": "",
            "auto_return": "",
            "metadata":{},
            "marketplace_fee": 2.25,
            "shipments":{
            "receiver_address":{"street_name": "", "floor": "", "apartment": "", "zip_code": "",…}
            },
            "date_created": "2019-10-28T10:37:26.921-04:00",
            "binary_mode": false,
            "back_urls":{
                "pending": "http://localhost:8000/pending/",
                "success": "http://localhost:8000/success/",
                "failure": "http://localhost:8000/fail/"
            },
            "init_point": "https://www.mercadopago.com.ar/checkout/v1/redirect?pref_id=476493012-9ecec82d-5e6b-425a-9e4a-dbadeecca8b9"
        },
        "status": 200
    }
```

Si es un usuario que no genero la orden da la siguiente respuesta: 

* **400 Bad Requestd**

```
    {
        "datail": "El usuario {{objec_user}}, no creo esta orden"
    }
```

Y si el usuario desea obtener una orden que no se ha generado obtiene la siguiente respuesta:

* **400 Bad Requestd**

```
    {
        "datail": "No se ha generado la orden de pago"
    }
```

## Cancelar Preferencia de Pago Mercado Pago:

*  **Endpoint:** /api/pagar-orden/{pk}/cancelar-mercadopago/

*  **Requiere Token:** Si

*  **Method:** POST

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Solo el del identificado de la orden {pk}**

*  **HTTP 200 OK**

```
    {
        "detail": "Se ha cancelado correctamente el pago de la orden {pk}."
    }
```


# Liberar mesa:

*  **Endpoint:** api/ordenes/{pk_sit}/liberar-mesa/
*  **Requiere Token:** Si
*  **Method:** PUT
*  **Header:**

Se habilita este endpoint temporalmente para librar mesas desde el ususario que creo una orden

Si el usuario fue el que genero la orden retorna la siguiente respuesta:

```
    {
        "detail": "Se libero la mesa: {{objec_sit.i_name}}"
    }
```

## Cerrar mesa:

*  **Endpoint:** /api/sit/{pk_sit}/cerrar-mesa/

*  **Requiere Token:** Si

*  **Method:** PUT

*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**


Si el usuario fue el que ocupo la mesa, retorna la siguiente respuesta:

*  **HTTP 200 OK**
```
    {
        "detail": "Se cerro la mesa S1"
    }
```

## Obtener Informacion del resto:

*  **Endpoint:** api/restaurant-atributes/{pk_resto}/

*  **Requiere Token:** Si

*  **Method:** GET

*  **Header:**

**Content-Type: application/json**

**Authorization: Token <api-token>**

*  **Párametros: Solo es necesario el identificado del resto {pk_resto}**


ejemplo: se debe realizar una peticion al endpoint con el pk del resto de la siguiente manera 

```
localhost:8000/api/restaurant-atributes/1/
```

Esto retorna la informacion del restaurante solicitado:

*  **HTTP 200 OK**
```
    {
        "id_resto": 1,
        "fk_user":{
            "email": "resto@prueba.com",
            "username": "AdminResto",
            "first_name": "Romulo",
            "last_name": "Remo"
            },
        "soft_delete": false,
        "logo": null,
        "nombre_local": "El mejor sabor",
        "nro_tarjeta": "",
        "telefono": "454545",
        "direccion": "Via principal",
        "reservas": false,
        "takeaway": false,
        "tips": false,
        "has_waiter": false,
        "avg_permanence": "0.00",
        "stop_orders": true,
        "application_fee": "4.35",
        "wait_time": 0,
        "receive_noti": true
    }
```

Si no existe el restaurante, reponde de la siguiente manera:


*  **HTTP 404 Not Found**
```
    {
        "detail": "No encontrado."
    }
```
