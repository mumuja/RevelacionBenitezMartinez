# Revelación de Género — Bebé Benítez Martínez

Invitación digital interactiva lista para desplegar en **GitHub Pages** y conectar opcionalmente a **Supabase**.

## Archivos incluidos
- `index.html`: Invitación completa (portada tipo sobre, cuenta regresiva, detalles, mapa, votación en vivo Team Niño vs Team Niña, RSVP general y muro de deseos).
- `supabase_setup.sql`: Script SQL para crear la tabla `confirmaciones_revelacion` y sus políticas RLS en Supabase.

## Cómo subirlo a GitHub Pages
1. Crea un repositorio nuevo en GitHub (ej. `revelacion-benitez-martinez`).
2. Sube `index.html` a la raíz del repositorio.
3. Ve a **Settings > Pages > Source**, elige la rama `main` y la carpeta `/ (root)`, y guarda.
4. En unos segundos tendrás tu enlace público listo para compartir.

## Cómo conectarlo a Supabase
1. En el SQL Editor de tu proyecto Supabase, ejecuta el contenido de `supabase_setup.sql`.
2. Abre `index.html`, busca las líneas `SUPABASE_URL` y `SUPABASE_ANON_KEY`, y pega las credenciales de tu proyecto.
