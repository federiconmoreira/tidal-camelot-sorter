# Tidal Camelot Playlist Sorter 🎧🔀

## 📌 Contexto
Tidal no ofrece una función nativa para ordenar listas de reproducción por tonalidad musical (Key/Camelot). Como entusiasta/melómano y QA, me enfrenté al reto de ordenar una lista de reproducción de más de 600 canciones (género Shoegaze/Dream Pop) para lograr transiciones armónicamente perfectas.

## 🛠️ Solución (Pipeline ETL)
Desarrollé un pipeline en Python que automatiza el proceso:
1. **Extract**: Se importa el JSON exportado de la app TidalPlaylistManager.
2. **Transform**: Se enriquecen los datos consultando la API de `songfinderdev` y getsongbpm.com (basada en ISRC) para obtener la tonalidad Camelot. Se implementó un sistema de reintentos y guardado de *checkpoints* para manejar el *Rate Limiting* de la API (enfrentando errores 429).
3. **Load**: Se aplica un algoritmo de ordenamiento (1A, 1B, 2A...) y se divide el resultado en lotes de 99 canciones para evitar el error `412 Precondition Failed` de la API de Tidal.

## 🧠 Habilidades de QA y Datos aplicadas
*   Manejo de excepciones y resiliencia ante fallos de red (Backoff exponencial).
*   Limpieza de datos y validación de integridad (JSON).
*   Comprensión del Rate Limiting de APIs.
*   Taxonomía y lógica de negocio (Rueda de Camelot).

## 🚀 Cómo ejecutarlo
1. Clona el repositorio.
2. Instala dependencias: `pip install -r requirements.txt`
3. Coloca tu JSON original en `data/input/`.
4. Ejecuta: `python src/01_fetch_features.py`
5. Ejecuta: `python src/02_sort_and_chunk.py`

*Nota: Las canciones no encontradas por la API se marcan con '99Z' y se recomienda su revisión manual en Tunebat.*
