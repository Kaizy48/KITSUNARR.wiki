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
Una vez que el contenedor esté funcionando, accede a la interfaz web en `http://tu-ip:4080`. Luego deberemos pulsar el botón de "Añadir Indexador", seleccionamos Union Fansub y utilizamos el método para autenticarnos que queramos (altamente recomendado usar la cookie).

<img width="1275" height="656" alt="image" src="https://github.com/user-attachments/assets/302ea6bb-212a-4278-81a2-224357fcb452" />
<img width="677" height="323" alt="image" src="https://github.com/user-attachments/assets/4903e0e8-91e2-4481-a1ee-1093e3f2400e" />

1. Ve a `torrent.unionfansub.com` y asegúrate de estar logueado en tu navegador.
2. Abre las herramientas de desarrollador (F12) -> Pestaña **Network** .
3. Refresca la pagina con F5 y verás que aparecen muchos datos.
4. En el dato browse.php tienes la cookie.
5. Revisa que el formato es mybb[lastvisit]=xxxxxxxxxx; mybb[lastactive]=xxxxxxxxxx; loginattempts=X; mybbuser=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

**Nota:**
Si te aparece el mensaje *"Error: No se pudo conectar al tracker: Revisa tu cookie"*, suele deberse a:
- La cookie ha expirado (prueba a refrescar la página del tracker y obtener una nueva).
- Se han incluido espacios o caracteres extra al pegar.
- El campo "Auto-Login" todavía no es funcional para el login inicial, por lo que la cookie es el único puente válido ahora mismo.
<img width="1174" height="107" alt="wiki_1" src="https://github.com/user-attachments/assets/81861e08-e807-4674-a308-73f70350c939" />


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