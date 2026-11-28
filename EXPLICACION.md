# Cómo está hecha la página de inicio

Guía de `index.html` y de la carpeta `css/`: qué etiqueta se usó en cada parte, por qué, y cómo construir cada sección paso a paso.

La página sigue el diseño "Homepage" del proyecto de Stitch y **no usa JavaScript**: todo es HTML y CSS.

## Índice

1. [Archivos](#archivos)
2. [Regla general: cero `<div>` y cero `<span>`](#regla-general-cero-div-y-cero-span)
3. [El `<head>`](#el-head-seo-y-metadatos)
4. [Cómo construir cada sección, paso a paso](#cómo-construir-cada-sección-paso-a-paso)
5. [Efectos y animaciones](#efectos-y-animaciones-solo-css)
6. [Responsive](#responsive)
7. [Errores del CSS original que se corrigieron](#errores-del-css-original-que-se-corrigieron)
8. [Lo que se dejó fuera del diseño](#lo-que-se-dejó-fuera-del-diseño-de-stitch)
9. [Antes de publicar](#antes-de-publicar)

## Archivos

| Archivo | Qué hace |
|---|---|
| `index.html` | Toda la página de inicio, con sus secciones. |
| `css/` | Un archivo CSS por parte de la página (tabla siguiente). |
| `media/*.webp` | Las 9 imágenes del diseño de Stitch, en WebP (pesa menos que JPG). |
| `media/vanta_logo.svg` | Logo. Se usa en el header y en el footer. |

### La carpeta `css/`

El CSS está dividido para que cada archivo se pueda leer y explicar por separado. Se cargan desde el `<head>` **en este orden**:

| N.º | Archivo | Qué contiene | Parte de la página |
|---|---|---|---|
| 1 | `base.css` | Variables, reset y tipografía. | Toda |
| 2 | `componentes.css` | `.tag`, `.chip`, `.link`, `.frame`. | Piezas que se repiten |
| 3 | `botones.css` | `.btn` y sus variantes. | Todos los botones |
| 4 | `animaciones.css` | `@keyframes`, aparición al hacer scroll. | Toda |
| 5 | `header.css` | Barra superior y menú. | Header |
| 6 | `hero.css` | Primera pantalla. | Hero |
| 7 | `secciones.css` | `.section`, su cabecera y las rejillas `.grid`. | Todas las secciones |
| 8 | `tarjetas.css` | `.card`. | Servicios y Trabajo |
| 9 | `proceso.css` | Pasos numerados. | Proceso |
| 10 | `testimonios.css` | La cita. | Testimonios |
| 11 | `sobre-nosotros.css` | Foto, texto y cifras. | Sobre nosotros |
| 12 | `contacto.css` | Llamado a la acción final. | Contacto |
| 13 | `footer.css` | Pie de página. | Footer |

Reglas de la carpeta:

- **`base.css` siempre va primero**: define las variables (`--primary-green`, `--gutter`…) que usan todos los demás.
- **Cada archivo trae sus propios `@media`** al final. Para ver cómo se adapta una sección al celular no hay que buscar en otro archivo.
- **Servicios y Trabajo no tienen archivo propio**: se arman con `secciones.css` (la rejilla) y `tarjetas.css` (las tarjetas).
- Para una sección nueva: crear `css/mi-seccion.css` y añadir su `<link>` en el `<head>`.

```html
<link rel="stylesheet" href="css/base.css">
<link rel="stylesheet" href="css/componentes.css">
<link rel="stylesheet" href="css/botones.css">
<!-- …los demás, en el orden de la tabla… -->
```

### Páginas todavía vacías

`trabajo.html`, `servicios.html`, `testimonios.html`, `sobre-nosotros.html`, `procesos.html` y `contacto.html` siguen en blanco. El menú apunta a secciones de `index.html` (`#trabajo`, `#servicios`…), igual que en el diseño. Los botones "Ver todos…", "Ver catálogo…" y "Explorar caso de estudio" sí enlazan a esas páginas, que hay que construir.

## Regla general: cero `<div>` y cero `<span>`

Cada bloque usa la etiqueta que describe lo que es. Eso le dice a Google y a los lectores de pantalla qué es cada cosa.

| Etiqueta | Dónde | Por qué |
|---|---|---|
| `<header>` | Barra superior, texto del hero y cabecera de cada sección | Introduce un contenido. |
| `<nav>` | Menú principal y mapa del footer | Bloques de navegación. Cada uno lleva su `aria-label`. |
| `<main>` | Todo el contenido central | Solo puede haber uno por página. |
| `<section>` | Cada bloque temático | Cada una tiene su título y se enlaza con `aria-labelledby`. |
| `<article>` | Cada servicio, cada proyecto y el texto del estudio | Pieza que se entiende sola. |
| `<ul>` / `<li>` | Servicios, proyectos, cifras, menú | Listas sin orden. |
| `<ol>` | Proceso y mapa del footer | Listas ordenadas: tienen secuencia. |
| `<figure>` / `<figcaption>` | Imágenes con etiqueta encima y el testimonio | Contenido con su pie o su autor. |
| `<blockquote>` / `<cite>` | Testimonio | Cita textual y de quién es. |
| `<address>` | Datos de contacto | Etiqueta específica para contacto. |
| `<footer>` | Pie de página y pie de cada tarjeta | Cierre de un contenido. |
| `<time>` | Año de cada proyecto | Fecha legible por máquinas. |
| `<mark>` | Etiqueta de categoría del proyecto | Texto resaltado. |
| `<strong>` | Cifras y datos destacados | Importancia real, no solo negrita. |
| `<small>` | Textos técnicos pequeños y copyright | Nota secundaria. |
| `<a>` | Todo lo que navega, incluidos los botones | Llevan a una sección o a otra página. |
| `<i aria-hidden="true">` | Iconos | Decorativos: el lector de pantalla los ignora. |

### ¿Y cómo se maqueta sin `<div>`?

Tres trucos que se repiten en toda la página:

1. **El elemento semántico es el contenedor.** La `<section>` es el grid; el `<article>` es la tarjeta. No hace falta envolverlos.
2. **Los adornos van en `::before` y `::after`.** Manchas de luz, comillas, cuadraditos y velos de color son pseudo-elementos del CSS, no etiquetas.
3. **El margen lateral lo da una variable** (`--gutter`), no un `<div class="container">`.

### Jerarquía de títulos

- Un solo `<h1>`, en el hero.
- Un `<h2>` por sección.
- `<h3>` para cada servicio, proyecto y paso.

No se salta ningún nivel. Los títulos se escriben en minúsculas normales en el HTML y el CSS los pasa a mayúsculas (`text-transform: uppercase`): así los lectores de pantalla no los leen letra por letra ni Google los toma como gritos.

## El `<head>` (SEO y metadatos)

```html
<title>Vanta Creative Studio — Dirección creativa y escenografía para artistas</title>
<meta name="description" content="Estudio de dirección creativa para artistas musicales…">
<meta property="og:title" content="…">
<link rel="icon" href="media/vanta_tab_icon_transparent.svg" type="image/svg+xml">
<link rel="preconnect" href="https://fonts.googleapis.com">
```

- **`<title>` y `meta description`:** es lo que sale en Google.
- **Open Graph (`og:`):** es la vista previa al compartir el enlace por WhatsApp o redes. `og:image`, `og:url` y `canonical` están comentados porque necesitan la URL real del sitio publicado.
- **`rel="icon"`:** reemplaza al antiguo `rel="shortcut icon"`.
- **Fuentes:** antes se cargaban con `@import` dentro del CSS, que es más lento. Ahora van con `<link>` y `preconnect`, y solo los pesos que se usan.
- **`lang="es"`** en `<html>`: le dice al navegador y a Google el idioma.

## Cómo construir cada sección, paso a paso

Cada apartado tiene: **qué es**, **archivo CSS**, **el HTML** (resumido) y **los pasos**. El código completo está en los archivos; aquí va lo necesario para entenderlo y repetirlo.

### 0. La base

**Archivo:** `css/base.css`

Antes de cualquier sección se definen colores, tamaños y tipografías como variables en `:root`. Así un color se cambia en un solo sitio.

```css
:root {
    --primary-green: #c6ff33;
    --secondary-purple: #7D39EB;
    --color-bg: #000000;        /* fondo de la página */
    --color-bg-alt: #0b0b0e;    /* fondo de las secciones alternas */
    --color-surface: #141419;   /* fondo de las tarjetas */
    --color-border: #26262f;

    --size-sm: 1rem;
    --size-md: 2rem;
    --size-lg: 4rem;
    --size-canvas: 90rem;       /* ancho máximo del contenido */

    --gutter: max(var(--size-md), (100% - var(--size-canvas)) / 2);
}
```

**`--gutter` es la pieza clave del layout.** Es el margen lateral de cada sección:

- en pantallas normales vale `2rem`;
- en pantallas muy anchas vale "lo que sobra a cada lado de 90rem", y el contenido queda centrado.

Cada sección usa `padding: … var(--gutter)`. Por eso ninguna necesita un contenedor por dentro.

Pasos:

1. Definir las variables en `:root`.
2. Reset: `* { margin: 0; padding: 0; box-sizing: border-box; }`.
3. Fondo y color de texto en `body`.
4. Tipografía: cada título toma su fuente de una variable (`h1 { font: var(--font-h1); }`). El tamaño usa `clamp(mínimo, ideal, máximo)` para crecer con la pantalla.
5. `:focus-visible` con borde verde, para quien navega con teclado.

### 1. Enlace "Saltar al contenido"

**Archivo:** `css/base.css` (`.skip-link`)

**Qué es:** un enlace invisible que aparece al pulsar Tab. Deja saltarse el menú a quien navega con teclado.

```html
<a class="skip-link" href="#contenido">Saltar al contenido</a>
...
<main id="contenido">
```

```css
.skip-link { position: absolute; top: -5rem; }   /* fuera de pantalla */
.skip-link:focus { top: 1rem; }                  /* entra al recibir foco */
```

Pasos: ponerlo como primer elemento del `<body>` y darle a `<main>` el `id` al que apunta.

### 2. Header

**Archivo:** `css/header.css`

**Qué es:** logo, menú, indicador "Live stage" y botón de contacto.

```html
<header class="header">
    <a class="header__brand" href="#inicio" aria-label="Vanta Creative Studio, inicio">
        <img class="header__logo" src="media/vanta_logo.svg" alt="Vanta Creative Studio" width="1000" height="360">
    </a>

    <nav class="header__nav" id="menu" aria-label="Navegación principal">
        <ul class="header__menu">
            <li><a class="menu__link" href="#trabajo">Trabajo</a></li>
            <!-- …un <li> por enlace… -->
        </ul>
    </nav>

    <p class="header__status"><strong>Live stage</strong> / Tour 25</p>
    <a class="btn btn-green header__cta" href="#contacto">Book a tour <i class="ri-arrow-right-long-fill" aria-hidden="true"></i></a>
</header>
```

Pasos:

1. `<header>` con `display: flex` y `align-items: center` pone todo en una fila.
2. `margin-inline: auto` en el `<nav>` lo centra: reparte el espacio libre a sus dos lados.
3. `position: sticky; top: 0` lo deja pegado arriba al bajar. Necesita `z-index` para quedar sobre el contenido.
4. Fondo negro al 90 % más `backdrop-filter: blur()` da el efecto de vidrio.
5. El menú es un `<ul>` porque es una lista de enlaces; `list-style: none` le quita los puntos.
6. El logo lleva `width` y `height` en el HTML para que la página no salte mientras carga.

```css
.header {
    position: sticky; top: 0; z-index: 10;
    display: flex; align-items: center; gap: var(--size-md);
    padding: var(--size-xs) var(--gutter);
    background-color: rgba(0, 0, 0, 0.9);
    backdrop-filter: blur(16px);
}
.header__nav { margin-inline: auto; }
.header__menu { display: flex; gap: var(--size-md); }
```

**En celular (menos de 900 px)** no hay menú hamburguesa, porque necesitaría JavaScript:

```css
@media (max-width: 900px) {
    .header { position: static; flex-wrap: wrap; }   /* dos filas y deja de fijarse */
    .header__cta { order: 2; margin-left: auto; }    /* botón a la derecha del logo */
    .header__nav { order: 3; flex-basis: 100%; }     /* menú en una fila propia, debajo */
    .header__menu { flex-wrap: wrap; }
}
```

- `order` cambia el orden visual sin tocar el HTML.
- `flex-basis: 100%` obliga al menú a ocupar una fila entera.

### 3. Hero

**Archivo:** `css/hero.css` (el marco de la foto, `.frame`, está en `componentes.css`)

**Qué es:** lo primero que se ve. Texto a la izquierda, imagen enmarcada a la derecha y una flecha para seguir bajando.

```html
<section class="hero" id="inicio" aria-labelledby="hero-title">
    <header class="hero__copy">
        <p class="tag tag--violet tag--dot">// Dirección creativa…</p>
        <h1 id="hero-title">Creamos la identidad visual…</h1>
        <p class="hero__lead">Conceptualización integral…</p>
        <p class="hero__actions">
            <a class="btn btn-green btn--lg" href="#contacto">Iniciar proyecto musical</a>
            <a class="btn btn-purple btn--lg" href="#trabajo">Ver showreel de tours</a>
        </p>
        <p class="hero__meta"><strong>Clientes:</strong> Festivales / Sellos / Arenas</p>
    </header>

    <figure class="frame hero__reel">
        <img src="media/hero-tour-visuals.webp" alt="…" width="1200" height="655" fetchpriority="high">
        <figcaption>
            <small class="frame__label">Tour showreel 2025</small>
            <strong class="hero__reel-title"><i class="ri-play-fill" aria-hidden="true"></i> Tour visuals reel // 2025</strong>
            <small class="frame__label frame__label--violet">4K DCI // 60fps sync</small>
        </figcaption>
    </figure>

    <a class="hero__scroll" href="#servicios">…</a>
</section>
```

Pasos:

1. **Dos columnas con grid.** `grid-template-columns: 7fr 5fr` reparte el ancho en 7 y 5 partes. `<header>` y `<figure>` son hijos directos, así que cada uno cae en una columna.
2. **La flecha ocupa las dos columnas** con `grid-column: 1 / -1` (de la primera línea a la última).
3. **El `<h1>` crece con la pantalla** con `clamp(2.75rem, 7vw, 6rem)`.
4. **Manchas de luz:** son el `::before` y el `::after` de la sección: círculos de color con `filter: blur(140px)`. `overflow: hidden` evita que se salgan.
5. **Texto sobre la foto:** el `<figcaption>` va en `position: absolute` encima de la imagen, y es a su vez un grid de tres filas (etiqueta arriba, título al centro, etiqueta abajo).
6. **`fetchpriority="high"`** en la imagen: es lo primero que se ve, así que se descarga antes.
7. **El icono de play es decorativo.** Todavía no hay video, así que no es un `<button>`.

```css
.hero {
    position: relative; overflow: hidden;
    display: grid; grid-template-columns: 7fr 5fr; align-items: center; gap: var(--size-lg);
    padding: clamp(3rem, 7vw, 6rem) var(--gutter) var(--size-lg);
}
.hero::before {                       /* mancha violeta */
    content: ""; position: absolute; top: -10rem; left: -10rem;
    width: 24rem; height: 24rem; border-radius: 50%;
    background-color: rgba(125, 57, 235, 0.2); filter: blur(140px);
}
.hero__scroll { grid-column: 1 / -1; justify-self: center; }
```

```css
/* componentes.css */
.frame { position: relative; padding: var(--size-xs); border: 2px solid var(--secondary-purple); }
.frame img { width: 100%; aspect-ratio: 4 / 3; object-fit: cover; }
.frame figcaption { position: absolute; inset: var(--size-xs); display: grid; grid-template-rows: auto 1fr auto; }
```

- `aspect-ratio` fija la proporción de la foto.
- `object-fit: cover` la recorta para llenar el espacio sin deformarse.

En celular basta con `grid-template-columns: 1fr`: la imagen baja debajo del texto.

### 4. Cabecera de sección

**Archivo:** `css/secciones.css` (la etiqueta `.tag` está en `componentes.css`)

**Qué es:** etiqueta "[ Sección 01 ]", título, frase y una nota técnica a la derecha. Se repite en todas las secciones.

```html
<section class="section section--alt" id="servicios" aria-labelledby="servicios-title">
    <header class="section__header">
        <p class="tag">[ Sección 01 / Servicios musicales ]</p>
        <h2 id="servicios-title">¿Qué hacemos?</h2>
        <p>Desarrollamos el lenguaje estético…</p>
        <small class="section__note">Studio capabilities // 2025–2026</small>
    </header>
    <!-- contenido de la sección -->
</section>
```

Pasos:

1. La `<section>` lleva `aria-labelledby="servicios-title"` y el `<h2>` ese mismo `id`. Así la sección tiene nombre para los lectores de pantalla.
2. `.section` es un grid de una columna con `gap`: separa cabecera, contenido y botón sin márgenes sueltos.
3. `.section--alt` cambia el fondo a gris muy oscuro. Las secciones van alternando.
4. La cabecera es un grid de dos columnas. Todos los hijos van a la columna 1…
5. …menos la nota, que se manda a la columna 2 y a la fila 3: queda abajo a la derecha.

```css
.section { display: grid; gap: var(--size-lg); padding: clamp(3.5rem, 7vw, 6rem) var(--gutter); }
.section--alt { background-color: var(--color-bg-alt); }

.section__header {
    display: grid; grid-template-columns: minmax(0, 42rem) auto;
    justify-content: space-between; align-items: end;
    border-bottom: 1px solid var(--color-border);
}
.section__header > * { grid-column: 1; }
.section__note { grid-column: 2; grid-row: 3; }
```

La etiqueta `.tag` es un `<p>` con borde, fuente monoespaciada y mayúsculas. Con `.tag--dot` gana un punto que late, hecho con `::before`.

### 5. Servicios

**Archivos:** `css/secciones.css` (rejilla) y `css/tarjetas.css` (tarjeta)

**Qué es:** cuatro tarjetas con foto, numeración, título, texto y pie.

```html
<ul class="grid grid--four">
    <li>
        <article class="card">
            <figure class="card__media">
                <img src="media/servicio-albumes.webp" alt="Diseño de portada de vinilo…" width="1024" height="1024" loading="lazy">
                <figcaption>Album art</figcaption>
            </figure>
            <p class="card__kicker">01 // Identidad discográfica</p>
            <h3>Identidad para álbumes</h3>
            <p>Portadas para vinilos…</p>
            <footer class="card__foot"><small>[Deluxe vinyl specs]</small> <i class="ri-arrow-right-up-line" aria-hidden="true"></i></footer>
        </article>
    </li>
    <!-- …tres <li> más; la 2.ª y la 4.ª llevan class="card card--violet"… -->
</ul>
```

Pasos:

1. **La rejilla:** `display: grid` con `repeat(4, 1fr)`, cuatro columnas iguales.
2. **La tarjeta es una columna flex** con `height: 100%`. `margin-top: auto` en el pie lo empuja al fondo: todos los pies quedan alineados aunque los textos midan distinto.
3. **Margen interior sin contenedor:** `.card > :not(figure)` da margen lateral a todo menos a la foto, que va de borde a borde.
4. **Color por tarjeta:** todo lo que cambia de color usa `var(--accent)`. `.card--violet` solo redefine esa variable.
5. **Etiqueta sobre la foto:** `<figcaption>` en `position: absolute` dentro de un `<figure>` con `position: relative`.
6. **Cada imagen** lleva `alt` descriptivo, `width` y `height`, y `loading="lazy"` para no descargarse hasta que haga falta.

```css
/* secciones.css */
.grid { display: grid; gap: var(--size-md); }
.grid.grid--four { grid-template-columns: repeat(4, 1fr); }

/* tarjetas.css */
.card { display: flex; flex-direction: column; height: 100%; border: 1px solid var(--color-border);
        transition: border-color 300ms, transform 300ms, box-shadow 300ms; }
.card > :not(figure) { margin-inline: var(--size-md); }
.card__foot { margin-top: auto; }
.card.card--violet { --accent: var(--secondary-purple); }

.card:hover { border-color: var(--accent); transform: translateY(-.375rem); box-shadow: 0 12px 34px var(--accent-glow); }
.card:hover .card__media img { transform: scale(1.06); }
```

El velo violeta sobre la foto es el `::after` del `<figure>`, con `mix-blend-mode: multiply`. Al pasar el cursor pasa a `opacity: 0`.

### 6. Trabajo

**Archivos:** `css/secciones.css` y `css/tarjetas.css` (`.card--project`)

**Qué es:** dos tarjetas grandes. Reutilizan `.card` y suman `.card--project`.

```html
<ul class="grid grid--two">
    <li>
        <article class="card card--project">
            <figure class="card__media card__media--wide">
                <img src="media/proyecto-nsqk.webp" alt="…" width="1200" height="655" loading="lazy">
                <figcaption>Arena tour // Live stage</figcaption>
            </figure>
            <p class="card__meta"><mark class="chip chip--violet">[ Visuales escénicos… ]</mark> <time datetime="2024/2025">Año: 2024–2025</time></p>
            <h3>NSQK — "ROY" World Tour</h3>
            <p>Dirección visual del show…</p>
            <footer class="card__foot">
                <a class="link link--display" href="trabajo.html">Explorar caso de estudio <i class="ri-arrow-right-line" aria-hidden="true"></i></a>
                <small>CDMX &bull; Monterrey &bull; Madrid</small>
            </footer>
        </article>
    </li>
</ul>
```

Pasos:

1. `grid--two` usa `repeat(auto-fit, minmax(min(26rem, 100%), 1fr))`: caben dos columnas mientras cada una mida al menos 26rem; si no, pasa a una. No necesita `@media`.
2. `card__media--wide` solo cambia la proporción de la foto a `16 / 9`.
3. `<time datetime="…">` marca el año de forma que una máquina lo entienda.
4. `<mark>` es la etiqueta de categoría. Se le quita el amarillo por defecto dándole fondo propio (`.chip`).
5. El enlace "Explorar caso de estudio" apunta a `trabajo.html`, que aún está vacía.

### 7. Proceso

**Archivo:** `css/proceso.css`

**Qué es:** cuatro pasos en orden, con un número grande cada uno.

```html
<ol class="steps">
    <li class="step">
        <p class="step__phase">Fase_01 // Inmersión</p>
        <h3>Escuchar</h3>
        <p>Inmersión total en los masters…</p>
        <small class="step__foot">[Sonic discovery]</small>
    </li>
    <!-- …tres <li> más… -->
</ol>
```

Pasos:

1. Se usa `<ol>` porque el orden importa.
2. **El número no está en el HTML.** Lo genera un contador CSS:
   - `counter-reset: step` en la lista lo pone en cero;
   - `counter-increment: step` en cada `<li>` le suma uno;
   - `content: "0" counter(step)` lo escribe delante del `<h3>`.
3. **Colores alternos** con `:nth-child(even)` (pares en violeta) y `:last-child` (el último en blanco). Solo cambian la variable `--accent`.
4. **El cuadradito de color** a la derecha de "Fase_01" es el `::after` del párrafo.
5. La barra "Stage lifecycle" es un `<p class="pipeline">` con `display: flex` y `justify-content: space-between`.

```css
.steps { display: grid; grid-template-columns: repeat(4, 1fr); counter-reset: step; }
.step  { counter-increment: step; }
.step h3::before { content: "0" counter(step); display: block; font-size: 3.75rem; color: var(--accent); }
.step:nth-child(even) { --accent: var(--secondary-purple); }
.step:last-child      { --accent: white; }
```

Para añadir un quinto paso basta con copiar un `<li>`: el "05" aparece solo.

### 8. Testimonios

**Archivo:** `css/testimonios.css`

**Qué es:** una cita destacada con su autor.

```html
<figure class="quote">
    <p class="quote__head">
        <small>[Testimonio_featured_01 // World tour]</small>
        <b role="img" aria-label="5 de 5 estrellas">★ ★ ★ ★ ★</b>
    </p>
    <blockquote>
        <p>Transformaron nuestro álbum…</p>
    </blockquote>
    <figcaption>
        <img src="media/testimonio-avatar.webp" alt="" width="160" height="160" loading="lazy">
        <cite>Daniel Ortega</cite>
        <small>Production &amp; Tour Manager // NSQK &amp; Arena Tours</small>
    </figcaption>
</figure>
```

Pasos:

1. `<blockquote>` es la cita; `<cite>` el nombre de quien la dijo; `<figure>` y `<figcaption>` los unen.
2. **La comilla gigante** es `blockquote::before { content: "\201C"; }`. No está en el HTML porque es adorno.
3. **Las estrellas** llevan `role="img"` y `aria-label`: el lector de pantalla dice "5 de 5 estrellas" en vez de "estrella, estrella…".
4. **El avatar** tiene `alt=""` porque el nombre ya está escrito al lado; repetirlo sería ruido.
5. **Foto, nombre y cargo** se acomodan con un grid de dos columnas donde la foto ocupa dos filas (`grid-row: span 2`).
6. **La sección es más angosta:** `.section--narrow` cambia `--size-canvas` a `64rem`. Como `--gutter` se calcula con esa variable, el margen se ajusta solo.

```css
.quote { display: grid; gap: var(--size-md); border: 2px solid var(--secondary-purple); }
.quote blockquote::before { content: "\201C"; font: 400 5rem/1 "Bebas Neue", sans-serif; color: var(--secondary-purple); }
.quote figcaption { display: grid; grid-template-columns: auto 1fr; }
.quote figcaption img { grid-row: span 2; border-radius: 50%; }
```

### 9. Sobre nosotros

**Archivo:** `css/sobre-nosotros.css` (el marco `.frame` está en `componentes.css`)

**Qué es:** foto a la izquierda; texto, cifras y enlace a la derecha.

```html
<section class="section section--alt about" id="sobre-nosotros" aria-labelledby="sobre-title">
    <header class="section__header">…</header>

    <figure class="frame about__photo">
        <img src="media/estudio.webp" alt="…" width="1200" height="655" loading="lazy">
        <figcaption>…</figcaption>
    </figure>

    <article class="about__text">
        <h3>Diseñamos el impacto que perdura…</h3>
        <p>Somos un colectivo multidisciplinar…</p>
        <ul class="stats">
            <li><small>Giras mundiales</small> <strong>+45</strong> <p>En arenas y festivales globales</p></li>
            <!-- …dos <li> más… -->
        </ul>
        <a class="link link--display" href="sobre-nosotros.html">Conoce más…</a>
    </article>
</section>
```

Pasos:

1. La propia `<section>` es el grid de dos columnas (clase `.about`).
2. La cabecera ocupa las dos columnas con `grid-column: 1 / -1`; la foto y el texto caen debajo, una en cada columna.
3. La foto reutiliza `.frame`, el mismo marco del hero.
4. Las cifras son una lista. Cada `<li>` es una cajita; el número es un `<strong>` grande en Bebas Neue.
5. `auto-fit` hace que foto y texto se apilen solos cuando no caben lado a lado.

```css
.about { grid-template-columns: repeat(auto-fit, minmax(min(26rem, 100%), 1fr)); align-items: center; }
.about .section__header { grid-column: 1 / -1; }
.stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(8.5rem, 1fr)); gap: var(--size-sm); }
```

### 10. Contacto

**Archivo:** `css/contacto.css`

**Qué es:** el llamado a la acción final, dentro de una caja con borde verde.

```html
<section class="contact" id="contacto" aria-labelledby="contacto-title">
    <p class="tag tag--dot">[ Nueva era // Album rollout brief ]</p>
    <h2 id="contacto-title">¿Tienes un nuevo álbum o gira en mente?…</h2>
    <p class="contact__lead">Cuéntanos el concepto…</p>
    <a class="btn btn-green btn--xl" href="mailto:booking@vantastudio.com">Iniciar conversación / Contactar</a>
    <address class="contact__data">
        <a class="chip-link" href="mailto:booking@vantastudio.com">booking@vantastudio.com</a>
    </address>
    <small class="contact__note">Respuesta en menos de 24 horas hábiles</small>
</section>
```

Pasos:

1. El HTML es plano: solo el contenido, centrado con `display: grid; justify-items: center; text-align: center`.
2. **La caja no existe en el HTML.** Es el `::before` de la sección, en `position: absolute`, con borde verde y sombra.
3. **Los cuatro cuadraditos de las esquinas** son cuatro fondos de ese mismo `::before`: cada uno es un degradado de un solo color, de 1rem × 1rem, pegado a una esquina y sin repetir.
4. El contenido necesita `position: relative` para quedar por encima del `::before`.
5. `href="mailto:…"` abre el programa de correo.
6. `<address>` indica que eso es un dato de contacto; `font-style: normal` le quita la cursiva por defecto.

```css
.contact { position: relative; display: grid; justify-items: center; text-align: center; }
.contact::before {
    content: ""; position: absolute; inset: var(--size-lg) max(var(--size-sm), (100% - 64rem) / 2);
    border: 2px solid var(--primary-green);
    background:
        linear-gradient(var(--primary-green), var(--primary-green)) top left / 1rem 1rem no-repeat,
        linear-gradient(var(--primary-green), var(--primary-green)) top right / 1rem 1rem no-repeat,
        linear-gradient(var(--primary-green), var(--primary-green)) bottom left / 1rem 1rem no-repeat,
        linear-gradient(var(--primary-green), var(--primary-green)) bottom right / 1rem 1rem no-repeat;
}
.contact > * { position: relative; }
```

### 11. Footer

**Archivo:** `css/footer.css`

**Qué es:** logo y descripción, mapa del sitio, copyright y enlace para volver arriba.

```html
<footer class="footer">
    <section class="footer__brand" aria-label="Vanta Creative Studio">
        <img src="media/vanta_logo.svg" alt="Vanta Creative Studio" width="1000" height="360" loading="lazy">
        <p>Estudio especializado en…</p>
        <p class="footer__locations"><strong>[Studio locations]</strong> London UK / Ciudad de México / Los Angeles CA</p>
    </section>

    <nav class="footer__nav" aria-label="Mapa del sitio">
        <h2>Mapa de ruta</h2>
        <ol>
            <li><a href="#trabajo">Trabajo</a></li>
            <!-- … -->
        </ol>
    </nav>

    <p class="footer__legal"><small>&copy; 2025 Vanta Creative Studio…</small></p>
    <a class="footer__top" href="#inicio">Volver arriba</a>
</footer>
```

Pasos:

1. Grid de dos columnas (`2fr 1fr`): marca a la izquierda, mapa a la derecha; debajo, copyright y "volver arriba".
2. Hay dos `<nav>` en la página, así que cada uno lleva un `aria-label` distinto.
3. La numeración "01 //", "02 //"… sale de otro contador CSS, igual que en Proceso.
4. "Volver arriba" es un enlace a `#inicio`. El deslizamiento suave lo da `html { scroll-behavior: smooth; }` en `base.css`.

```css
.footer { display: grid; grid-template-columns: minmax(0, 2fr) minmax(0, 1fr); padding: var(--size-lg) var(--gutter) var(--size-md); }
.footer__nav ol { counter-reset: route; }
.footer__nav li { counter-increment: route; }
.footer__nav li::before { content: "0" counter(route) " // "; }
```

### 12. Botones

**Archivo:** `css/botones.css`

Un botón es un `<a>` con la clase base `.btn` y una de color.

```html
<a class="btn btn-green btn--lg" href="#contacto">Texto <i class="ri-arrow-right-long-fill" aria-hidden="true"></i></a>
```

| Clase | Aspecto |
|---|---|
| `.btn-green` | Verde lleno con brillo. El principal. |
| `.btn-purple` | Oscuro con borde violeta. |
| `.btn-blackest__green` | Negro con borde y texto verdes. |
| `.btn-second-purple` | Violeta lleno. |
| `.btn--lg`, `.btn--xl` | Tamaños mayores. |

- Es `<a>` y no `<button>` porque **lleva a otro sitio**. `<button>` es para acciones que no navegan.
- `display: inline-flex` con `gap` separa el texto de la flecha.
- La flecha se desliza con `.btn:hover i { transform: translateX(.3rem); }`.
- Las variantes están anidadas dentro de `.btn` con `&`, que es CSS nativo:

```css
.btn {
    display: inline-flex; gap: var(--size-xxs);
    transition: background-color 300ms, color 300ms, box-shadow 300ms;

    &.btn-green {
        background-color: var(--primary-green);

        &:hover { background-color: white; }
    }
}
```

`&.btn-green` equivale a escribir `.btn.btn-green`.

### 13. Cómo añadir una sección nueva

1. Copiar este esqueleto dentro de `<main>`:

```html
<section class="section" id="mi-seccion" aria-labelledby="mi-seccion-title">
    <header class="section__header">
        <p class="tag">[ Sección 07 / Nombre ]</p>
        <h2 id="mi-seccion-title">Título</h2>
        <p>Frase de apoyo.</p>
    </header>

    <!-- contenido: una lista .grid con tarjetas .card, por ejemplo -->
</section>
```

2. Añadir `section--alt` si le toca fondo gris (las secciones van alternando).
3. Añadir su enlace en el menú del header y en el mapa del footer: `<li><a href="#mi-seccion">Nombre</a></li>`.
4. Si lleva tarjetas, reutilizar `.grid` y `.card`: no hace falta CSS nuevo.
5. Si necesita estilos propios, crear `css/mi-seccion.css` y enlazarlo en el `<head>`, antes de `footer.css`.
6. Para que aparezca al hacer scroll, añadir su selector a la lista del bloque `@supports` de `animaciones.css`.

## Efectos y animaciones (solo CSS)

**Archivo:** `css/animaciones.css` para los `@keyframes` y la aparición al hacer scroll. Los efectos de `:hover` están en el archivo de cada pieza.

| Efecto | Cómo se hace | Archivo |
|---|---|---|
| Entrada del hero al cargar | `@keyframes rise` con `animation-delay` escalonado. | `hero.css` |
| Aparición al hacer scroll | `animation-timeline: view()`. | `animaciones.css` |
| Tarjetas que se levantan y brillan | `:hover` con `transform: translateY()` y `box-shadow`. | `tarjetas.css` |
| Zoom en las imágenes | `transform: scale()` en `:hover`. | `tarjetas.css`, `componentes.css` |
| Velo violeta que se quita de la foto | `::after` con `mix-blend-mode`, a `opacity: 0` en `:hover`. | `tarjetas.css` |
| Punto que late en las etiquetas | `::before` con `@keyframes pulse`. | `componentes.css` |
| Aro que late en el icono de play | `@keyframes pulse-ring` con `box-shadow`. | `hero.css` |
| Flecha que rebota | `@keyframes bounce`. | `hero.css` |
| Manchas de luz que se mueven | `::before` y `::after` con `@keyframes drift`. | `hero.css` |
| Flechas que se deslizan | `transform: translateX()` en `:hover`. | `botones.css`, `componentes.css` |

### Cómo funciona una animación

1. Se define con `@keyframes` qué cambia:

```css
@keyframes rise {
    from { opacity: 0; transform: translateY(2rem); }
}
```

Solo tiene `from`: el final es el estado normal del elemento.

2. Se aplica con `animation`:

```css
.hero__copy > * { animation: rise 700ms cubic-bezier(.2, .7, .2, 1) backwards; }
.hero__copy > :nth-child(2) { animation-delay: 90ms; }
```

`backwards` mantiene el elemento invisible mientras espera su turno (`animation-delay`).

### Aparición al hacer scroll sin JavaScript

```css
@supports (animation-timeline: view()) {
    .grid > li, .step, .quote {
        animation: rise linear both;
        animation-timeline: view();
        animation-range: entry 0% entry 55%;
    }
}
```

- `animation-timeline: view()` hace que la animación no avance con el tiempo, sino con **cuánto ha entrado el elemento en pantalla**.
- `animation-range` dice en qué tramo de esa entrada ocurre.
- `@supports` protege a los navegadores que aún no lo tienen: saltan el bloque y muestran todo sin animar.

### Transiciones

Un `:hover` cambia de golpe. Para que sea suave, el `transition` va **en el elemento base**, no dentro del `:hover`:

```css
.card { transition: transform 300ms; }      /* anima al entrar y al salir */
.card:hover { transform: translateY(-.375rem); }
```

### Respeto por quien no quiere animaciones

```css
@media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition: none !important; }
}
```

Quien tenga desactivadas las animaciones en su sistema no ve ninguna.

## Responsive

Tres cortes. Cada archivo CSS trae los suyos al final.

| Ancho | Qué cambia | Archivos |
|---|---|---|
| Menos de 1180 px | Se oculta "Live stage"; las rejillas de 4 pasan a 2 columnas. | `header.css`, `secciones.css`, `proceso.css` |
| Menos de 900 px | Header en dos filas y sin fijar; hero en una columna; margen lateral de 1rem; footer en una columna. | `base.css`, `header.css`, `hero.css`, `secciones.css`, `botones.css`, `contacto.css`, `footer.css` |
| Menos de 560 px | Todas las rejillas en una columna. | `secciones.css`, `proceso.css` |

Varias partes no necesitan `@media` porque se adaptan solas:

- `repeat(auto-fit, minmax(…, 1fr))` en las rejillas de dos columnas y en las cifras;
- `clamp()` en los tamaños de letra y en los márgenes verticales;
- `flex-wrap: wrap` en las filas de botones.

## Errores del CSS original que se corrigieron

- `--font-link` se usaba y no existía. Ahora está definida.
- `.link` usaba `--space-xxs`; la variable se llama `--size-xxs`.
- Había un `;;` doble en `.btn`.
- No había color de fondo: el logo, de letras claras, no se leía sobre blanco.
- `img { width: 100%; object-fit: cover }` afectaba a todas las imágenes. Ahora solo aplica donde hace falta.
- Los `transition` estaban dentro de `:hover`, así que solo animaba al entrar.
- El botón del menú decía "book a tour" dentro de la lista y en celular quedaba fuera de pantalla.

## Lo que se dejó fuera del diseño de Stitch

- **Formulario de suscripción y enlaces a redes** del footer: en el diseño no llevan a ningún lado. Se agregan cuando existan las cuentas y un servicio que reciba el formulario.
- **"Agendar llamada (30 min)"** y la lista "Especificaciones de tour": enlaces vacíos en el diseño.
- **El botón "DANIEL ORTEGA"** bajo el testimonio: parece un error del diseño. Se cambió por "Ver más testimonios".
- **Menú hamburguesa en celular:** necesita JavaScript.

## Antes de publicar

1. Revisar que proyectos, cifras, testimonio y correo sean reales. Si es un sitio de práctica no hay problema; si se va a usar con clientes, no se pueden poner artistas, premios ni testimonios que no existan.
2. Las imágenes las generó Stitch con IA. Cambiarlas por fotos de trabajos reales cuando las haya.
3. Descomentar `canonical`, `og:url` y `og:image` con la URL real.
4. Construir las páginas `trabajo.html`, `servicios.html`, `testimonios.html` y `sobre-nosotros.html` (el proyecto de Stitch ya tiene sus diseños).

## Cómo verla

Abrir `index.html` con Live Server en VS Code, o desde la carpeta del proyecto:

```powershell
python -m http.server 8000
```

y entrar a `http://localhost:8000`.
