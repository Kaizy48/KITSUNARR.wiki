# Biblioteca y Fichas 📚

Cada release del tracker se guarda como una **ficha** con su GUID (`UNF-xxxxx`). Esta página explica cómo encontrarlas, revisarlas y corregirlas.

---

## 🗃️ 1. Biblioteca Fichas Torrent

En el menú lateral, **Biblioteca Fichas Torrent**:

* Galería de pósteres con 25 tarjetas por página. Las fichas vinculadas a una misma serie se agrupan en una tarjeta.
* Filtros desplegables por nombre, alias y etiquetas técnicas (resolución, códec, audio, subtítulos, freeleech…).
* Al abrir una serie agrupada verás su **estantería** con las fichas ordenadas por temporada: regulares, especiales (S00) y sin temporada identificada.

Botones de la barra superior:

| Botón | Para qué sirve |
| --- | --- |
| **Importar / Exportar** | Catálogo portable en JSON (ver sección 5). |
| **Rehidratar** | Volver a consultar el tracker para refrescar fichas (sección 4). |
| **Borrar** | Eliminar series o fichas. Antes muestra cuántas fichas se borrarán. |
| **Lote IA** | Enviar hasta 5 fichas pendientes a la IA o reprocesarlas. |

---

## 🔎 2. Búsqueda en el tracker

**Búsqueda Tracker** lanza una búsqueda interactiva con el texto que escribas, tal cual. Las fichas nuevas se guardan y se identifican mientras ves los resultados. Si vuelves atrás, la búsqueda se restaura con los datos actuales de cada ficha.

---

## 🧾 3. La ficha del torrent

La ficha muestra:

* **Título recibido del tracker**, **nombre canónico de Sonarr** y **título publicado en Torznab** (el que recibe Sonarr).
* Tamaño real, temporada, semillas y pares del tracker, freeleech e identidad Sonarr (TVDB ID).
* Descripción, ficha técnica de vídeo, audio y subtítulos, capturas del uploader y lista de archivos.
* Datos del tracker: categoría, uploader, fechas de publicación, primera detección y último raspado.

Acciones:
* **Mandar al cliente:** envía el `.torrent` a qBittorrent. A partir de ahí verás progreso, velocidades, ratio y estado.
* **Descargar .torrent:** descarga el archivo original a través de Kitsunarr.
* **Limpiar con IA:** reprocesa la ficha con la IA si está habilitada.
* **Editar:** abre el modo edición.

### Modo edición
* Vincular la ficha a una serie acreditada por Sonarr (**Consultar candidatos en Sonarr**).
* Corregir título y temporada, etiquetas y sinopsis. **Usar valor del tracker** devuelve cada campo a su origen.
* Renombrado de archivos para packs con varios vídeos.
* **Volver al modo automático** devuelve la identidad o el título y la temporada al worker.

Las decisiones manuales quedan protegidas: ni la identificación automática ni la rehidratación las sobrescriben.

---

## 🔄 4. Rehidratación

Vuelve a consultar el tracker para actualizar los datos remotos (tamaño, semillas, descripción, archivos…).

* **Ámbito:** fichas marcadas o toda la caché.
* **Actualización:** solo fichas antiguas (recomendado, con antigüedad mínima en días) o rehidratación completa.
* Puedes cerrar la ventana y volver; **Detener proceso** conserva lo ya actualizado. Una ejecución posterior empieza de cero.

Las decisiones manuales y los datos de Sonarr, IA y qBittorrent no forman parte de la rehidratación.

---

## 💾 5. Exportar e importar

**Exportar** genera un catálogo portable JSON (máximo 16 MiB) con fichas, series, temporadas, episodios y relaciones. No incluye configuración, credenciales, imágenes ni telemetría de qBittorrent. Revisa el texto libre antes de compartir el archivo.

**Importar**:
1. Comprueba que Sonarr y el indexador están configurados. Si la IA está habilitada, también debe estar bien configurada.
2. Restaura las fichas. Si una ya existe, se conserva la que tenga el raspado más reciente.
3. Rehidrata y vuelve a revisar **todas** las fichas importadas con Sonarr. Las identidades importadas no cuentan como confirmadas hasta esa revisión.

Puedes cerrar la ventana; el estado se recupera desde **Estado importación**. La importación solo está completa cuando termina la revisión.

> Las exportaciones de la 0.5.0 no se pueden importar en la 0.6.0. Ver [[ACTUALIZAR A 0.6.0]].

---

## 🧲 6. qBittorrent (opcional)

En **Configuración › qBittorrent**: URL de la WebUI, usuario y contraseña. **Probar conexión** comprueba el login y la versión sin enviar nada.

* Compatible con qBittorrent 4.x y 5.x.
* El torrent se añade con la carpeta y categoría por defecto de qBittorrent.
* La telemetría se empareja por info hash. Un fallo de red no borra los últimos datos conocidos.

---

## 🔔 7. Notificaciones y eventos

* El **triángulo** de la cabecera abre el panel de avisos y pruebas de conexión. Rojo indica un requisito crítico sin cumplir (Sonarr o indexador).
* **Logs y Eventos** muestra la actividad por severidad y componente. Puedes buscar por GUID y exportar el log con credenciales e IPs conocidas censuradas. Revisa el texto antes de compartirlo en una issue.

---

## ➡️ Siguientes pasos
* [[IA (INTELIGENCIA ARTIFICIAL)]]
* [[SONARR]]
