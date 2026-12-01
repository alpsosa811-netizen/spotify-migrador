# Migrador de Spotify

Página de un solo archivo (`index.html`) que exporta y restaura la biblioteca de una cuenta de Spotify:
- Canciones guardadas ("Tus me gusta"), manteniendo el orden
- Playlists creadas por el usuario (y, si quieres, copias de las que sigue)
- Álbumes guardados
- Artistas seguidos

## 1. Crear la app en Spotify (una sola vez)
1. Entra en https://developer.spotify.com/dashboard e inicia sesión.
2. **Create app** → marca "Web API".
3. En **Redirect URIs** agrega la URL exacta donde abrirás la página (la página te la muestra en el paso 1). Por ejemplo:
   - Local: `http://127.0.0.1:8888/`  (Spotify **no** acepta `localhost`, usa `127.0.0.1`)
   - Publicada: `https://tu-usuario.github.io/spotify-migrador/`
4. Copia el **Client ID** y pégalo en la página.

## 2. Abrir la página
Local:
```bash
cd spotify-migrador && python3 -m http.server 8888 --bind 127.0.0.1
```
Luego abre http://127.0.0.1:8888/

También puedes subirla a GitHub Pages, Netlify o Vercel (debe ser HTTPS).

## 3. Flujo con un cliente (dashboard paso a paso)
1. **Abrir cuenta anterior** → se abre Spotify y el cliente ingresa con su cuenta VIEJA.
   El dashboard muestra cuántas canciones, playlists, álbumes y artistas tiene.
2. **Exportar todo y descargar** → se descarga `spotify-backup_....json` y además queda guardado en la página.
3. **Cerrar sesión y abrir cuenta nueva** → se cierra la sesión anterior y Spotify vuelve a pedir ingreso:
   el cliente entra con su cuenta NUEVA. (Si entra sola la anterior, pulsa "Cambiar de cuenta" en Spotify.)
4. **Importar todo** → el respaldo ya está cargado (o puedes subir el `.json` a mano) y todo se pasa a la cuenta nueva.
5. **Empezar con otro cliente** → borra sesión y respaldo de la página.

## Limitaciones importantes
- **Modo desarrollo:** las apps nuevas de Spotify están en "Development mode": solo funcionan
  con las cuentas que agregues en *Dashboard → tu app → User Management* (cupo limitado de usuarios).
  Agrega ahí el correo de la cuenta vieja y de la nueva de cada cliente antes de usar la página.
  Para usarlo sin límite con muchos clientes hay que solicitar "Extended Quota" a Spotify, que hoy exige requisitos de empresa.
- Spotify ha venido restringiendo endpoints; en modo desarrollo puede requerir que la cuenta dueña de la app sea Premium.
- Archivos locales (canciones subidas desde la PC) no se pueden migrar; se omiten.
- Las playlists de Spotify (Descubrimiento semanal, Daily Mix, etc.) no se pueden leer por API.
- Las portadas personalizadas de playlists no se copian.
- Canciones no disponibles en el país de la cuenta nueva pueden no aparecer.
- El archivo `.json` contiene la biblioteca del cliente: trátalo como dato privado y bórralo al terminar.
