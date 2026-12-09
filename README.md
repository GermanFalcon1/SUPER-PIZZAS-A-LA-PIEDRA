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

## Cómo abrir

Por el uso de `fetch`, abrí en VS Code la carpeta del proyecto que contiene `index.html`, `data/` y `js/`. En el Explorador de VS Code, hacé clic derecho sobre `index.html` y elegí **Open with Live Server** (o **Abrir con Live Server**). Se abrirá una dirección local parecida a `http://127.0.0.1:5500/index.html`. No uses **Abrir archivo** del navegador ni abras el archivo desde el editor: eso solo muestra el código o bloquea `fetch`.

## Antes de una entrega o uso real

- Reemplazá dirección y horarios de ejemplo en `pages/contacto.html`.
- Confirmá o ajustá los precios ilustrativos de `data/productos.json`.
- Conectá el formulario a tu propio servicio de recepción de mensajes.
- Probá las rutas y el funcionamiento desde el sitio publicado.

## Recursos

El logo fue provisto para este proyecto. Las fotografías originales del ZIP de referencia se conservan como recursos provisionales. Las fotos de Hawaiana y Cuatro Quesos están incluidas localmente en `img/`, por lo que no dependen de internet; conservan sus créditos y licencias en la página Nosotros. La imagen de Fugazzeta con Jamón es una foto única que ya estaba en los recursos del proyecto de referencia.


## Créditos de imágenes externas

- Pizza hawaiana: Janine, “Pizza with pineapple.jpg”, Wikimedia Commons, licencia [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). [Archivo original](https://commons.wikimedia.org/wiki/File:Pizza_with_pineapple.jpg).
- Pizza cuatro quesos: Shreya13jain, “Four cheese pizza.jpg”, Wikimedia Commons, licencia [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). [Archivo original](https://commons.wikimedia.org/wiki/File:Four_cheese_pizza.jpg).
