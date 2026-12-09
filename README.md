Super Pizzas a la Piedra

Sitio web de una pizzería especializada en pizza de masa fina y crocante, cocida a la piedra. Proyecto final del curso Talento Tech – Frontend.

- Autor: German Falcon Guillen
- Sitio publicado (GitHub Pages):** https://germanfalcon1.github.io/SUPER-PIZZAS-A-LA-PIEDRA/
- Repositorio: https://github.com/GermanFalcon1/SUPER-PIZZAS-A-LA-PIEDRA

```bash
gh repo clone GermanFalcon1/SUPER-PIZZAS-A-LA-PIEDRA
```

---

## 1. Descripción del proyecto

El sitio permite ver el menú de pizzas, agregarlas a un carrito, modificar cantidades, ver el total y enviar una consulta mediante un formulario de contacto. El menú no está escrito a mano en el HTML: se carga dinámicamente desde un archivo JSON con la **Fetch API** y se dibuja en la página manipulando el **DOM**.

### Páginas

| Página | Archivo | Contenido |
|---|---|---|
| Inicio | `index.html` | Portada, menú dinámico de pizzas y reseñas |
| Nosotros | `pages/sobreNosotros.html` | Estilo de elaboración de la pizza a la piedra |
| Contacto | `pages/contacto.html` | Formulario validado y datos del local |
| Carrito | `pages/carrito.html` | Productos elegidos, cantidades y total |

---

## 2. Cumplimiento de los requisitos del proyecto final

| Requisito | Cómo se cumple |
|---|---|
| **HTML con estructura semántica** | Uso de `header`, `nav`, `main`, `section`, `article` y `footer`; `lang="es"`; un único `h1` por página; `label` asociado a cada campo del formulario. |
| **CSS avanzado, responsive, con Flexbox y Grid** | Hoja de estilos externa (`css/styles.css`). Flexbox para header, navegación, tarjetas de producto y carrito. CSS Grid para la grilla de reseñas y de tarjetas informativas. Media queries en 992 px, 860 px y 600 px. |
| **JavaScript: consumo de APIs y manipulación del DOM** | `fetch` con `async/await` para leer `data/productos.json` y para enviar el formulario por `POST` a Formspree. Creación de elementos con `createElement`, `innerHTML` y `appendChild`. Eventos con `addEventListener`. |
| **Publicación** | Desplegado en **GitHub Pages**: https://germanfalcon1.github.io/SUPER-PIZZAS-A-LA-PIEDRA/ |
| **Resumen de documentación técnica** | Este documento. |

---

## 3. Tecnologías utilizadas

- **HTML5**
- **CSS3** (Flexbox, Grid, media queries, variables y estilos externos)
- **JavaScript (ES6+)**: `fetch`, `async/await`, `localStorage`, delegación de eventos
- **JSON** como fuente de datos del catálogo
- **Formspree**: servicio para recibir los mensajes del formulario sin necesidad de un servidor propio
- **Google Fonts** (Poppins) y **Font Awesome 6.4** (íconos)
- **Git y GitHub / GitHub Pages**

---

## 4. Estructura del proyecto

```
SUPER-PIZZAS-A-LA-PIEDRA/
├── index.html              # Página de inicio
├── pages/
│   ├── sobreNosotros.html
│   ├── contacto.html
│   └── carrito.html
├── css/
│   └── styles.css          # Estilos de todo el sitio
├── js/
│   ├── storage.js          # Lectura y escritura del carrito en localStorage
│   ├── funcionesCarrito.js # Agregar, sumar, restar, eliminar y vaciar
│   ├── ui.js               # Menú hamburguesa y contador del carrito
│   ├── index.js            # Carga del catálogo (fetch) y render del menú
│   ├── carrito.js          # Render y eventos de la página del carrito
│   └── contacto.js         # Validación y envío del formulario
├── data/
│   └── productos.json      # Catálogo de pizzas
├── img/                    # Logo y fotos de las pizzas
└── README.md
```

---

## 5. Decisiones técnicas del desarrollo

**Catálogo en un archivo JSON.** Los productos (id, título, descripción, precio, imagen y texto alternativo) viven en `data/productos.json`. Así, agregar o cambiar una pizza no requiere tocar el HTML ni el JavaScript, y se practica el consumo de datos externos con `fetch`.

**Rutas relativas al script.** En `index.js` la URL del JSON se arma con `new URL("../data/productos.json", document.currentScript.src)`. De esta forma el catálogo se encuentra correctamente tanto en local como en GitHub Pages, donde el sitio vive dentro de una subcarpeta (`/SUPER-PIZZAS-A-LA-PIEDRA/`) y una ruta absoluta se rompería.

