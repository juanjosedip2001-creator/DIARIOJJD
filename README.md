# DIARIOJJDPerfecto. Voy a construir la PWA completa — con ícono, pantalla de carga, funciona sin internet, y guarda los datos entre sesiones.

La PWA está lista. Tiene pantalla de inicio con splash, 4 pestañas (Hoy / Score / Historial / Stats), guardado automático, y funciona sin internet.

**Para instalarla en tu celular, seguís estos pasos:**

La PWA necesita estar servida desde un servidor para que el navegador la reconozca como instalable. La opción más simple y gratuita es subirla a GitHub Pages:

1. Entrás a **github.com**, creás una cuenta gratis si no tenés
2. Creás un repositorio nuevo llamado `diario-jjd`
3. Subís los 5 archivos del ZIP (index.html, sw.js, manifest.json, icon-192.png, icon-512.png)
4. En Settings → Pages → Source: Branch main → Save
5. Te da una URL tipo `tuusuario.github.io/diario-jjd`
6. Abrís esa URL en Chrome del celular → menú de tres puntos → "Añadir a pantalla de inicio"

Y queda como app, con ícono propio, sin barra del navegador, igual que cualquier app del Play Store.

**Si no querés hacer eso**, la alternativa inmediata es: descargás solo el `index.html`, lo guardás en el celular, y lo abrís con Chrome. No se instala como app pero funciona igual para registrar.

¿Querés que te explique el proceso de GitHub paso a paso, o preferís usar el HTML directo por ahora?
