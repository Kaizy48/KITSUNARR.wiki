# Primeros Pasos 🚀

En esta guía pondrás en marcha Kitsunarr, crearás el usuario administrador, añadirás el indexador y lo conectarás con Sonarr.

---

## 📦 Instalación (Docker)

Necesitas Docker y Docker Compose.

#### 1. Preparar el archivo `.env`
Copia `.env.example` como `.env` y ajusta tus valores:

```env
# Puerto en el que accederás desde tu navegador
KITSUNARR_PORT=4080

# Carpeta persistente para la base de datos, logs, imágenes y la llave maestra
KITSUNARR_CONFIG=./data

# Zona horaria (se usa para interpretar las fechas del tracker)
TZ=Europe/Madrid
```

#### 2. Preparar el archivo `docker-compose.yml`
```yaml
services:
  kitsunarr:
    image: ghcr.io/kaizy48/kitsunarr:latest
    container_name: kitsunarr
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "${KITSUNARR_PORT}:4080"
    environment:
      - KITSUNARR_DATA_DIR=/app/data
      - KITSUNARR_SECRETS_DIR=/app/secrets
      - TZ=${TZ}
    volumes:
      - ${KITSUNARR_CONFIG}:/app/data
      - ${KITSUNARR_CONFIG}:/app/secrets
```

* Puedes usar dos carpetas distintas para `/app/data` y `/app/secrets`. Haz siempre la copia de seguridad de **las dos a la vez**: sin la llave maestra no se pueden descifrar las credenciales guardadas.
* Etiquetas: `latest` (estable), `develop` (en desarrollo) o una versión concreta como `0.6.0`.
* Si Sonarr está en el mismo `docker-compose`, ponlos en la misma red para que Sonarr pueda llegar a `http://kitsunarr:4080`.

#### 3. Arrancar
```sh
docker compose config --quiet
docker compose up -d
```

---

## 🔐 Usuario administrador

Abre `http://TU_IP:4080`. La primera vez verás el asistente de instalación: Kitsunarr genera la llave maestra de cifrado y te pide un usuario y una contraseña para proteger la WebUI.

<!-- Captura pendiente: pantalla de instalación 0.6.0 -->

---

## 🧪 Agregar el indexador

1. Ve a **Indexadores** en el menú lateral y pulsa **Añadir Indexador**.
2. Selecciona **Union Fansub**.
3. Elige el método de autenticación. Recomendado: **Auto-Login** con tu usuario y contraseña del tracker. Kitsunarr obtendrá la cookie y la mantendrá viva.
4. Pulsa **Guardar y Probar**.

<img width="1275" height="656" alt="image" src="https://github.com/user-attachments/assets/302ea6bb-212a-4278-81a2-224357fcb452" />
<img width="677" height="323" alt="image" src="https://github.com/user-attachments/assets/4903e0e8-91e2-4481-a1ee-1093e3f2400e" />

### Alternativa: usar la cookie del navegador
1. Ve a `torrent.unionfansub.com` y asegúrate de haber iniciado sesión.
2. Abre las herramientas de desarrollador (F12) → pestaña **Network**.
3. Recarga la página con F5.
4. Selecciona la petición `browse.php` y copia el valor de la cabecera `Cookie`.
5. Comprueba que tiene el formato `mybb[lastvisit]=xxxxxxxxxx; mybb[lastactive]=xxxxxxxxxx; loginattempts=X; mybbuser=xxxxxxxx...`

<img width="1174" height="107" alt="wiki_1" src="https://github.com/user-attachments/assets/81861e08-e807-4674-a308-73f70350c939" />

> Kitsunarr deja 0,75 s entre peticiones al tracker y descarta resultados en el listado antes de abrir fichas. Aun así, una búsqueda de anime con muchos alias puede recorrer muchas páginas y tardar varios minutos.

---

## 🔗 Conectar con Sonarr

La forma recomendada es que Kitsunarr registre el indexador en Sonarr por ti. Los pasos están en [[SONARR]].

Resumen:
1. **Configuración › Sonarr:** URL de Sonarr, clave API de Sonarr y **URL interna de Kitsunarr**.
2. **Probar conexión** → **Guardar cambios** → **Registrar indexador**.
3. En Sonarr, prueba primero con la **búsqueda interactiva** de una serie que ya tengas en la biblioteca.

---

## ✅ Comprobar que todo funciona

* El triángulo de la cabecera debe quedar en **verde** o naranja. Sonarr y el indexador son requisitos críticos; qBittorrent e IA son opcionales.
* En **Búsqueda Tracker** puedes buscar un nombre y ver las fichas tal como las publica Kitsunarr.
* En **Logs y Eventos** puedes filtrar por el GUID de una ficha (`UNF-xxxxx`) para seguir su identificación.

---

## ➡️ Siguientes pasos

* [[SONARR]]: registro del indexador, títulos publicados y Custom Formats.
* [[BIBLIOTECA Y FICHAS]]: cómo revisar y corregir las fichas.
* [[IA (INTELIGENCIA ARTIFICIAL)]]: activar la IA opcional.
