# Sonarr 📺

En la 0.6.0, **Sonarr es la autoridad** de Kitsunarr: decide qué series existen, cómo se llaman, qué alias tienen y cómo se numeran sus temporadas y episodios. Kitsunarr solo vincula automáticamente una ficha con una serie que ya está en tu biblioteca de Sonarr.

Compatible con Sonarr v3 y v4.

---

## ⚙️ 1. Configurar la conexión

Ve a **Configuración › Sonarr** y rellena:

| Campo | Qué poner |
| --- | --- |
| **URL interna de KITSUNARR** (bloque General) | La dirección con la que **Sonarr** llega a Kitsunarr, con puerto y subruta si usas proxy. Ejemplo en Docker: `http://kitsunarr:4080`. |
| **URL de Sonarr** | Por ejemplo `http://sonarr:8989`. |
| **Clave API de Sonarr** | En Sonarr: *Settings › General › API Key*. Si cambias de instancia, introduce la clave de esa instancia. |

Después:
1. Pulsa **Probar conexión**. Usa los valores del formulario sin guardarlos.
2. Pulsa **Guardar cambios**. Solo se guardan los bloques que has modificado.
3. Pulsa **Registrar indexador**. Necesita la URL interna y la conexión ya guardadas.

<!-- Captura pendiente: bloque Sonarr de Configuración 0.6.0 -->

> Si cambias la URL o la clave de Sonarr por otra instancia, Kitsunarr retira los vínculos confirmados con la anterior y vuelve a identificar las fichas con la nueva.

---

## 🔗 2. Qué crea «Registrar indexador»

Kitsunarr crea o actualiza en Sonarr un indexador Torznab llamado **KITSUNARR** con:

* URL: tu URL interna, ruta API `/api` y la clave API de Kitsunarr.
* Categorías `5000, 5030, 5040, 5070` y categoría de anime `5070`.
* RSS, búsqueda automática y búsqueda interactiva activadas, prioridad 25.

> **Versión beta:** revisa en Sonarr si quieres dejar activos RSS y la búsqueda automática. Lo más prudente es empezar solo con la interactiva y contrastar los resultados.

Si regeneras la clave API de Kitsunarr (**Configuración › General › Regenerar**), vuelve a pulsar **Registrar indexador** para actualizarla en Sonarr.

### Alta manual (alternativa)
En Sonarr: *Settings › Indexers › + › Torznab*.
* **URL:** `http://TU_IP:4080` · **API Path:** `/api` · **API Key:** la clave de Configuración › General.
* **Categories:** `5000, 5070` (y opcionalmente `5030, 5040`). **Anime Categories:** `5070`.

<img width="650" height="944" alt="image" src="https://github.com/user-attachments/assets/30303c95-036f-42f1-bf21-cebd8c7be23b" />

Al pulsar *Test*, Kitsunarr responde con resultados reales del tracker pero **no guarda nada** en su biblioteca.

---

## 🔎 3. Qué pasa cuando Sonarr busca

1. Sonarr pide una serie por TVDB ID o por texto.
2. Kitsunarr busca en el tracker por el nombre y **todos los alias** que Sonarr conoce de esa serie. Una búsqueda interactiva por texto se respeta tal cual.
3. Cada ficha nueva se guarda y se identifica en segundo plano.
4. Sonarr recibe respuesta en unos 90 s como máximo. Si el tracker tenía muchas páginas, la búsqueda sigue y la **siguiente consulta** encontrará más fichas ya identificadas.

---

## 🏷️ 4. Cómo leer los títulos publicados

| Estado de la ficha | Título que recibe Sonarr |
| --- | --- |
| Sin identificar | `[Union Fansub \| Fansub] Alias del tracker [HEVC] [Audio: Japonés] [Subs: SUBESPCAST] [MKV]` |
| Serie confirmada | `[Union Fansub \| Fansub] Nombre oficial [tvdb-355966] [HEVC] ...` |
| Serie y temporada | `[Union Fansub \| Fansub] Nombre oficial [tvdb-355966] [S02] [HEVC] ...` |

* `[S00]` son especiales. Sin temporada acreditada no se añade ningún `[Snn]`.
* Una secuela del tracker no se convierte automáticamente en la temporada siguiente.
* Un pack parcial (por ejemplo, la segunda mitad de una temporada) puede quedar sin `[Snn]` aunque la serie sea correcta.

---

## 🎯 5. Custom Formats para subtítulos

El bloque `[Subs: ...]` usa marcadores que puedes puntuar en Sonarr:

| Subtítulo | Marcador |
| --- | --- |
| Español castellano | `SUBESPCAST` |
| Español latino | `SUBESPLAT` |
| Español sin variante | `SUBESP` |
| Inglés | `SUBENG` |
| Catalán | `SUBCAT` |
| Francés | `SUBFRA` |
| Alemán | `SUBDEU` |
| Italiano | `SUBITA` |
| Portugués | `SUBPOR` |
| Ruso | `SUBRUS` |
| Japonés | `SUBJPN` |

Para priorizar subtítulos en castellano: *Settings › Custom Formats › +*, condición **Release Title** con esta expresión, y asigna puntuación en tu perfil de calidad.

```regex
\[\s*Subs\s*:[^\]]*\bSUBESPCAST\b[^\]]*\]
```

Cambia `SUBESPCAST` por el marcador del idioma que quieras.

---

## 🆘 6. Si Sonarr rechaza una release

| Motivo en Sonarr | Qué suele significar |
| --- | --- |
| `Unknown Series` | La ficha aún no está identificada o la serie no está en tu biblioteca. |
| `Unable to parse release` | La ficha no tiene temporada acreditada o Sonarr confunde una cifra del nombre con un episodio. |
| `Episode wasn't requested` | Es un pack de otra temporada. |
| Tamaño o calidad | Depende de tu perfil de calidad, no de Kitsunarr. |

Si crees que es un error, abre una [issue](https://github.com/Kaizy48/KITSUNARR/issues) con la versión, el GUID (`UNF-xxxxx`), la temporada buscada, el título publicado y el motivo de rechazo.

---

## ➡️ Siguientes pasos
* [[METADATOS]]: biblioteca de series y alta en Sonarr desde Kitsunarr.
* [[BIBLIOTECA Y FICHAS]]: revisar y corregir fichas.
