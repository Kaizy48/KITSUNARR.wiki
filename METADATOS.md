# Metadatos 🗂️

Desde la 0.6.0, los metadatos de TheTVDB (nombres, alias, sinopsis, estado, temporadas, episodios y pósteres) llegan **a través de Sonarr**. No necesitas ni puedes introducir una clave de TheTVDB.

---

## 🔑 1. De dónde salen los datos

* **Sonarr** es la fuente de identidad y numeración. Kitsunarr lee su biblioteca mediante la API v3.
* El **TVDB ID** y la atribución de TheTVDB se mantienen porque Sonarr usa TheTVDB como origen.
* El **tracker** aporta el contenido de cada release: título original, fansub, descripción, archivos y capturas.

La identificación automática **solo vincula series que ya están en tu biblioteca de Sonarr**. Si una serie no está en Sonarr, sus fichas aparecerán sin TVDB hasta que la añadas.

---

## 📚 2. Biblioteca de metadatos TVDB

En el menú lateral, **Biblioteca de metadatos TVDB** muestra las series de Sonarr que tienen al menos una ficha torrent vinculada.

* Galería de pósteres con 25 series por página y punto de estado: verde en emisión, rojo finalizada y gris desconocido.
* Filtro por nombre o alias.
* **Actualizar fichas guardadas** refresca los datos de las series ya guardadas, sin añadir nuevas.

Al pulsar una serie se abre su página propia:
* A la izquierda, el arte de la serie.
* En el centro, sinopsis, estado, métricas, alias e identificadores.
* A la derecha, las temporadas en un desplegable y sus episodios paginados de 25 en 25.
* Las fichas torrent vinculadas.

<!-- Captura pendiente: página de serie /library/{tvdb_id} -->

---

## 🔍 3. Búsqueda de metadatos y alta en Sonarr

En **Búsqueda de metadatos de anime** puedes buscar cualquier serie, aunque no esté en tu biblioteca.

* Buscar y previsualizar **no guarda nada**.
* Desde la vista previa puedes **guardar la serie solo en Kitsunarr** o **añadirla también a Sonarr** si aún no está.
* El alta en Sonarr abre un formulario con directorio raíz, perfil de calidad, perfil de idioma (Sonarr v3), monitorización, tipo de serie (Anime, Estándar o Diaria), carpetas por temporada, etiquetas y las dos búsquedas iniciales, desmarcadas por defecto.
* Si la serie ya existe en Sonarr, Kitsunarr no la modifica.

Una serie guardada solo en Kitsunarr muestra sus episodios como no disponibles hasta que esté en Sonarr.

<!-- Captura pendiente: formulario «Añadir serie a Sonarr» -->

---

## 🖼️ 4. Imágenes

En **Configuración › Imágenes** eliges cómo se obtienen los pósteres y capturas:

| Modo | Comportamiento |
| --- | --- |
| Peticiones bajo demanda | No guarda imágenes. Cada vista las pide a través del proxy. |
| Caché temporal (recomendado) | Hasta 32 MiB en memoria durante 5 minutos. |
| Descarga local | Hasta 256 MiB en disco, renovadas cada 24 horas. |

Prioridad del póster: **Sonarr → tracker → logo de Kitsunarr**. Cambiar de modo no borra archivos descargados antes.

---

## ➡️ Siguientes pasos
* [[BIBLIOTECA Y FICHAS]]: cómo se ven y se corrigen las fichas vinculadas.
* [[SONARR]]: cómo se publican los títulos con el TVDB ID.
