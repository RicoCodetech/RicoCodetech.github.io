# Portafolio — Oscar Rico

Sitio personal multilingüe (ES/EN/RU) de Oscar Rico, desarrollador backend Java.
Publicado con GitHub Pages en https://ricocodetech.github.io.

## Stack

HTML5, CSS3 y JavaScript vanilla. Sin build, sin frameworks y sin dependencias
externas. Tipografía del sistema y estilos propios en `assets/css/styles.css`.

## Estructura

```
.
├── index.html
├── 404.html
├── .nojekyll
├── .gitignore
├── README.md
├── robots.txt
├── sitemap.xml
└── assets/
    ├── css/styles.css
    ├── js/i18n.js
    ├── js/main.js
    ├── cv/
    └── img/
```

## Desarrollo local

```bash
python3 -m http.server 8000
```

Abrir http://localhost:8000.

## Contenido

- `assets/js/i18n.js`: textos en español, inglés y ruso.
- `robots.txt` y `sitemap.xml`: directrices de indexación para buscadores.
- `assets/cv/`: PDF del CV en `Oscar-Rico-CV.pdf`, enlazado desde el botón
  con `download`. Si el archivo faltara, el botón vuelve al formulario de
  contacto y muestra un aviso, sin provocar un 404.

## Publicación

El sitio se sirve desde el repositorio `RicoCodetech.github.io`, rama `main` y
carpeta raíz. En GitHub: *Settings → Pages → Deploy from a branch → main → / (root)*.

## Pendientes

- Tarjeta del proyecto Spring Boot/API REST.
