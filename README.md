# Nexo Retail — Caso de estudio

Sitio estático de un caso de estudio full-stack: un portal de monitoreo operativo para ventas, inventario y colas de integración en varias operaciones de Latinoamérica.

- **Sitio publicado:** https://carlos-galan-sv.github.io/nexo-retail/
- **Demo interactiva:** https://carlos-galan-sv.github.io/nexo-retail/demo.html
- **Caso de estudio (fuente):** `index.html`
- **Carrusel:** `assets/carrusel/slide-01.jpg` … `slide-06.jpg` (fuente editable: `carrusel.html`)
- **Datos:** ficticios. No hay conexión a Oracle ni información de clientes.
- **Código del sistema real:** privado por confidencialidad.

## Ver en local

Abre `index.html` con doble clic o sirve la carpeta con cualquier servidor estático:

```bash
npx serve .
```

No requiere build, Node.js en producción ni variables de entorno.

## Publicación

El sitio se publica con GitHub Pages desde la rama `main`, carpeta raíz. La tarjeta social (`og:image`) apunta a la URL absoluta de `assets/og.jpg`.