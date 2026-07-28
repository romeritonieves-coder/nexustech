# Nexus Tech — TechBlog

Plataforma web para el blog de tecnología Nexus Tech. Proyecto desarrollado con HTML5 y CSS3 puro (sin frameworks), siguiendo metodología BEM y enfoque mobile-first.

## Descripción del proyecto

Sitio de 6 páginas (Inicio, Categorías, Reseñas, Comunidad, Eventos y Contacto) que presenta artículos, reseñas de productos y espacios de comunidad para lectores de tecnología. Incluye grid de artículos, sidebar de filtros, tabla comparativa, formulario con validación visual (sin JavaScript) y diseño totalmente responsivo.

## Estructura del proyecto

```
Proyecto_Skill_HTML_CSS_NexusTech/
├── assets/
│   ├── css/
│   │   ├── main.css        (variables globales, reset, imports)
│   │   ├── layout.css      (grid y estructura base)
│   │   ├── components.css  (tarjetas, botones, inputs — BEM)
│   │   └── responsive.css  (media queries mobile-first)
│   ├── img/                (imágenes — ver IMAGENES-GUIA.md)
│   └── icons/               (iconos SVG)
├── pages/
│   ├── categorias.html
│   ├── resenas.html
│   ├── comunidad.html
│   ├── eventos.html
│   └── contacto.html
├── index.html
├── IMAGENES-GUIA.md         (guía de las ~30 imágenes: ruta, tamaño y contenido sugerido)
└── README.md
```

## Tecnologías utilizadas

- HTML5 semántico
- CSS3 (Variables/Custom Properties, Grid, Flexbox, pseudoclases `:valid`/`:invalid`)
- Metodología BEM para el nombrado de clases
- Google Fonts (Space Grotesk + Inter)

## Cómo visualizar el proyecto

1. Descarga o clona el repositorio.
2. Agrega las imágenes indicadas en `IMAGENES-GUIA.md` dentro de `assets/img/` y `assets/icons/`.
3. Abre `index.html` en cualquier navegador (no requiere servidor ni instalación).

## Pendientes / notas de desarrollo

- Reemplazar todas las imágenes placeholder según `IMAGENES-GUIA.md`.
- El menú de navegación en móvil (`nav__toggle`) muestra el botón hamburguesa; falta agregar el JavaScript opcional para desplegarlo si el instructor lo permite (el proyecto es solo HTML/CSS).
- Los formularios, foros, paginación y calendario son visuales, sin funcionalidad, según lo definido en los requerimientos del proyecto.