**Carrito persistente con `localStorage`.** El carrito se guarda como texto con `JSON.stringify` y se recupera con `JSON.parse`, por lo que se conserva al recargar o navegar entre páginas. Cada producto guarda su `id`, título, precio, imagen y cantidad.

**JavaScript separado por responsabilidad.** Cada archivo cumple una sola función (almacenamiento, lógica del carrito, interfaz, catálogo, contacto). Esto vuelve el código más fácil de leer, probar y mantener, y evita cargar en cada página scripts que no usa.

**Delegación de eventos.** En lugar de agregar un listener a cada botón "Agregar" o "+/−", se escucha un solo evento `click` en el contenedor y se identifica el botón con `event.target.closest(...)` y el atributo `data-id`. Funciona también para elementos creados dinámicamente.

**Formulario con Formspree.** La validación se hace del lado del cliente (nombre, email con expresión regular y mensaje no vacíos) y, si todo es válido, se envía con `fetch` y `FormData`. Se informa al usuario el resultado (enviando, éxito o error) en un mensaje dentro de la página.

**Formato de precios.** Los importes se muestran con `toLocaleString("es-AR")` para respetar el formato local (por ejemplo `$17.000`).

---

## 6. Buenas prácticas aplicadas

**Estructura y semántica**
- Etiquetas semánticas en lugar de `div` genéricos.
- Metadatos `description`, `keywords` y `viewport` en el `head`.
- Nomenclatura de clases CSS tipo **BEM** (`card-producto__titulo`, `nav__link`, `hero__btn`).

**Accesibilidad**
- Texto `alt` descriptivo en cada imagen.
- Íconos decorativos con `aria-hidden="true"`.
- Menú hamburguesa con `aria-expanded`, `aria-controls` y `aria-label`; se cierra con la tecla **Escape**.
- Mensajes de estado con `role="status"` y `aria-live="polite"`.
- Botones del carrito con `aria-label` que indican la pizza afectada.
- Campos del formulario con `label` asociado y mensajes de error visibles bajo cada campo.

**CSS**
- Un único archivo de estilos externo, sin estilos en línea.
- Diseño responsive con Flexbox, Grid y media queries.

**JavaScript**
- Manejo de errores con `try/catch` y verificación de `response.ok` en cada `fetch`.
- Código comentado y dividido en funciones pequeñas.
- Acceso al DOM solo cuando los elementos existen (`if (!elemento) return`).
- Scripts cargados con `defer` para no bloquear el renderizado.

**Organización y publicación**
- Carpetas separadas por tipo de recurso (`css`, `js`, `img`, `data`, `pages`).
- Control de versiones con Git y repositorio público en GitHub.
- Despliegue continuo con GitHub Pages: cada cambio en la rama `main` actualiza el sitio.

---

## 7. Cómo probarlo

**En línea:** abrir https://germanfalcon1.github.io/SUPER-PIZZAS-A-LA-PIEDRA/

**En local:** como el menú usa `fetch`, el sitio debe abrirse con un servidor y no haciendo doble clic en el archivo.

1. Clonar el repositorio (`gh repo clone GermanFalcon1/SUPER-PIZZAS-A-LA-PIEDRA`).
2. Abrir la carpeta en VS Code.
3. Clic derecho sobre `index.html` → **Open with Live Server**.

**Qué verificar:**
- El menú carga las 8 pizzas con su foto, descripción y precio.
- El botón "Agregar" suma al contador del carrito.
- En el carrito se pueden sumar, restar y eliminar productos, y el total se actualiza.
- El carrito se mantiene al recargar la página.
- El formulario muestra errores si hay campos vacíos o el email es inválido, y envía el mensaje cuando es correcto.
- El diseño se adapta a computadora, tablet y celular.

---

## 8. Posibles mejoras futuras

- Reemplazar el `alert()` al agregar al carrito por un mensaje dentro de la página.
- Optimizar el peso de las imágenes y usar `loading="lazy"`.
- Agregar filtros o categorías en el menú.
- Conectar el carrito con un servicio real de pedidos o pagos.

---

## 9. Recursos

- Fuentes: [Google Fonts – Poppins](https://fonts.google.com/specimen/Poppins)
- Íconos: [Font Awesome](https://fontawesome.com/)
- Formulario: [Formspree](https://formspree.io/)
- Hosting: [GitHub Pages](https://pages.github.com/)

*Proyecto con fines educativos.*
