# Carga de Emergencia — prototipo

Sitio estático (un solo `index.html`). Prototipo de demostración: autos, precios, chofer y tiempos son de ejemplo.

## Subir a Vercel

**Opción A — desde la terminal (la más rápida)**
1. Descomprimí esta carpeta y abrí una terminal adentro.
2. Ejecutá `npx vercel --prod`
3. La primera vez te pide iniciar sesión en el navegador y confirmar el nombre del proyecto (Enter a todo).
4. Al final te muestra la URL pública.

**Opción B — desde GitHub**
1. Subí esta carpeta a un repositorio de GitHub.
2. En vercel.com → Add New → Project → importá el repo.
3. Framework: *Other*, sin comando de build. Deploy.

## Mapa (gratis, sin API key)
- **Leaflet** + mosaicos de **CARTO / OpenStreetMap** para el mapa real e interactivo (zoom, arrastrar, tocar para mover el pin).
- **OSRM** (router.project-osrm.org) para la ruta real por calles del móvil hasta el auto.
- **Nominatim** (OpenStreetMap) para mostrar la dirección del punto marcado.
- **Geolocalización del navegador** para "Usar mi ubicación" (requiere HTTPS, Vercel ya lo da).

Los servidores públicos de OSRM y Nominatim son para demos y bajo volumen. Para producción conviene un proveedor con cuenta (Mapbox, MapTiler, Google Maps) o servidores propios.

© OpenStreetMap · © CARTO.
