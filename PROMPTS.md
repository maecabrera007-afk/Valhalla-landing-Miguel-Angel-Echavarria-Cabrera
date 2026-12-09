# Registro de Uso de IA — Proyecto Valhalla

* **Proyecto:** Valhalla — Auditoría de Calidad y Seguridad de Software
* **Autor:** Miguel Ángel Echavarría Cabrera
* **Clan:** Turing
* **Cohorte:** Cohorte 8 (Grupo Tarde)
* **Herramienta utilizada:** Google Gemini

---

## 📋 Criterio de Uso

La inteligencia artificial se empleó como herramienta de consulta técnica puntual para depurar comandos de Git, validar decisiones de HTML5 semántico, resolver interacciones con CSS3 puro sin JavaScript y estructurar la documentación del repositorio. Todo el código fue revisado, adaptado y probado manualmente en local y en GitHub Pages.

---

## 💬 Bitácora de Consultas (Prompts)

### 1. Configuración de Git y gestión de repositorio remoto
* **Consulta realizada:**
  > *"Al hacer `git commit` me aparece `fatal: name consists only of disallowed characters` y al hacer `push` me da error `403` apuntando a otro repositorio. ¿Cómo quito el apuntador remoto anterior, verifico qué usuario está logueado y dejo mi repositorio como único?"*
* **Respuesta y aprendizaje:**
  Explicación sobre la limpieza de `user.name` vacío en la configuración local de Git, eliminación del remoto previo con `git remote remove origin`, consulta de credenciales activas y vinculación de la rama `main` y `develop` hacia el repositorio propio.
* **Ajuste manual aplicado:**
  Se configuró `user.name` y `user.email` en el repositorio local, se creó el repositorio público `valhalla-landing-miguel-echavarria` en GitHub y se organizaron los commits por sección desde `develop`.

---

### 2. Semántica HTML5 en formularios y estructura base sin clases
* **Consulta realizada:**
  > *"En `<form action="#home">`, ¿para qué sirve `action` y por qué ponerlo en vez de `href`? Además, necesito primero la estructura en HTML5 semántico puro de todas las secciones sin clases CSS, y luego agregar las clases descriptivas."*
* **Respuesta y aprendizaje:**
  Diferencia entre atributos de envío de formularios (`action`) y enlaces (`href`), cómo evitar errores `404` y pasar la validación del W3C sin backend, y organización de secciones mediante `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<details>`, `<summary>`, `<blockquote>` y `<footer>`.
* **Ajuste manual aplicado:**
  Se maquetó primero `index.html` con etiquetas semánticas puras y los textos oficiales de Valhalla, verificando etiquetas `label`, atributos `alt` y rutas locales en `assets/images/` antes de incorporar las clases de estilo.

---

### 3. Interactividad y diseño responsivo en CSS3 Vanilla (sin JavaScript)
* **Consulta realizada:**
  > *"Necesito el CSS3 Mobile-First para Valhalla que integre el navbar transparente sobre el fondo del Hero, la píldora unificada de correo con validación visual, el menú móvil sin JavaScript, las dos columnas de Nosotros y Servicios, el acordeón FAQ y el carrusel de testimonios."*
* **Respuesta y aprendizaje:**
  Uso de `:checked ~ .main-nav` para el menú móvil, `:focus-within` y `:has(.pill-input:not(:placeholder-shown):invalid)` para la validación del formulario en píldora, animación de `summary::after` en `<details>` y desplazamiento horizontal con `scroll-snap-type: x mandatory` vinculado a anclas (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`).
* **Ajuste manual aplicado:**
  Se ajustaron los tokens oficiales (`#0D121C`, `#1C2333`, `#1E293B`, `#D6F98A`, `#FF6B6B`), los breakpoints (`480px`, `768px`, `1024px`) y la proporción de tarjetas tras revisar el renderizado en `375px` y `1440px`.