# FORMA — Objetos esenciales

Tienda online estática (build de producción): prendas, accesorios y objetos de hogar.

## Contenido

- `index.html` — punto de entrada
- `forma.js` — bundle de la aplicación
- `forma.css` — estilos
- `favicon.svg` — icono del sitio

## Uso en local

Los archivos usan rutas relativas, así que basta con servir la carpeta:

```bash
python3 -m http.server 8000
```

Luego abre http://localhost:8000

## Publicar con GitHub Pages

En Settings → Pages, selecciona la rama y la carpeta raíz (`/`). El archivo
`.nojekyll` evita que Jekyll procese los assets.
