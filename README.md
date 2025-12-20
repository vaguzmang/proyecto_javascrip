# makavavi

**makavavi** es una aplicación web tipo tienda virtual desarrollada con **HTML, CSS y JavaScript puro**.  
Consume la API pública **FakeStore API** para mostrar productos de forma dinámica y permite al usuario
buscar, filtrar, ordenar y simular una compra mediante un carrito con persistencia en `localStorage`.

El proyecto está enfocado en demostrar dominio de JavaScript, manipulación del DOM, consumo de APIs,
manejo de eventos y buenas prácticas de organización del código, sin el uso de frameworks o librerías externas.

---

## 🚀 Funcionalidades principales

- Consumo de API pública con `fetch`
- Renderizado dinámico de productos en el DOM
- Buscador por nombre y descripción
- Filtro por múltiples categorías
- Ordenamiento por nombre y precio (ascendente y descendente)
- Carrito de compras lateral siempre accesible
- Manejo de cantidades por producto
- Cálculo de subtotales y total general
- Persistencia del carrito usando `localStorage`
- Simulación de compra con mensaje de confirmación
- Interfaz completamente en español
- Precios mostrados en pesos colombianos (COP)
- Diseño responsive para móvil, tablet y escritorio
- Feedback visual con loaders y mensajes (toasts)

---

## 🛠 Tecnologías utilizadas

- HTML5
- CSS3
- JavaScript (ES Modules)
- FakeStore API

---

## ▶️ Ejecución del proyecto

1. Clona o descarga el repositorio.
2. Abre el archivo `index.html` en tu navegador.
3. No requiere instalación de dependencias ni servidor adicional.

---

## 📂 Estructura del proyecto

proyecto_javascript/
│
├── index.html
├── css/
│ └── styles.css
├── js/
│ ├── main.js
│ ├── api.js
│ ├── ui.js
│ └── cart.js
├── README.md
└── analisis.md