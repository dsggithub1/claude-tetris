---
name: clima
description: Obtiene el clima actual y el pronóstico de Ciudad de México por defecto (o de otra ciudad que el usuario indique) usando wttr.in, sin API key. Úsala cuando pregunte por el clima, la temperatura, si va a llover, el pronóstico o "qué tiempo hace".
---

# Clima local

Consulta el clima con `curl` contra [wttr.in](https://wttr.in), que no requiere API key. Responde siempre en español.

## Pasos

1. **Determina la ubicación**
   - Si el usuario menciona una ciudad, úsala (reemplaza espacios por `+`, p. ej. `Ciudad+de+Mexico`).
   - Si no menciona ninguna, usa por defecto **Ciudad de México** (`Ciudad+de+Mexico`). No envíes nombre, correo ni ningún dato personal del usuario en la petición.

2. **Consulta el clima actual** (una línea, legible):

   ```bash
   curl -s "https://wttr.in/<CIUDAD>?format=%l:+%c+%t+(sensación+%f),+humedad+%h,+viento+%w,+lluvia+%p&lang=es&m"
   ```

   `<CIUDAD>` es `Ciudad+de+Mexico` si el usuario no indica otra. `m` = unidades métricas (°C, km/h, mm).

3. **Si piden pronóstico o más detalle**, usa JSON y resume los próximos días:

   ```bash
   curl -s "https://wttr.in/<CIUDAD>?format=j1&lang=es"
   ```

   Campos útiles: `current_condition[0]` (`temp_C`, `FeelsLikeC`, `humidity`, `windspeedKmph`, `lang_es[0].value`), `weather[]` (`date`, `maxtempC`, `mintempC`, `hourly[].chanceofrain`), `nearest_area[0]` (ciudad detectada).

4. **Presenta el resultado** de forma breve: ciudad detectada, temperatura y sensación térmica, condición, probabilidad de lluvia y, si aplica, un consejo corto (paraguas, abrigo, etc.).

## Notas

- Si `curl` falla, devuelve vacío o el texto contiene "Unknown location", dilo claramente y pide al usuario una ciudad en lugar de inventar datos.
- No guardes la ubicación del usuario en archivos del proyecto.
