# Servicios disponibles para los clientes del Restaurante

## Listar menú del restaurant:

*  **Endpoint:** api/menu/?restaurant={pk}
*  **Requiere Token:** Si
*  **Method:** GET
*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Si**


Responde la lista de menus que se encuentra asociados al restaurante

*  **HTTP 200 OK**

ejemplo:

```
    {
        "id": 1,
        "name": "prueba",
        "table_service": "1.00",
        "restaurant": 3
        },
          {
        "id": 2,
        "name": "prueba",
        "table_service": "1.00",
        "restaurant": 3
        },
          {
        "id": 3,
        "name": "menu nuevo",
        "table_service": "0.32",
        "restaurant": 3
    }
```

Si el restaurante no se encuentra en la lista de restaurante asociados al usuario responde el siguiente error:

*  **403 Forbidden**

```
    {
        "detail": "Este usuario no pertenece al restaurant"
    }
```

Si no se envia un restaurante responde el siguiente error:

*  **403 Forbidden**

```
    {
        "detail": "No se pueden listar los menu no selecciono un restaurant"
    }
```


## Listar grupo de categorías del restaurant:

*  **Endpoint:** api/menu-group/?rest={pk}
*  **Requiere Token:** Si
*  **Method:** GET
*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Si**


Responde la lista de menus que se encuentra asociados al restaurante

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

Si el restaurante no se encuentra en la lista de restaurante asociados al usuario responde el siguiente error:

*  **403 Forbidden**

```
    {
        "detail": "Este usuario no pertenece al restaurant"
    }
```

Si no se envia un restaurante responde el siguiente error:

*  **403 Forbidden**

```
    {
        "detail": "No se pueden listar los sub-menu, no seleccionó un restaurant"
    }
```

## Listar los platos del menu:

*  **Endpoint:** api/dish/
*  **Requiere Token:** Si
*  **Method:** GET
*  **Header:**

**Content-Type: application/json**
**Authorization: Token <api-token>**

*  **Párametros: Si**

Lista todos los platos del usuario Restaurante que este autenticado, si el usuario desea realizar una busqueda mas profunda puede filtrar de la siguiente manera: 

Parametros que se usan para el filtrado son:

"menu_group": Filtra el resultado por la categoria 
"menu_group__menu": Filtra el resultado por el menu
"menu_group__menu__restaurant": Filtra el resutlado por el restaurante

Estos parametros deben enviarse por GET desde la url de la siguiente manera;

*  **Endpoint:** api/dish/?{parametro}

ejemplos:

Si se desea filtrar una por un parametro

```
localhost:8000/api/dish/?menu_group=1
```

Si se desea filtrar por varios parametros

```
localhost:8000/api/dish/?menu_group=1&menu_group__menu=2&menu_group__menu__restaurant=2
```

Para el caso del usuario cliente, se debe enviar al menos el parametro "menu_group__menu__restaurant" para localizar la busqueda a un restaurante especifico, esto hara que se listen los platos de ese restaurante.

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