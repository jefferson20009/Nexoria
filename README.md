# ELDORIA 2.0

Prototipo inicial de una plataforma de fantasía: páginas animadas, mundos, criaturas, leyendas, biblioteca, lector de relatos originales, minijuego de acertijos, selector de idioma y pantallas de demostración de cuenta/VIP.

## Archivos
- HTML: `index.html`, `mundos.html`, `criaturas.html`, `leyendas.html`, `leer-mas.html`, `biblioteca.html`, `lector.html`, `juegos.html`, `vip.html`, `login.html`, `perfil.html`.
- CSS: `css/style.css`.
- JavaScript: `js/main.js`, `i18n.js`, `library.js`, `reader.js`, `games.js`, `vip.js`, `auth.js`.
- Base de datos de referencia: `supabase/schema.sql`.

## Probar
Extrae el ZIP, abre la carpeta en VS Code y usa Live Server. Las imágenes y fuentes externas requieren internet.

## GitHub Pages
Sube el contenido al repositorio conservando carpetas. En GitHub: Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.

## Estado importante
Esta entrega es un prototipo frontend. Registro, inicio de sesión, sincronización de datos, pagos y canje real de llaves NO están conectados. Los pagos están deshabilitados intencionalmente; los formularios no envían credenciales. No introduzcas datos personales reales ni tarjetas.

## Siguiente fase
1. Crear proyecto Supabase; configurar Auth y revisar el SQL/RLS.
2. Conectar favoritos y progreso de lectura mediante el cliente oficial.
3. Crear Edge Functions para emitir/canjear llaves y gestionar membresías.
4. Integrar checkout alojado de un proveedor compatible y webhook con firma verificada.
5. Probar en sandbox antes de producción. La cuenta de pagos debe estar administrada por un adulto responsable y cumplir las condiciones del proveedor.

## Planes definidos
- VIP I: 1 mes, USD 5.
- VIP II: 30 meses, precio por definir.
- VIP III: Premium, precio por definir.
