# Rodaje 🏍️ — control de km para la revisión

App web (PWA) para apuntar los km diarios de la moto y calcular **cuándo llamar** para reservar la revisión del rodaje (900–1000 km), con el margen de antelación que quieras.

Los datos se guardan **solo en tu móvil** (localStorage). No hay servidor ni cuentas.

## Archivos
```
index.html            ← la app entera
manifest.webmanifest  ← para instalarla como app
sw.js                 ← funciona sin conexión
icon-192.png / icon-512.png / apple-touch-icon.png
```
Súbelos todos juntos en la misma carpeta.

## Subir a Vercel (elige una)

**A) Arrastrar y soltar (lo más rápido)**
1. Entra en https://vercel.com → *Add New… → Project*.
2. Arrastra la carpeta con estos archivos.
3. *Deploy*. Te da una URL tipo `rodaje-xxxx.vercel.app`.

**B) Con la CLI**
```bash
npm i -g vercel
cd carpeta-del-proyecto
vercel        # sigue el asistente
vercel --prod # publica en producción
```
No necesita configuración: Vercel lo detecta como sitio estático.

**C) Desde GitHub**
Sube los archivos a un repo → en Vercel *Import Git Repository* → *Deploy*.

## En el iPhone
1. Abre la URL en **Safari**.
2. Compartir → **Añadir a pantalla de inicio**. Se abre a pantalla completa como una app.

## Aviso diario
iOS no permite que una web te avise sola cuando está cerrada. Solución fiable, dentro de la app:
- Pestaña **Histórico → Aviso diario**: pon la hora y **Descargar aviso diario (.ics)**.
- Ábrelo: se añade a **Calendario** un recordatorio que se repite cada día a esa hora.

## Ajustes (icono ⚙)
- **Km actuales del odómetro** y **fecha de compra** (para calcular la media).
- Ventana de revisión (por defecto 900–1000 km).
- Días de antelación para llamar (por defecto 30).
