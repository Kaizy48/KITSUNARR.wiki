# IA (Inteligencia Artificial) 🧠

La IA es **opcional**. Sin ella, Kitsunarr identifica las fichas con un comparador determinista sobre tu biblioteca de Sonarr, que es el modo recomendado para empezar.

Cuando la activas, la IA recibe el título y la sinopsis del tracker junto con una **lista cerrada de candidatos de Sonarr**, y solo puede elegir uno de ellos o responder que ninguno encaja. Después, Kitsunarr confirma la elección en Sonarr igual que sin IA. La IA no decide la temporada ni puede inventar un TVDB ID.

---

## ⚙️ 1. Configuración

Ve a **Configuración › IA**:

| Opción | Efecto |
| --- | --- |
| **Habilitar IA** | Permite usar la IA en acciones manuales (laboratorio, Lote IA, Limpiar con IA). Se aplica al guardar. |
| **Procesamiento automático** | Permite que el worker use la IA en segundo plano. Requiere IA habilitada. |
| **Proveedor** | Google Gemini, OpenAI u Ollama (local). |
| **Modelo** | Nombre del modelo. En Ollama debe estar ya instalado; Kitsunarr no lo descarga. |
| **Clave API del proveedor** | Para Gemini u OpenAI. |
| **URL de Ollama** | Por ejemplo `http://ollama:11434`. |
| **Perfil orientativo** | Propone límites para el modelo. No garantiza cuota ni disponibilidad. |

<!-- Captura pendiente: bloque IA de Configuración 0.6.0 -->

---

## 🚦 2. Límites y consumo

Los límites se aplican a **todos los proveedores, también a Ollama**, y se comprueban antes de enviar cada petición:

* **Peticiones por minuto (RPM)**, en ventanas de 60 segundos.
* **Tokens estimados por minuto (TPM)**. Es una estimación local, no la factura del proveedor.
* **Peticiones por día (RPD)**, que se renuevan a las 00:00 UTC.

`0` desactiva cada límite. Si usas Ollama sin restricciones, guarda `0` en los tres.

* Una petición bloqueada por cuota no llega al proveedor.
* Una petición enviada que falla también cuenta.
* **Actualizar consumo** solo lee el estado local. **Reiniciar contadores** pone a cero el consumo sin cambiar los límites.

---

## 🧪 3. Laboratorio IA

En el menú lateral, **IA y automatización**:

* **Diagnóstico (Ping):** prueba la conexión con el proveedor y el modelo. En Gemini y OpenAI consulta el modelo sin generar texto; en Ollama hace una inferencia real y consume cuota.
* **Simulador de normalización:** elige una ficha de tu caché y pulsa **Procesar Ficha** para ver qué elegiría la IA. **No guarda nada**, aunque sí consume cuota.

<!-- Captura pendiente: Laboratorio IA 0.6.0 -->

---

## ✍️ 4. Instrucciones personalizadas

**Editar prompt personalizado** te permite añadir preferencias (idioma, estilo del título…).

* El texto se envía como **preferencias**, junto con las reglas internas, que no se pueden sustituir.
* Las variables `{title}`, `{description}` y `{tvdb_candidates}` **no se reemplazan**: el título, la sinopsis y los candidatos ya se envían siempre al modelo.
* Máximo 4.000 caracteres. Dejar el campo vacío vuelve al comportamiento por defecto.
* La respuesta del modelo debe ser JSON con `tvdb_id` (un candidato o `null`) y `translated_title`. Si el modelo devuelve otro ID o un formato distinto, la respuesta se descarta.

---

## ➡️ Siguientes pasos
* [[BIBLIOTECA Y FICHAS]]: usa **Lote IA** para reprocesar fichas concretas.
