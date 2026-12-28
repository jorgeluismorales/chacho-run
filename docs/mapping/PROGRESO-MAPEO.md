# Progreso del mapeo de calles (videos de referencia)

## Estado general

| Nivel | Recorrido | Fuente | Estado |
|---|---|---|---|
| 1 | Plaza 25 de Mayo (vuelta) | Video YouTube `EhdPvB76Bpo` + conocimiento geográfico | ✅ Implementado. Pendiente verificar detalles faltantes con el video 3 (subir a Drive) |
| 2 | Calle Ortiz de Ocampo → Av. Perón | Video Drive #1 (`CALLES de una CIUDAD CÁLIDA...`, ID `Y41gVNPtiBY`) | 🟡 Trazado base implementado; frames extraídos en `docs/mapping/frames-video1-ortiz-ocampo/` para ajuste fino |
| 3 | Av. San Francisco | Video Drive #2 (`SORPRENDENTE y ATRACTIVA...`, ID `0C_fTyqVVXw`) | 🟡 Trazado base implementado; frames en `docs/mapping/frames-video2-sanfrancisco/` |
| 4 | Av. Matanto de la Fuente (Universidad) | Video Drive #2 | 🟡 Trazado base implementado, pendiente verificación de nombres/cruces por OCR |
| 5 | Superdomo / Circunvalación (Av. Los Cactus) | Video Drive #2 | 🟡 Trazado base implementado, pendiente verificación |

## Videos descargados desde Drive

Los dos primeros videos fueron subidos por el usuario a Drive y descargados exitosamente:

- `videos/CALLES de una CIUDAD CÁLIDA, LUMINOSA y HOSPITALARIA [LA RIOJA] ARGENTINA.webm` (~3.2 GB, 4K)
- `videos/SORPRENDENTE y ATRACTIVA recorré LA RIOJA CAPITAL #driving TOUR 2024 uhd [TIERRA de SOL] ARGENTINA.webm` (~4.6 GB, 4K)

**No se versionan en Git** (ver `.gitignore`): superan los límites de GitHub (100 MB por archivo). Quedan solo en el workspace de trabajo.

## Frames extraídos

Muestreo cada ~30 s de ambos videos, reducidos a resolución de trabajo:

- `docs/mapping/frames-video1-ortiz-ocampo/` — archivos `b_XXX.jpg` + láminas de contacto `sheet*.jpg`
- `docs/mapping/frames-video2-sanfrancisco/` — archivos `tXXX.jpg`

Las láminas de contacto (`sheet1.jpg`, etc.) agrupan varios frames por imagen para revisar el recorrido de un vistazo.

## Limitaciones conocidas

1. **YouTube directo bloqueado**: los intentos iniciales vía instancias Piped fallaron con `LOGIN_REQUIRED` (bloqueo anti-bot por IP). Por eso se trabajó con la subida a Drive. El tercer video (`EhdPvB76Bpo`) queda pendiente de subir.
2. **CPU limitada para 4K**: la decodificación completa de ambos videos no es viable; se trabaja con muestreo espaciado + láminas.
3. **OCR**: las librerías instaladas no reconocen bien carteles a baja resolución. Estrategia propuesta: recortar bandas centrales de frames clave a resolución completa y hacer OCR dirigido (requiere espacio en disco, actualmente ~1 GB libres tras limpiar temporales).

## Próximos pasos

1. Subir el video 3 (`EhdPvB76Bpo`) a Drive → extraer frames de la Plaza 25 de Mayo y completar detalles del nivel 1.
2. OCR dirigido sobre frames de cruces clave (Ortiz de Ocampo × Belgrano, Av. San Francisco × Capuzzo, rotonda de la UNLaR, acceso al Superdomo).
3. Ajustar coordenadas de los trazados de los niveles 2–5 en `Chacho-Run-5-Niveles.html` con lo verificado.
