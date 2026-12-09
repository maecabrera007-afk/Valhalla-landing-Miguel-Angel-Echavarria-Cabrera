# Valhalla — Auditoría de Calidad y Seguridad de Software

* **Autor:** Miguel Ángel Echavarría Cabrera
* **Clan:** Turing
* **Cohorte:** Cohorte 8 (Grupo Tarde)

---

## 🔗 Enlaces del Proyecto

* **Repositorio en GitHub:** https://github.com/maecabrera007-afk/Valhalla-landing-Miguel-Angel-Echavarria-Cabrera
* **Sitio publicado (GitHub Pages):** https://maecabrera007-afk.github.io/Valhalla-landing-Miguel-Angel-Echavarria-Cabrera/

---

## 📸 Evidencias Visuales y Validación

### Vista Móvil (375 px)
![Vista móvil de Valhalla a 375 px](assets/images/preview-mobile-375.png)

### Vista Escritorio (1440 px)
![Vista escritorio de Valhalla a 1440 px](assets/images/preview-desktop-1440.png)

### Validación HTML5 (W3C Markup Validation Service)
![Resultado del validador W3C](assets/images/w3c-validation.png)

---

## 🧠 Decisiones Técnicas

1. **Uso de etiquetas semánticas nativas (`<details>`, `<summary>`, `<article>`, `<aside>`):**
   Para la sección de Preguntas Frecuentes (`#faq`) elegí las etiquetas nativas `<details>` y `<summary>` en lugar de `<div>` genéricos porque permiten abrir y cerrar cada respuesta con soporte nativo de teclado y lectores de pantalla sin escribir JavaScript. Asimismo, separé el bloque del boletín en un `<aside>`, cada testimonio y plan en un `<article>`, y la estructura principal en `<header>`, `<nav>`, `<main>` y `<footer>` para mejorar la accesibilidad y superar la validación del W3C sin advertencias.

2. **Criterio entre CSS Grid y Flexbox por sección:**
   Utilicé **CSS Grid** en secciones que requieren columnas estructuradas y proporciones definidas en escritorio, como Nosotros (`#about`), Cómo funciona (`#services`), Preguntas frecuentes + Boletín (`#faq`) y la grilla de precios (`#pricing`). En cambio, apliqué **Flexbox** en componentes lineales de una sola dimensión, como la barra de navegación, los formularios tipo píldora (donde el campo de correo y el botón se alinean en fila desde `480px`), la pista horizontal del carrusel de testimonios y el pie de página.

3. **Menú móvil desplegable sin JavaScript (`:checked`):**
   Para resolver la navegación responsiva en pantallas menores a `768px` cumpliendo la restricción de cero JavaScript propio, implementé un `<input type="checkbox" id="menu-toggle">` oculto visualmente junto a un `<label for="menu-toggle">` con el ícono de menú (`☰`). En CSS, la regla `.menu-checkbox:checked ~ .main-nav` cambia la visualización de `display: none` a `display: block` al pulsar el botón, y a partir de `768px` se oculta el botón y se muestra la barra horizontal completa.

---

## ✨ Plus Realizados

* **Plus A — Sección de Precios (`#pricing`) con framework CSS:**
  * **Framework elegido:** **Tailwind CSS v3 (`3.4.17`)** cargado mediante CDN oficial.
  * **Por qué lo elegí:** Permite construir rápidamente la distribución responsiva de tres tarjetas (`grid-cols-1 md:grid-cols-3`), estados `hover` y `focus-visible`, y bordes destacados para el plan más popular sin instalar dependencias con `npm` ni generar archivos de compilación. Además, configuré `corePlugins: { preflight: false }` dentro de `tailwind.config` para evitar que el reset automático de Tailwind sobrescribiera los estilos base definidos en `css/styles.css`.

---

## 🤖 Declaración de Uso de IA

* **¿Se utilizó IA?:** Sí.
* **¿En qué se utilizó?:** Como herramienta de apoyo puntual para revisar la jerarquía semántica del HTML5, depurar selectores CSS sin JavaScript (píldora de formulario con `:has()` e `:invalid`, carrusel con `scroll-snap` y menú con `:checked`) y estructurar la documentación técnica.
* **¿Dónde está documentado?:** El detalle de las consultas realizadas, respuestas obtenidas y ajustes aplicados manualmente se encuentra registrado en el archivo [`PROMPTS.md`](./PROMPTS.md).

---

## 🧩 Retos Encontrados y Soluciones

1. **Unificar el campo de correo y el botón dentro de una sola píldora con validación visual:**
   * *Reto:* En la referencia visual, el input y el botón de suscripción forman un único contenedor redondeado (`999px`), pero en pantallas móviles muy estrechas debían apilarse sin desbordarse y mostrar borde rojo (`#FF6B6B`) solo cuando el usuario escribiera un correo inválido.
   * *Solución:* En móvil (`< 480px`) dejé el input y el botón apilados como píldoras independientes; a partir de `480px` convertí el `<form>` en el contenedor con borde y fondo (`rgba(28, 35, 51, 0.65)`), eliminé el borde individual del `<input>` y utilicé `:focus-within` y `:has(.pill-input:not(:placeholder-shown):invalid)` para iluminar todo el contenedor según el estado de validación.

2. **Carrusel de testimonios navegable sin JavaScript:**
   * *Reto:* La referencia mostraba controles para desplazarse entre tarjetas de testimonios, pero no estaba permitido usar eventos `click` ni librerías externas en JavaScript.
   * *Solución:* Configuré el contenedor de tarjetas con `display: flex`, `overflow-x: auto`, `scroll-snap-type: x mandatory` y `scroll-behavior: smooth`, vinculando tres botones circulares mediante enlaces ancla (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`) que desplazan suavemente cada tarjeta al inicio del contenedor.

3. **Evitar conflictos de estilos al integrar Tailwind CSS v3 en `#pricing`:**
   * *Reto:* Al agregar el script del CDN de Tailwind v3, su hoja de reinicio (`preflight`) alteraba márgenes, tamaños de encabezados y estilos de botones del resto de la landing construida con CSS vanilla.
   * *Solución:* Desactivé `preflight` en la configuración en línea (`corePlugins: { preflight: false }`) y registré los tokens oficiales de Valhalla (`bg`, `surface`, `accent`, `muted`, `onAccent`) dentro de `theme.extend` para mantener coherencia visual entre ambas partes.

---

## 📁 Estructura del Proyecto

```text
valhalla-landing-miguel-echavarria/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   └── images/
│       ├── about-team.jpg
│       ├── avatar-amelia.jpg
│       ├── avatar-jacobo.jpg
│       ├── avatar-mariana.jpg
│       ├── preview-mobile-375.png
│       ├── preview-desktop-1440.png
│       └── w3c-validation.png
├── README.md
└── PROMPTS.md
```