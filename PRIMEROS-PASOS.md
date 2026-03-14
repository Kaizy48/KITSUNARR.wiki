# Primeros Pasos 🚀

Bienvenido a la guía de inicio de **Kitsunarr**. En esta sección aprenderás cómo poner en marcha el sistema, realizar la configuración básica de seguridad y vincular la aplicación con Sonarr/Radarr.

---

## 📦 Instalación (Docker)

Kitsunarr está diseñado para ejecutarse de forma sencilla mediante contenedores. Asegúrate de tener Docker instalado en tu sistema antes de comenzar.

#### 1. Preparar el archivo `.env`
Copia el contenido de `.env.example` a un nuevo archivo llamado `.env` y ajusta tus valores:

```env
# Puerto en el que accederás desde tu navegador
KITSUNARR_PORT=4080

# Ruta donde se guardará la base de datos
KITSUNARR_CONFIG=./data

# Zona horaria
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
      - TZ=${TZ}
    volumes:
      - ${KITSUNARR_CONFIG}:/app/data
```

---

## 🧪 Agregar Indexadores
Una vez que el contenedor esté funcionando, accede a la interfaz web en `http://tu-ip:4080`. Luego deberemos pulsar el botón de "Añadir Indexador", seleccionamos el que queramos y utilizamos el método para autenticarnos que queramos (altamente recomendado usar la cookie).

<img width="1275" height="656" alt="image" src="https://github.com/user-attachments/assets/302ea6bb-212a-4278-81a2-224357fcb452" />
<img width="677" height="323" alt="image" src="https://github.com/user-attachments/assets/4903e0e8-91e2-4481-a1ee-1093e3f2400e" />

Para obtener nuestra cookie deberemos usar las funciones de nuestro navegador presionando F12 cuando nos encontremos en la web del tracker logueados. Nos dirigimos a la pestaña de red y refrescamos, entonces en alguno de los campos deberia aparecer nuestra cookie.
Alternativamente te puedes descargar extensiones para visualizarla pero si no te funciona el método de antes recomiendo que busques como obtenerla en tu navegador.

## 🔗 Vinculación con Sonarr / Radarr

Una vez hemos configurado nuestro primer indexador ahora debemos decirle a Sonarr o Radarr donde lo puede encontrar para que realice las búsquedas.
Para añadir Kitsunarr como indexador sigue estos pasos:

1. Ve a **Ajustes > Indexadores** en Sonarr/Radarr.
2. Añade un nuevo indexador de tipo **Torznab**.
3. Configura los siguientes campos:
   * **NOMBRE**: `Kitsunarr`.
   * **HABILITAR**: `Habilitar RSS` `Habilitar Búsqueda Automática` `Habilitar Búsqueda Interactiva`.
   * **URL**: `http://TU_IP:4080`.
   * **Clave API**: La clave que tienes en la pestaña config.
   * **Categories**: Kitsunarr soporta categorías de TV y Anime (5000, 5070) por lo que las marcamos en `Categorías` y `Categorías de Anime`.
El resto de campos deberias conocer que estas haciendo si los cambias (abajo ejemplo)
<img width="650" height="944" alt="image" src="https://github.com/user-attachments/assets/30303c95-036f-42f1-bf21-cebd8c7be23b" />

---

¡Enhorabuena! Acabas de completar lo básico para utilizar Kitsunarr

---

## ➡️ Siguientes pasos

* [[IA (INTELIGENCIA ARTIFICIAL)]]: Pon en marcha el motor de normalización de títulos.
* [[METADATOS]]: Vincula TheTVDB para el enriquecimiento visual y de metadatos de las fichas.