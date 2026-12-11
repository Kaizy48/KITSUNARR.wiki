# Actualizar a 0.6.0 ⬆️

La 0.6.0 cambia el esquema de la base de datos y **requiere una instalación limpia**. Kitsunarr no migra la base de la 0.5.0 ni la borra por su cuenta: si arrancas la 0.6.0 sobre una base antigua, puede fallar.

---

## ⚠️ Antes de empezar

* La configuración y las credenciales **no se trasladan**: tendrás que introducir de nuevo usuario, indexador, Sonarr, qBittorrent e IA.
* Las exportaciones de la 0.5.0 **no se pueden importar** en la 0.6.0. Las fichas se recuperan haciendo nuevas búsquedas desde Sonarr o desde **Búsqueda Tracker**.
* Ya no se usa la clave de TheTVDB: los metadatos llegan a través de Sonarr.

---

## 🔧 Pasos

1. **Detén** el contenedor: `docker compose down`.
2. **Haz una copia** de la carpeta de datos y secretos (base `.db` junto con sus ficheros `-wal` y `-shm`, logs y `secrets.xml`). Anota la etiqueta de imagen que usabas.
3. **Prepara una carpeta vacía** para la 0.6.0 y apunta `KITSUNARR_CONFIG` a ella en tu `.env`.
4. **Actualiza la imagen**: `docker compose pull && docker compose up -d`.
5. **Configura de nuevo** siguiendo [[PRIMEROS PASOS]]: usuario, indexador y Sonarr con la **URL interna**.
6. **Registra el indexador** desde Configuración › Sonarr para actualizarlo en Sonarr.
7. Opcional: qBittorrent, IA (revisa los límites; `0` los desactiva) y modo de imágenes.

---

## ↩️ Volver a la 0.5.0

Restaura la imagen anterior **junto con** la carpeta de datos y secretos que copiaste en el paso 2. No abras la base de la 0.6.0 con una versión anterior.

---

## ➡️ Siguientes pasos
* [[SONARR]]: novedades en cómo se publican los títulos.
* [[METADATOS]]: la biblioteca TVDB ahora se alimenta de Sonarr.
