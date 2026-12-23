PAQUETE PWA — MENSAJES SIMULADOR

Contenido:
- index.html: aplicación.
- manifest.webmanifest: configuración instalable.
- service-worker.js: caché/offline básico.
- icons/: iconos de 192 y 512 px.

Para usar en PWABuilder:
1. Publica el contenido de esta carpeta en un hosting HTTPS (por ejemplo GitHub Pages).
2. Abre PWABuilder e introduce la URL publicada.
3. Revisa manifest y service worker, y genera el paquete deseado.

Los mensajes enviados desde la interfaz son mensajes locales de demostración: no se envían como SMS reales ni llegan a teléfonos externos.
Los datos se guardan en localStorage del navegador/dispositivo.
