# Thermal studio

Generador de mapas térmicos artísticos: formas abstractas, conversión de imágenes, paletas editables, textura y exportación PNG. Interfaz con iconos Lucide.

## Vista local

Desde la raíz del proyecto:

```sh
python3 -m http.server 8080 --directory site
```

Abrir http://localhost:8080.

## Coolify desde un repositorio

1. Subir esta carpeta a un repositorio Git.
2. En Coolify, abrir el proyecto y entorno, crear una aplicación y conectar el repositorio.
3. Elegir el build pack **Dockerfile**.
4. Base Directory: `/`. Dockerfile Location: `/Dockerfile`.
5. Ports Exposes: `80`.
6. Configurar el dominio de la aplicación y desplegar.
7. Comprobar la URL, la carga de una imagen y la descarga de un PNG.

También se puede usar el build pack **Static** apuntando a `/site`, sin instalar dependencias ni ejecutar un build.

Documentación: https://coolify.io/docs/applications/builds/dockerfile
Alternativa estática: https://coolify.io/docs/applications/builds/static

## Archivos y funcionamiento

- `site/index.html`: portada con el índice de herramientas (miniaturas en `site/thumbs/`).
- `site/thermal/index.html`: Thermal studio, standalone; se sirve en `/thermal/`.
- `site/paint/index.html`: Thermal paint, pintura a mano con efecto térmico; se sirve en `/paint/`.
- `site/recolor/index.html`: Recolor, adapta imágenes subidas a una paleta propia; se sirve en `/recolor/`.
- `site/lava/index.html`: generador de fondos Lava (WebGL), standalone; se sirve en `/lava/`.
- `Dockerfile`: servidor Nginx en el puerto interno 80.
- `nginx.conf`: las páginas se sirven con `Cache-Control: no-cache` para que cada redeploy se vea sin recarga forzada; las imágenes se cachean 1 hora.
- No necesita backend, base de datos, variables de entorno ni almacenamiento persistente del servidor.
- Las imágenes se procesan en el navegador y no se suben al servidor. Al recargar, hay que volver a seleccionar la imagen.
- Los presets se pueden guardar/cargar como JSON. El contenedor intenta recordar los ajustes mediante almacenamiento local del navegador.
- Lucide se carga desde unpkg, fijado a la versión 1.17.0, y requiere conexión para mostrar los iconos. Los controles conservan texto visible.
- La conversión usa luminosidad y máscaras por transparencia o umbral; no es termografía real ni recorte automático con IA.

## Validación

La interfaz y sus controles se verificaron en navegador. El despliegue en Coolify requiere una instancia y un repositorio de destino; no está desplegado todavía.
