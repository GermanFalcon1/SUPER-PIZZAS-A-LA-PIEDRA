# Super Pizzas a la Piedra

Sitio educativo de una pizzería ficticia especializada en pizza de base fina y crocante, cocida a la piedra. La identidad visual usa el logo provisto y una paleta cálida inspirada en sus colores.

## Páginas

- `index.html`: presentación, menú dinámico y propuesta de la casa.
- `pages/sobreNosotros.html`: estilo de elaboración y características de la pizza a la piedra.
- `pages/contacto.html`: formulario validado y datos del local para completar.
- `pages/carrito.html`: carrito con cantidades, total y compra de demostración.

## Tecnologías y estructura

- HTML semántico y navegación entre cuatro páginas.
- CSS externo, Flexbox, Grid y media queries responsive.
- JavaScript para renderizar el menú desde `data/productos.json`, manipular el DOM y gestionar el carrito.
- `localStorage` conserva el carrito entre recargas.
- `js/index.js` resuelve el catálogo JSON relativo a su propia ubicación para funcionar en rutas locales y GitHub Pages.
- `js/contacto.js` valida el formulario. Para recibir mensajes reales, configurá `ENDPOINT_FORMSPREE` con un endpoint de tu propia cuenta; no se usa la cuenta del proyecto de referencia.
