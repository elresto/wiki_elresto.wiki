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
        "restaurant": 1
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
             "fk_user_client":1,
             "status":2,
             "quantity":1,
             "extra_commentary": "Sin tomates"
            },
            {
             "fk_sit":1,
             "fk_dish":1,
             "fk_user_client":1,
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

## Listar orden por asiento:

*  **Endpoint:** api/ordenes/?fk_sit={pk}
*  **Requiere Token:** Si
*  **Method:** GET
*  **Header:**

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

*  **Párametros: Solo el del identificado de la orden {pk}**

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
