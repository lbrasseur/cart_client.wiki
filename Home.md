# Ejemplo de cliente de carrito
## Objetivo
Este es un proyecto de ejemplo que puede usarse para probar los servicios REST desarrollados por los alumnos.
## Implementación
Esta aplicación contiene código sólamente en el lado del cliente. Las respuestas a los servicios rest están hardcode en el directorio `WebContent/service`. La idea es que el alumno implemente una aplicación que responda a esos servicios de manera dinámica.
Más datos:
* La aplicación está escrita usando jQuery Mobile.
* El formato usado para los mensajes es JSON.
* Se asume que la aplicación es stateful. Por ejemplo, una vez ejecutado el login, la aplicación debería almacenar el usuario en la sesión, del lado del servidor.

## Servicios

### Login
**URL:** `POST services/login`

**Requerimiento:**

    {
      "username": "bart",
      "password": "simpson"
    }

**Respuesta:**

    {
      "ok": true
    }


### Refrescar carrito

**URL:** `GET services/cart`

**Respuesta:**

    {
      "ok": true
    }

### Refrescar productos

### Agregar producto al carrito

### Remover producto del carrito

### Checkout
