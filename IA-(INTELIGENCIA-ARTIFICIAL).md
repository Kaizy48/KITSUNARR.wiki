# IA (Inteligencia Artificial) 🧠

Kitsunarr utiliza modelos de lenguaje de última generación para normalizar los títulos de los torrents, extrayendo temporadas, episodios y resoluciones de forma precisa, eliminando el "ruido" de los nombres de archivo.

---

## ⚙️ 1. Configuración Inicial

Para activar el motor de IA, dirígete a la pestaña **Configuración** y busca el panel **"Conexión del Motor LLM"**.

### Proveedores Soportados
* **Google Gemini (Recomendado):** Rápido y eficiente. Requiere una API Key de Google AI Studio.
* **OpenAI:** Compatible con modelos GPT-4 y GPT-3.5.
* **Ollama (Local):** Ideal si prefieres privacidad total y tienes hardware propio. Debes introducir la URL de tu instancia (ej: `http://192.168.1.10:11434`).

> 💡 **Tip:** Asegúrate de pulsar el botón **"Guardar Configuración"** tras introducir tus credenciales. Algunos cambios pueden requerir un reinicio del sistema para inicializar el cliente de IA.

---

## 🧪 2. El Laboratorio de IA

El **Laboratorio de IA** es el centro de pruebas donde puedes validar que todo funciona correctamente antes de dejar que el sistema procese torrents reales.

### Diagnóstico: Realizar un Ping
Dentro del Laboratorio, ve a la pestaña de **Diagnóstico**. Aquí puedes probar la conexión directa con tu proveedor:
1. Haz clic en **"Ejecutar Ping de IA"**.
2. Verás una terminal en tiempo real que te indicará:
    * El modelo que se está utilizando.
    * El tiempo de respuesta (latencia) en milisegundos.
    * Un mensaje de confirmación del proveedor.

Si la terminal muestra un error, revisa tu API Key o la conexión de red del contenedor.

---

## 🔬 3. Simulador de Normalización

¿Quieres saber cómo interpretará la IA un título específico? Utiliza el simulador:
1. Dirigete a configuración y activa el **"Motor General de IA"** o de otra forma no puedes realizar peticiones.
2. Dirigete a "LABORATORIO Y DIAGNÓSTICO IA" y selecciona una de tus fichas en cache.
3. Pulsa **"Procesar Ficha"**.
4. La IA devolverá un objeto JSON con los datos extraídos. Si el resultado no es el esperado, puedes ajustar las instrucciones con la opción de configuración **Editar Prompt Custom**. ¡Altamente recomendado investigar como realizar las peticiones a la IA!
<img width="1853" height="1297" alt="image" src="https://github.com/user-attachments/assets/fc14177b-478f-4062-b755-187cea37af49" />


---

## ✍️ 4. Editor de Prompt Maestro

Kitsunarr te permite ser el "director" de la IA. 
* Puedes añadir instrucciones personalizadas para que la IA priorice ciertos idiomas o ignore etiquetas específicas.
* **Variables soportadas:** Puedes usar `{title}`, `{description}` y `{tvdb_candidates}` para dar contexto a la IA sobre qué está procesando.
<img width="912" height="374" alt="image" src="https://github.com/user-attachments/assets/9d9a8f55-06c1-4786-b5fc-0031c60253a3" />
<img width="1025" height="1183" alt="image" src="https://github.com/user-attachments/assets/60db09a8-e247-4e8a-bc70-44d9e24cd2fe" />

---

## ➡️ Siguientes pasos
* [[METADATOS]]: Aprende a vincular TheTVDB para que la IA tenga referencias oficiales.