# Machala Grill Bar

Sistema de gestión de comandas para hostelería compuesto por una **aplicación móvil Android** y una **aplicación de escritorio en Java**, diseñado para agilizar la comunicación entre sala, cocina y administración.

El objetivo del proyecto es digitalizar el proceso de toma y seguimiento de pedidos, reduciendo errores y facilitando el trabajo diario del personal.

## Funcionalidades principales

- **Toma de comandas desde Android** directamente en mesa.
- **Registro de pedidos** en la base de datos.
- **Visualización de comandas en cocina** desde la aplicación de escritorio.
- **Seguimiento de mesas y platos pendientes**.
- **Selección del punto de cocción** de los platos.
- **Selección de guarniciones y salsas**.
- **Apoyo a cocina con tiempos de elaboración** asociados a los platos.
- **Historial de pedidos** con información de mesa, producto, cantidad, empleado y hora.
- **Gestión de stock** desde el entorno de administración.
- **Sincronización entre la aplicación móvil y la aplicación de escritorio** durante el servicio.

## Flujo de trabajo

1. El camarero selecciona una mesa desde la aplicación Android.
2. Añade los platos solicitados por el cliente.
3. Configura, cuando corresponde, el punto de cocción, la guarnición y la salsa.
4. El pedido se registra en el sistema.
5. Cocina recibe la comanda en la aplicación de escritorio.
6. El personal de cocina consulta los platos pendientes y sus tiempos de preparación.
7. Los pedidos completados quedan disponibles para su consulta en el historial.
8. Administración puede revisar el stock de productos.

## Aplicaciones del sistema

### Aplicación móvil

La aplicación Android está orientada al personal de sala y permite realizar las comandas de forma rápida desde la mesa.

Entre sus funciones se encuentran:

- selección de mesa;
- consulta de los platos disponibles;
- incorporación de productos al pedido;
- selección del punto de cocción;
- configuración de guarniciones y salsas;
- envío de la comanda al sistema.

<p align="center">
  <img src="./Docs/guarniciones Machala Grill Bar.jpg" alt="Selección de guarniciones y salsas en la aplicación móvil" width="430">
</p>

### Aplicación de escritorio

Desarrollada en **Java** utilizando **NetBeans**, está orientada principalmente al trabajo de cocina y a las tareas de administración.

Permite visualizar las comandas activas por mesa, consultar los platos pendientes, trabajar con tiempos de preparación y acceder a funciones como el historial de pedidos y la gestión de stock.

<p align="center">
  <img src="./Docs/Aplicación Comandas Machala Grill Bar.jpg" alt="Pantalla de comandas de Machala Grill Bar" width="760">
</p>

## Funcionamiento en tiempo real

La aplicación móvil y la aplicación de escritorio trabajan de forma coordinada para que las comandas realizadas desde sala puedan ser consultadas por cocina durante el servicio.

<p align="center">
  <img src="./Docs/Aplicación Móvil y Escritorio funcionando en tiempo real.jpg" alt="Aplicación móvil y aplicación de escritorio funcionando conjuntamente" width="900">
</p>

## Administración

El sistema dispone de funciones destinadas al seguimiento y administración del restaurante.

### Historial de pedidos

Permite consultar información como:

- número de mesa;
- nombre del plato;
- punto de cocción;
- guarnición;
- salsa;
- cantidad;
- empleado que atendió el pedido;
- hora de realización.

<p align="center">
  <img src="./Docs/Historial Pedidos Machala Grill Bar.jpg" alt="Historial de pedidos" width="850">
</p>

### Gestión de stock

La aplicación permite consultar las existencias de los productos y su información asociada.

<p align="center">
  <img src="./Docs/Gestión Stock Machala Grill Bar.jpg" alt="Gestión de stock" width="520">
</p>

## Interfaz principal

Desde la pantalla principal de la aplicación de escritorio se puede acceder rápidamente a las distintas áreas del sistema.

<p align="center">
  <img src="./Docs/Aplicación Escritorio Machala Grill Bar.jpg" alt="Pantalla principal de Machala Grill Bar" width="520">
</p>

## Tecnologías utilizadas

| Área | Tecnología |
|---|---|
| Aplicación móvil | Android |
| Aplicación de escritorio | Java |
| IDE de escritorio | NetBeans |
| Persistencia | Base de datos |
| Comunicación | Sincronización entre aplicación móvil y escritorio |

## Demostración

En la carpeta `Docs` se incluye un vídeo de presentación del proyecto:

**[`Video presentación proyecto.mp4`](./Docs/Video%20presentación%20proyecto.mp4)**

## Objetivo del proyecto

Machala Grill Bar nace como una herramienta de apoyo para entornos de hostelería, con especial atención a tres aspectos:

- **agilidad**, reduciendo pasos innecesarios durante la toma de comandas;
- **claridad**, mostrando a cocina la información necesaria de cada pedido;
- **facilidad de uso**, buscando una interfaz sencilla de aprender para el personal.

## Galería

<p align="center">
  <img src="./Docs/Aplicación Comandas Machala Grill Bar.jpg" alt="Comandas" width="48%">
  <img src="./Docs/Gestión Stock Machala Grill Bar.jpg" alt="Stock" width="48%">
</p>

<p align="center">
  <img src="./Docs/guarniciones Machala Grill Bar.jpg" alt="Guarniciones" width="48%">
  <img src="./Docs/Historial Pedidos Machala Grill Bar.jpg" alt="Historial" width="48%">
</p>

---

Proyecto desarrollado como solución para la digitalización y gestión de comandas en restauración.
