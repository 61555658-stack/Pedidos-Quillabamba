---
name: Visibilidad temprana de pedidos para repartidores
description: Distinguir la visibilidad de un pedido confirmado de la autorización para recogerlo.
---

El repartidor debe ver y poder tomar pedidos sin asignar desde que el cliente confirma la compra, incluso mientras esperan al negocio o están en preparación. Tomar el pedido no inicia el reparto: el negocio aún debe marcarlo listo antes de que el repartidor pueda salir.

**Why:** El usuario pidió que los repartidores puedan reservar un pedido sin esperar la confirmación del administrador del negocio, pero el despacho solo debe comenzar cuando el pedido esté listo.

**How to apply:** Permitir asignación atómica en estados recibido, en preparación y listo, manteniendo el estado de preparación del pedido. Bloquear el inicio del viaje y el GPS de reparto hasta que esté listo; no permitir dos repartidores para un pedido.
