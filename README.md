## Montaje del servidor multimedia con Docker Compose

1. **`networks`**: se define una red bridge personalizada (`media-network`) para que todos los contenedores se comuniquen entre sí por nombre de servicio (ej. `radarr` puede llamar a `qbittorrent:5080` sin usar IPs).
2. **`qbittorrent`** (cliente de descargas torrent):
   - Imagen de LinuxServer.io.
   - `PUID`/`PGID`: control de permisos de usuario sobre los archivos creados (0 = root en este ejemplo).
   - `TZ`: zona horaria para logs correctos.
   - Volúmenes: mapeo de configuración y carpetas compartidas de descargas/películas/series — **clave para que otros contenedores accedan a los mismos archivos**.
   - Puertos: interfaz web (5080) y puerto de tráfico torrent (6881 TCP/UDP).
3. **`radarr`** (gestor automático de películas):
   - Se conecta a qbittorrent (vía la red interna) e indexadores (Prowlarr) para buscar y descargar películas automáticamente.
   - Comparte el volumen de `/movies` y `/downloads` con qBittorrent para poder mover/renombrar archivos descargados.
4. **`sonarr`** (gestor automático de series):
   - Misma lógica que Radarr, pero orientado a series y episodios (`/tv`).
5. **`prowlarr`** (gestor de indexadores):
   - Centraliza los indexadores/trackers y los distribuye automáticamente a Radarr y Sonarr (evita configurar cada indexador por separado).
6. **`bazarr`** (gestor de subtítulos):
   - Se integra con Radarr/Sonarr para descargar subtítulos automáticamente para el contenido ya organizado.
7. **`jellyfin`** (servidor multimedia / streaming):
   - Interfaz para ver el contenido organizado por Radarr/Sonarr.
   - Volúmenes en modo `:ro` (solo lectura) para las carpetas de medios — buena práctica de seguridad.
   - `devices: /dev/dri` — pasa la GPU integrada para **transcodificación por hardware** (reproducir contenido en dispositivos que no soportan el formato original sin saturar la CPU).
   - Puertos: interfaz web (8096), HTTPS (8920), descubrimiento DLNA (1900/udp, 7359/udp).
8. **`jellyseerr`** (gestor de solicitudes):
   - Interfaz tipo "Netflix" donde otros usuarios (familia, roommates) piden películas/series, y automáticamente se envían a Radarr/Sonarr para descarga.
9. **`app` (nginx-proxy-manager)**:
   - Reverse proxy con interfaz gráfica — se explica a profundidad en la siguiente sección.
