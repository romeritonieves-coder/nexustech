<div align="center"> <img src="assets/img/logo.png" alt="Nexus Tech" width="140">

# ⚡ Nexus Tech — TechBlog

### El blog de tecnología hecho 100% con HTML5 y CSS3 puro — sin frameworks, sin JavaScript.

![fondo](https://i.ibb.co/KtXTzDt/fondo-pagina.avif)

</div>

------

## 📖 Índice

- [Sobre el proyecto](#-sobre-el-proyecto)
- [Vista previa](#-vista-previa)
- [Características](#-características)
- [Tecnologías](#-tecnologías)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Mapa del sitio](#-mapa-del-sitio)
- [Cómo verlo](#-cómo-verlo)
- [Paleta de colores](#-paleta-de-colores)
- [Notas de desarrollo](#-notas-de-desarrollo)

------

## 🚀 Sobre el proyecto

**Nexus Tech** es un sitio web de blog tecnológico de 6 páginas: artículos por categoría, reseñas de productos con comparativa, un espacio de comunidad, listado de eventos y un formulario de contacto.

Todo el proyecto está construido **sin una sola línea de JavaScript** 🙅‍♂️ — el menú móvil, las ventanas emergentes de información y la validación de formularios se resuelven íntegramente con trucos de CSS puro (`:target`, `:checked`, `:valid` / `:invalid`).

------

## 🖼️ Vista previa

<div align="center"> <img src="assets/img/hero-inicio.jpg" alt="Hero Inicio" width="45%"> <img src="assets/img/categorias-articulo-01.jpg" alt="Artículo destacado" width="45%"> </div> <div align="center"> <img src="assets/img/resena-producto-01.jpg" alt="Reseña de producto" width="30%"> <img src="assets/img/evento-01.jpg" alt="Evento tech" width="30%"> <img src="assets/img/aerbook.jpg" alt="Reseña laptop" width="30%"> </div>

------

## ✨ Características

- 📱 **Diseño responsivo mobile-first** — puntos de quiebre en `600px`, `768px` y `1024px`.
- 🍔 **Menú hamburguesa 100% CSS** — checkbox oculto + `<label>` y el selector `:checked`, sin una línea de JS.
- 🪟 **Ventanas de información (modales) sin JavaScript** — técnica `:target`, usadas en:
  - 🏠 Inicio → botón "Leer más"
  - 🗂️ Categorías → los 15 artículos
  - ⭐ Reseñas → los 4 productos
  - 📅 Eventos → "Sitio oficial" de cada evento
- 🎨 **Fondos con imagen + difuminado** en header, hero y footer, coordinados con la paleta del sitio.
- 🧩 **Grid de reseñas responsivo** — 1 columna en móvil → 2 en tablet → 3 en escritorio.
- ✅ **Formulario de contacto con validación visual** (`:valid` / `:invalid`), sin backend.
- 🗨️ Sidebar de filtros, tabla comparativa, foro de comunidad y calendario de eventos — visuales, según el alcance HTML/CSS del proyecto.

------

## 🛠️ Tecnologías

| Tecnología        | Uso                                                          |
| ----------------- | ------------------------------------------------------------ |
| 🧱 HTML5 semántico | Estructura de las 6 páginas                                  |
| 🎨 CSS3            | Variables (`:root`), Grid, Flexbox, `:target`, `:checked`, `:valid`/`:invalid` |
| 🔤 Google Fonts    | Space Grotesk (títulos) + Inter (texto)                      |
| 🧩 BEM             | Convención de nombres de clases                              |
| 🚫 JavaScript      | Cero — todo resuelto con CSS                                 |

------

## 📁 Estructura del proyecto

```
Proyecto_NexusTech/
├── 📂 assets/
│   ├── 🎨 css/
│   │   ├── main.css        → variables globales, reset, tipografía, imports
│   │   ├── layout.css      → header, hero, grids de cada página
│   │   ├── components.css  → tarjetas, botones, inputs, modales (BEM)
│   │   └── responsive.css  → media queries mobile-first
│   └── 🖼️ img/              → logo, fondos, artículos, productos, eventos, avatares
├── 📂 pages/
│   ├── categorias.html
│   ├── resenas.html
│   ├── comunidad.html
│   ├── eventos.html
│   └── contacto.html
├── index.html
└── README.md
```

------

## 🗺️ Mapa del sitio

| Página       | Ruta                    | Descripción                                  |
| ------------ | ----------------------- | -------------------------------------------- |
| 🏠 Inicio     | `index.html`            | Hero, artículos destacados, modal de info    |
| 🗂️ Categorías | `pages/categorias.html` | 15 artículos, filtros por categoría, modales |
| ⭐ Reseñas    | `pages/resenas.html`    | 4 productos, comparativa, comentarios        |
| 👥 Comunidad  | `pages/comunidad.html`  | Foro y avatares de usuarios                  |
| 📅 Eventos    | `pages/eventos.html`    | Calendario y tarjetas de eventos con modal   |
| ✉️ Contacto   | `pages/contacto.html`   | Formulario con validación visual             |

------

## ▶️ Cómo verlo

1. 📥 Descarga o clona el repositorio.
2. 🖱️ Abre `index.html` en cualquier navegador — no requiere servidor, instalación ni build.
3. 🧭 Navega entre las 6 páginas desde el menú superior (o el ☰ menú hamburguesa en móvil).

------

## 🎨 Paleta de colores

<div align="center">

| Color                                                        | Uso                     |
| ------------------------------------------------------------ | ----------------------- |
| ![](https://i.ibb.co/jkDrQddr/categorias-articulo-01.jpg) `#4F46E5` | componentes             |
| ![](https://i.ibb.co/DHbBMR9M/8-BHQFHBNDTS7hw-Eb-Vbn-MGZ.jpg) `#4CD7F6 | componentes secundarios |
| ![](https://i.ibb.co/LXXsZDcH/logo.png) `#A855F7`            | colores mas usados      |
| ![Mostrar imagen](https://i.ibb.co/G4bQgLws/categorias-articulo-02.jpg) `#0B1326` | imprecion de la pagina  |
| ![](https://i.ibb.co/WpMf5kmY/categorias-articulo-03.jpg) `#151D33` | colores Superficiales   |

</div>

------

## 📝 Notas de desarrollo

- 💬 El foro de comunidad, la paginación y el calendario de eventos son **visuales**, sin funcionalidad real — el alcance del proyecto es exclusivamente HTML/CSS.
- 🖼️ Todas las imágenes ya están integradas en `assets/img/`.
- 🚫 No hay backend ni JavaScript en ningún punto del sitio.

<div align="center">

------

Hecho con 🧠 + ☕ por **Jhon Steeven Romero Nieves** — © 2026 Nexus Tech

</div>