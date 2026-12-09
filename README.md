# Valhalla — Auditoría de Calidad y Seguridad de Software

Landing page responsiva desarrollada para **Valhalla**, firma especializada en auditoría de código, seguridad aplicativa y aseguramiento de calidad (QA) para pymes y startups latinoamericanas.

🌐 **Despliegue en GitHub Pages:** [Ver sitio en vivo](https://maecabrera007-afk.github.io/Valhalla-landing-Miguel-Angel-Echavarria-Cabrera/).

---

## 🛠️ Stack Tecnológico y Restricciones

El proyecto cumple con una arquitectura ligera, accesible y libre de dependencias de compilación:

* **HTML5 Semántico:** Estructura basada en etiquetas nativas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<details>`, `<summary>`,  `<footer>`) 
  
* **CSS3 Vanilla (`css/styles.css`):** Maquetación construida con Custom Properties (`:root`), Flexbox, CSS Grid y enfoque **Mobile-First**.
* **Cero JavaScript Propio:** Todas las interacciones de interfaz se resolvieron de forma nativa mediante HTML5 y CSS3.

---

## 🎨 Sistema de Diseño

### Paleta de Colores

| Token | Valor Hex | Uso principal |
| :--- | :--- | :--- |
| `--color-bg` | `#0D121C` | Fondo principal de la página |
| `--color-surface` | `#1C2333` | Tarjetas, campos de formulario y menú móvil |
| `--color-footer` | `#1E293B` | Fondo del pie de página |
| `--color-accent` | `#D6F98A` | Color de acento, botones primarios e íconos destacados |
| `--color-text` | `#FFFFFF` | Tipografía principal |
| `--color-muted` | `#8A93A6` | Textos secundarios y descripciones |
| `--color-on-accent` | `#0D121C` | Texto sobre fondos en color acento |
| `--color-error` | `#FF6B6B` | Borde de validación en correos inválidos |

### Tipografía y Breakpoints

* **Tipografía:** `Inter` (`400`, `500`, `600`, `700`) cargada desde Google Fonts.
* **Radios de borde:** `24px` para tarjetas e imágenes (`--radius-card`) y `999px` para botones, etiquetas e inputs tipo píldora (`--radius-pill`).
* **Breakpoints (Mobile-First):**
  * Base: `320px+` (móviles en vertical).
  * `480px+`: unificación en píldora de los formularios de suscripción.
  * `768px+`: navegación horizontal y grillas de dos columnas.
  * `1024px+`: escala tipográfica y distribución completa de escritorio.

---

## ⚙️ Decisiones Técnicas Sin JavaScript

1. **Menú móvil desplegable:** Implementado mediante un `<input type="checkbox" id="menu-toggle">` oculto vinculado a su `<label>` y controlado con el selector `:checked ~ .main-nav`.
2. **Validación nativa de formularios:** Los formularios del Hero y del Boletín utilizan `type="email"`, `required` y la pseudoclase `:not(:placeholder-shown):invalid` para mostrar retroalimentación visual únicamente cuando el usuario ingresa un formato de correo incorrecto.
3. **Acordeón de Preguntas Frecuentes (`#faq`):** Construido con las etiquetas nativas `<details>` y `<summary>`, animando el indicador `+` con CSS al detectar el atributo `[open]`.
4. **Carrusel de Testimonios (`#testimonials`):** Contenedor horizontal con `scroll-snap-type: x mandatory`, desplazamiento suave (`scroll-behavior: smooth`) y navegación directa mediante anclas (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`).
5. **Accesibilidad por teclado:** Todos los enlaces, botones, campos y elementos desplegables cuentan con estados `:focus-visible` de alto contraste en color `#D6F98A`.

---

## 📁 Estructura del Repositorio

```text
valhalla-landing-miguel-echavarria/
├── index.html                  # Documento principal con HTML5 semántico
├── css/
│   └── styles.css              # Hoja de estilos vanilla (tokens, layout y responsive)
├── assets/
│   └── images/                 # Recursos gráficos optimizados en local
│       ├── about-team.jpg
│       ├── avatar-amelia.jpg
│       ├── avatar-jacobo.jpg
│       └── avatar-mariana.jpg
├── README.md                   # Documentación técnica del proyecto
└── PROMPTS.md                  # Bitácora de consultas y uso de IA