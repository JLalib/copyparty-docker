# 📦 copyparty-docker

[![GitHub Stars](https://img.shields.io/github/stars/9001/copyparty?style=flat-square&logo=github)](https://github.com/9001/copyparty)
[![Docker Pulls](https://img.shields.io/docker/pulls/copyparty/ac?style=flat-square&logo=docker)](https://hub.docker.com/r/copyparty/ac)
[![License](https://img.shields.io/github/license/9001/copyparty?style=flat-square)](https://github.com/9001/copyparty/blob/hovudstraum/LICENSE)

## 📋 Descripción general

**copyparty** es un servidor de archivos portable multiprotocolo escrito en Python que funciona en prácticamente cualquier dispositivo. Su característica principal es que todo el servidor cabe en un solo archivo autoextraíble (SFX) sin dependencias obligatorias. Soporta múltiples protocolos simultáneamente: HTTP/HTTPS, WebDAV, SFTP, FTP/FTPS, TFTP y SMB/CIFS, junto con una interfaz web completa que incluye subidas reanudables multiproceso (up2k), deduplicación de archivos, indexación multimedia, generación de miniaturas y mucho más.

Este repositorio proporciona la configuración Docker Compose lista para producción usando la imagen oficial `copyparty/ac` que incluye todas las dependencias opcionales comunes (FFmpeg, Pillow, paramiko, mutagen, etc.).

## ✨ Características principales

- **Múltiples protocolos en un solo servidor**: HTTP/HTTPS, WebDAV, SFTP, FTP/FTPS, TFTP y SMB/CIFS simultáneos
- **Subidas reanudables y aceleradas (up2k)**: Multiproceso con checksum por chunks, reanudación automática, deduplicación cliente-servidor y sin límite de tamaño
- **Deduplicación de archivos**: Detección por contenido con enlaces simbólicos, duros o reflinks (CoW) para ahorrar espacio
- **Indexación y búsqueda multimedia**: Escaneo de metadatos (ID3, claves, BPM), búsqueda por nombre, ruta, tamaño, fecha y etiquetas
- **Miniaturas y transcodificación**: Generación para imágenes, vídeo, audio y RAW; transcodificación de audio a la carta (Opus, MP3, AAC, FLAC, WAV)
- **Interfaz web completa**: Navegador con vista de cuadrícula, gestor de archivos, reproductor multimedia, visor/editor Markdown, feeds RSS/OPDS, códigos QR
- **Autenticación y permisos granulares**: Cuentas con Argon2, permisos por volumen, autenticación por IP (CIDR), proveedores externos (OAuth, LDAP, Authelia, authentik)
- **Despliegue sin dependencias obligatorias**: Archivo SFX incluye Jinja2 y pyftpdlib; resto de dependencias son opcionales
- **Multiplataforma**: Linux, Windows, macOS, Android (Termux), iOS (a-Shell), FreeBSD; arquitecturas x86_64, ARM, PPC64LE, s390x, RISC-V
- **Acceso remoto sencillo**: Túnel Cloudflare Quick Tunnel, Zeroconf (mDNS, SSDP), códigos QR

## 📋 Requisitos del sistema

- **Docker Engine** 20.10+ y **Docker Compose** v2+
- **Sistema operativo**: Linux (cualquier distribución moderna), Windows con WSL2, macOS
- **Arquitecturas soportadas**: amd64, arm64, arm/v7, ppc64le, s390x, riscv64
- **Recursos mínimos recomendados**:
  - CPU: 1 vCore
  - RAM: 512 MB (1 GB+ recomendado para indexación multimedia)
  - Disco: 1 GB para la imagen + espacio para datos
- **Puertos requeridos** (modo host network):
  - 3923 TCP: HTTP/HTTPS/WebDAV
  - 3921 TCP: FTP
  - 3922 TCP: SFTP
  - 3945 TCP: SMB/CIFS
  - 3969 UDP: TFTP
  - 3990 TCP: FTPS
  - 5353 UDP: mDNS
  - 1900 UDP: SSDP
  - 12000-12099 TCP: FTP pasivo

## 🐳 Instalación

### Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/copyparty-docker.git
cd copyparty-docker
```

### Configurar variables de entorno

```bash
cp .env.example .env
# Editar .env con tus rutas y credenciales
nano .env
```

### Archivo `.env.example`

```bash
# Rutas de datos en el host
DATA_PATH=/mnt/data
UPLOADS_PATH=/mnt/uploads
CONFIG_PATH=./config

# Usuario y contraseña admin (cambiar en producción)
ADMIN_USER=admin
ADMIN_PASS=cambiar_contraseña_segura

# Zona horaria
TZ=Europe/Madrid
```

### Docker Compose (`docker-compose.yml`)

```yaml
version: "3.8"

services:
  copyparty:
    image: copyparty/ac:latest
    container_name: copyparty
    restart: unless-stopped
    network_mode: host
    environment:
      - PRTY_CONFIG=/config/copyparty.conf
      - TZ=${TZ}
      - PUID=1000
      - PGID=1000
    volumes:
      - ${CONFIG_PATH}:/config
      - ${DATA_PATH}:/data:ro
      - ${UPLOADS_PATH}:/uploads
    # Puertos expuestos directamente por network_mode: host
    # 3923 HTTP/HTTPS, 3921 FTP, 3922 SFTP, 3945 SMB
    # 3969 TFTP, 3990 FTPS, 5353 UDP mDNS, 1900 UDP SSDP
    # 12000-12099 TCP FTP pasivo
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1:3923/"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

networks:
  default:
    name: copyparty-net
    external: false
```

### Iniciar el servicio

```bash
docker compose up -d
```

### Verificar logs

```bash
docker compose logs -f copyparty
```

## ⚙️ Configuración

1. **Crear archivo de configuración YAML** en `./config/copyparty.conf` (ver sección "Configuración avanzada" del post original para ejemplos completos)

2. **Definir cuentas y grupos** en la sección `[accounts]` y `[groups]`

3. **Configurar volúmenes** con rutas, permisos y flags por volumen:
   ```yaml
   [/]
   /data
   accs: r: *

   [/uploads]
   /uploads
   accs: w: *
   flags: e2ds: true sz: 1k-3m df: 4g
   ```

4. **Habilitar indexación y deduplicación** con flags globales:
   ```yaml
   [global]
   e2dsa: true
   e2ts: true
   dedup: true
   hardlinkonly: true
   re-maxage: 3600
   ```

5. **Configurar autenticación externa (IdP)** si se usa Authelia/authentik:
   ```yaml
   [global]
   idp-hm-usr: ^Tailscale-User-Login^usuario@dominio^usuario
   idp-login: /idp/login/?redir={dst}
   idp-logout: /idp/logout/
   auth-ord: idp,local
   ```

6. **Ajustar perfiles de seguridad** según exposición:
   - `-s` (básico): desactiva miniaturas, oculta subidas, bloquea rastreadores
   - `-ss` (alto): añade sin unpost, sin borrar/mover, deduplicación hardlink
   - `-sss` (máximo): añade sin WebDAV, logging a disco, escaneo symlinks

7. **Configurar reverse proxy** (nginx/Caddy/Traefik) con socket Unix para producción:
   ```bash
   # En copyparty.conf o línea de comandos
   -i unix:770:www:/dev/shm/party.sock --xff-hdr X-Forwarded-For --xff-src 127.0.0.1 --rproxy 1
   ```

8. **Habilitar métricas Prometheus** (requiere `--stats` y permiso admin):
   ```yaml
   [global]
   stats: true
   ```
   Endpoint: `http://host:3923/.cpr/metrics`

## 🚀 Primeros pasos

1. **Clonar y configurar** el repositorio siguiendo la sección de instalación
2. **Acceder a la interfaz web** en `http://IP_DEL_HOST:3923/`
3. **Iniciar sesión** con el usuario admin definido en `.env`
4. **Crear volúmenes adicionales** desde el panel de control web o editando `copyparty.conf`
5. **Probar protocolos**:
   - WebDAV: `http://IP:3923/` (montar en explorador de archivos)
   - SFTP: `sftp://usuario@IP:3922/`
   - FTP: `ftp://usuario@IP:3921/`
6. **Generar código QR** para acceso móvil: añadir `--qr` al comando o usar botón en UI
7. **Configurar túnel Cloudflare** para acceso remoto seguro (ver sección siguiente)
8. **Habilitar indexación multimedia** para miniaturas y búsqueda avanzada
9. **Configurar backups** de la carpeta `./config` y base de datos `up2k.db`

## 💡 Casos de uso

- **Servidor de archivos casero** para compartir documentos, fotos, vídeos y música en red local o Internet
- **Receptor de subidas masivas** (carpetas write-only) con enlaces secretos por archivo (filekeys) para recibir archivos de terceros
- **Servidor multimedia headless** con indexación ID3, reproducción en navegador con transcodificación, listas M3U8 y controles de sistema
- **Punto de montaje WebDAV/SFTP/FTP** para respaldos automatizados (rclone, rsync, scripts) con deduplicación automática
- **Distribución de firmware/imágenes** a dispositivos embebidos vía TFTP o HTTP sin límite de tamaño
- **Sincronización unidireccional** de carpetas (client-to-server o server-to-client) con `u2c.py` o rclone
- **Compartición temporal** de archivos/carpetas con enlaces expirables y protección por contraseña
- **Servidor portable** en USB, Android, iOS, Raspberry Pi, NAS, contenedores o VMs sin instalación compleja
- **Interfaz web unificada** para explorar, buscar, renombrar en lote, previsualizar Markdown, ver logs y gestionar permisos

## 🔒 Acceso remoto seguro

### Túnel Cloudflare Quick Tunnel (temporal)

```bash
# En el host o contenedor con cloudflared instalado
cloudflared tunnel --url http://127.0.0.1:3923
# Genera URL https://xxxx.trycloudflare.com temporal
```

### Túnel Cloudflare permanente (recomendado)

1. Crear túnel en [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com/)
2. Configurar hostname público apuntando a `http://copyparty:3923`
3. Añadir en `copyparty.conf`:
   ```yaml
   [global]
   xff-hdr: cf-connecting-ip
   xff-src: 172.16.0.0/12
   rproxy: 1
   ```

### Autenticación externa (Authelia/authentik)

Ver ejemplo completo en `docs/examples/docker/idp-authelia-traefik` del repo oficial. Configuración básica:

```yaml
[global]
idp-hm-usr: ^Remote-User^(.+)@dominio\.com^\1
idp-login: /idp/login/?redir={dst}
idp-logout: /idp/logout/
auth-ord: idp,local
```

### Seguridad adicional

- Usar **perfil `-ss` o `-sss`** para exposición pública
- Configurar **fail2ban** o **crowdsec** para proteger puertos expuestos
- Limitar acceso por **CIDR** con `--ip-allow` / `--ip-deny`
- Usar **contraseñas Argon2** (requiere `argon2-cffi`)

## 🛠️ Gestión y mantenimiento

### Actualización del servidor

```bash
# Docker (recomendado)
docker compose pull
docker compose up -d

# SFX standalone
wget -O copyparty-sfx.py https://github.com/9001/copyparty/releases/latest/download/copyparty-sfx.py
systemctl restart copyparty

# Pip
python3 -m pip install --user -U copyparty
```

### Backup de configuración y base de datos

```bash
# Configuración
tar -czf copyparty-config-$(date +%F).tar.gz ./config

# Base de datos up2k (subidas reanudables)
cp ./config/up2k.db ./backups/up2k-$(date +%F).db
```

### Limpieza de deduplicación y escaneo

```bash
# Forzar re-escaneo completo
docker compose exec copyparty copyparty --re-scan -c /config/copyparty.conf

# Ver estadísticas de deduplicación
docker compose exec copyparty copyparty --dedup-stats -c /config/copyparty.conf
```

### Monitoreo

- **Healthcheck** integrado en Docker Compose
- **Métricas Prometheus** en `http://host:3923/.cpr/metrics` (requiere `--stats`)
- **Logs**: `docker compose logs -f copyparty`
- **Panel de control web**: `http://host:3923/.cpr/` (requiere permiso admin)

### Solución de problemas comunes

| Problema | Solución |
|----------|----------|
| Permisos en volúmenes | Ajustar `PUID`/`PGID` en docker-compose.yml |
| Miniaturas no generan | Verificar FFmpeg/Pillow en logs; imagen `ac` los incluye |
| SFTP no conecta | Verificar puerto 3922 y clave/contraseña (`--sftp-key`, `--sftp-pw`) |
| WebDAV no monta | Usar usuario/contraseña o contraseña en campo usuario |
| IPs incorrectas tras proxy | Configurar `--xff-hdr`, `--xff-src`, `--rproxy` |

## 📝 Licencia

Este proyecto utiliza la imagen oficial de **copyparty** licenciada bajo **GPL-3.0-or-later**.

- Código fuente: https://github.com/9001/copyparty
- Licencia: https://github.com/9001/copyparty/blob/hovudstraum/LICENSE
- Imagen Docker: https://hub.docker.com/r/copyparty/ac

---

> 📖 **Artículo original**: [copyparty: Servidor de archivos portátil multiprotocolo](https://genbyte.blogspot.com/2026/11/copyparty-servidor-de-archivos-portatil.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> 🐛 **Issues y contribuciones**: [Repositorio oficial copyparty](https://github.com/9001/copyparty)