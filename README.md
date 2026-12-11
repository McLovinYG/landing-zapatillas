# Lanzamiento Cero — KINETIQ Zero-G

Landing Page comercial de un solo documento web desarrollada para el proyecto **Lanzamiento Cero** del módulo de **Lenguajes de Marcas**.

- **Web publicada (GitHub Pages):** https://mclovinyg.github.io/landing-zapatillas/
- **Repositorio:** https://github.com/McLovinYG/landing-zapatillas

## Concepto del producto

- **Marca y producto:** **KINETIQ Zero-G** — zapatillas urbano-deportivas con amortiguación adaptativa inteligente *PulseFoam™* y tejido termosensible *AeroKnit 360*.
- **Eslogan:** *«Reinventa tu pisada. Gravedad opcional.»*
- **Público objetivo:** Runners urbanos, perfiles creativos y usuarios activos que buscan rendimiento deportivo y diseño minimalista para todo el día.
- **Modelos incluidos:**
  - **KINETIQ Pulse Core** (`149 €`) — Edición Urbana Esencial.
  - **KINETIQ Aero Pro** (`189 €`) — Edición Rendimiento Total (más vendida).
  - **KINETIQ Apex Carbon** (`229 €`) — Edición Limitada con chasis de fibra de carbono.

## Tecnologías y arquitectura

- **HTML5 semántico:** estructura limpia sin etiquetas `<div>` innecesarias (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<aside>`, `<fieldset>`, `<form>`, `<footer>`) y atributos `alt` descriptivos en todas las imágenes.
- **CSS3 Mobile First:** diseño base de una columna para móvil (`320px–480px`) sin scroll horizontal, variables globales en `:root`, combinación de **CSS Grid** y **Flexbox**, y media queries para tablet (`min-width: 768px`) y escritorio (`min-width: 1024px`).
- **Tipografías (Google Fonts):** `Syne` (titulares) y `Plus Jakarta Sans` (cuerpo).
- **Formulario comercial:** conectado mediante `POST` a Formspree (`https://formspree.io/f/xkjreagg`) con validaciones nativas HTML5 (`required`, `type="email"`, `pattern` en teléfono y código postal).

## Estructura del proyecto

```text
landing-zapatillas/
├── index.html
├── style.css
├── README.md
└── img/
    ├── hero-zapatilla.jpg
    ├── modelo-pulse-core.jpg
    ├── modelo-aero-pro.jpg
    ├── modelo-apex-carbon.jpg
    ├── logo-kinetiq.svg
    ├── icono-amortiguacion.svg
    ├── icono-termosensible.svg
    ├── icono-carbono.svg
    └── icono-agarre.svg
```

## Checklist de Autoevaluación del Alumno

- [x] He definido el nombre de mi producto, ventajas y público objetivo.
- [x] He elegido mi paleta de colores y 2 tipografías (importadas de Google Fonts).
- [x] El documento HTML tiene la estructura principal (`<header>`, `<main>`, `<footer>`).
- [x] He utilizado etiquetas semánticas (`<section>`, `<article>`) para organizar el contenido.
- [x] Todas las imágenes tienen atributos `alt` descriptivos.
- [x] He creado variables CSS en `:root` para mis colores y fuentes.
- [x] La vista móvil (320px - 480px) se ve correctamente sin scroll horizontal.
- [x] He implementado `@media` queries para Tablet y Escritorio.
- [x] He utilizado CSS Grid para distribuir las secciones principales en tamaños grandes.
- [x] El formulario contiene todos los campos exigidos (Nombre, Email, Teléfono, Opción de producto, Dirección).
- [x] He añadido validaciones HTML5 (`required`, `type="email"`).
- [x] Los inputs y el botón de enviar tienen estilos propios, incluyendo el estado `:focus`.
- [x] He vinculado el `action` del formulario con mi endpoint de Formspree.
- [x] He realizado un envío de prueba y el correo llega correctamente a mi bandeja de entrada.
- [x] He comprobado que los textos tienen suficiente contraste y se leen fácilmente.
