## Análisis técnico del proyecto – makavavi

El proyecto **makavavi** fue diseñado como una aplicación web modular, clara y mantenible,
siguiendo principios de separación de responsabilidades y buenas prácticas en JavaScript.

---

## Arquitectura y organización

La aplicación se divide en módulos JavaScript independientes:

- **main.js**  
  Punto de entrada de la aplicación. Inicializa el consumo de la API y el carrito.

- **api.js**  
  Responsable del consumo de la FakeStore API, manejo de asincronía y control de errores.

- **ui.js**  
  Gestiona el renderizado del DOM, filtros, búsqueda, ordenamientos, loader y mensajes visuales.
  También se encarga de la capa de presentación, traduciendo textos al español sin modificar
  los datos originales de la API.

- **cart.js**  
  Maneja toda la lógica del carrito de compras: agregar productos, cantidades, cálculos,
  persistencia en `localStorage` y simulación del proceso de compra.

Esta separación permite que el código sea más legible, escalable y fácil de mantener.

---

## Manejo de datos

- Los productos se obtienen desde una API externa en formato JSON.
- El carrito se representa como un objeto JavaScript donde cada clave corresponde al ID del producto.
- Se almacenan:
  - ID del producto
  - Nombre
  - Precio unitario
  - Cantidad
- El estado del carrito se guarda en `localStorage` para mantener la información entre recargas.

---

## Filtros y ordenamientos

Se implementaron filtros combinables para mejorar la experiencia del usuario:
- Búsqueda por texto (nombre y descripción)
- Filtro por categoría
- Ordenamiento por:
  - Nombre (A–Z y Z–A)
  - Precio (ascendente y descendente)

Todos los filtros se aplican dinámicamente sin recargar la página.

---

## Experiencia de usuario (UX/UI)

- Diseño responsive adaptable a distintos tamaños de pantalla.
- Carrito lateral fijo con contador visible en todo momento.
- Loader parcial mientras se cargan los productos.
- Mensajes visuales de confirmación, error y advertencia.
- Flujo completo de compra simulado hasta el mensaje final de éxito.

---




