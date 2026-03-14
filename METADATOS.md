# Metadatos 📺

Kitsunarr no solo procesa nombres, sino que enriquece tus torrents con información oficial de **TheTVDB**. Esto permite que Sonarr y el usuario final tengan una referencia visual y técnica exacta de la serie.

---

## 🔑 1. Configuración de la API de TheTVDB

Para que Kitsunarr pueda descargar pósters y validar nombres, necesitas una clave de API v4 de TheTVDB.

### Cómo obtener la API Key
1. Crea una cuenta en [TheTVDB.com](https://thetvdb.com/).
2. Ve a tu panel de control y solicita una **API Key v4**.
3. Obtendrás un código largo (UUID). Asegúrate de copiarlo correctamente.

### Dónde configurar la clave
1. En Kitsunarr, ve a la pestaña **Configuración**.
2. Busca el panel **"Configuración de TheTVDB"**.
3. Pega tu clave en el campo **API Key de TheTVDB (v4)**.
4. Pulsa el botón **"Guardar Configuración"**.

<img width="895" height="294" alt="image" src="https://github.com/user-attachments/assets/6f43885e-1f7d-45d2-b6b3-2c6836634c1f" />

> 💡 **Nota:** Usa el botón "Validar API Key" para verificar la clave antes de guardar. Si es válida, aparecerá un mensaje de éxito en verde. También puedes hacer clic en la imagen para ir directamente a la página de obtención de la API Key.

---

## 🖼️ 2. Enriquecimiento Visual y Pósters

Una de las funciones más potentes de Kitsunarr es el uso de la **Ficha Dual**. 

### Visualización de Candidatos
Cuando la aplicación escanea un torrent, busca automáticamente posibles coincidencias en TheTVDB. Si el sistema encuentra candidatos válidos:
* **Pósters Automáticos:** Al seleccionar un torrent en la vista en caché, se muestra automáticamente uno de los pósters oficiales de los candidatos. 
* **Validación:** Haz clic en el botón para abrir la ficha en TVDB y verificar la sinopsis, el año y el estado de la serie frente a los datos del tracker.

---