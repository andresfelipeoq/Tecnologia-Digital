<div align="center">

# Tecnología Digital

**Sitio web interactivo con 8 unidades: del hardware y los sistemas operativos al mantenimiento, la seguridad y la innovación.**

Docente: Ing. Andrés Felipe Osorio Quintero

[Ver el curso en YouTube](https://youtube.com/playlist?list=PLE7q_Iakb5hQ&si=tf7eMSwFOHrBQ6US)

</div>

---

## Descripción

Página web dinámica y responsive, en naranja y blanco, donde cada unidad es un botón desplegable que muestra sus temas. Cada tema explica qué es y por qué seguirá siendo importante hacia el futuro.

## Unidades

| N.º | Unidad |
|---|---|
| 1 | Fundamentos de la tecnología digital |
| 2 | Arquitectura y componentes del hardware |
| 3 | Sistemas operativos y plataformas digitales |
| 4 | Integración hardware–software para el procesamiento de datos |
| 5 | Infraestructura para la depuración y procesamiento de datos |
| 6 | Mantenimiento y soporte tecnológico |
| 7 | Seguridad tecnológica |
| 8 | Actualización tecnológica e innovación |

## Tecnologías utilizadas

Proyecto construido con **HTML5**, **CSS3** y **JavaScript** puro, sin librerías ni frameworks.

### HTML

| Elemento | Uso |
|---|---|
| `<!DOCTYPE html>`, `<html lang>`, `<head>`, `<body>` | Estructura base del documento |
| `<meta charset>` y `<meta name="viewport">` | Codificación y diseño responsive |
| `<title>`, `<link>`, `<script src>` | Título, hoja de estilos, fuentes y script |
| `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` | Etiquetas semánticas |
| `<h1>`, `<h2>`, `<h3>`, `<p>` | Títulos y párrafos |
| `<a>`, `<button>`, `<input type="search">` | Enlace a YouTube, botones y buscador |
| Atributos `aria-expanded`, `aria-controls`, `aria-label`, `aria-live` | Accesibilidad |
| Atributos `data-*`, `id`, `class`, `target`, `rel` | Datos personalizados, identificación y enlaces |

### CSS

- **Selectores:** de elemento, de clase, de id, de atributo (`[aria-expanded=true]`), descendiente e hijo, y pseudoclases como `:hover`, `:focus-visible` y `:first-child`.
- **Variables personalizadas** declaradas en `:root` (`--bg`, `--ink`, `--a`, `--b`) y usadas con `var()`.
- **Diseño:** Flexbox, CSS Grid (`repeat`, `auto-fill`, `minmax`) y `position: sticky`.
- **Responsive:** `@media (max-width)` y la función `clamp()` para tamaños de texto.
- **Efectos:** `transition`, `transform`, `linear-gradient`, `box-shadow`, `border-radius` y `grid-template-rows` animado para el despliegue.
- **Accesibilidad:** `@media (prefers-reduced-motion)`.
- **Fuentes:** Google Fonts con tipografías alternativas.

### JavaScript

- **Variables y constantes:** `const` y `let`.
- **Estructuras de datos:** arreglos y objetos, con el arreglo `DATA` que contiene todas las unidades.
- **Funciones:** funciones flecha y funciones declaradas.
- **Cadenas:** plantillas literales (template literals).
- **Arreglos:** `map`, `forEach`, `join`, `includes`.
- **DOM:** `getElementById`, `querySelector`, `querySelectorAll`, `closest`, `classList.toggle`, `dataset`, `setAttribute`, `innerHTML` y `scrollIntoView`.
- **Eventos:** `addEventListener` con delegación de eventos para clic y entrada de texto.
- **Seguridad:** función `esc` que escapa caracteres especiales antes de insertar texto.

## Estructura

```text
tecnologia-digital/
├── index.html     Estructura de la página
├── styles.css     Estilos, variables y diseño responsive
├── script.js      Datos de las unidades y comportamiento
└── README.md      Documentación
```

## Uso con Live Server

1. Abre la carpeta del proyecto en Visual Studio Code.
2. Instala la extensión **Live Server**.
3. Clic derecho sobre `index.html` y **Open with Live Server**.

## Publicar en GitHub Pages

1. Sube los cuatro archivos a la raíz de un repositorio público.
2. En **Settings**, **Pages**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
3. El sitio quedará en `https://TU_USUARIO.github.io/NOMBRE_DEL_REPOSITORIO/`.

## Editar el contenido

El texto está en el arreglo `DATA` de `script.js`. Cada tema tiene esta forma:

```js
L("Nombre del tema", "Qué es", "Por qué importa hacia el futuro")
```

---

<div align="center">

*Entender la tecnología es el primer paso para dominarla.*

</div>
