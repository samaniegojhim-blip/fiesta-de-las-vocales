# La Fiesta de las Vocales

App infantil (3–4 años) para aprender las 5 vocales jugando: inicio tipo parque con **profundidad 3D CSS** (parallax, inclinación y brillo), **Mimo** la mascota, racha amable, coro «Las vocales cantan», **Canta tú**, **Jugar** (8 rondas), **¿Empiezan igual?**, **Traza**, **Globos**, **Palabras** y el **Álbum de la fiesta** (15 amigos que se ganan con estrellas). Voz neuronal pregrabada en español de Perú (Camila, `es-PE`), sin internet y sin recoger datos.

## Probarla

- Enlace: <https://samaniegojhim-blip.github.io/fiesta-de-las-vocales/>
- En Android con Chrome: menú ⋮ → **Instalar app** / **Agregar a la pantalla de inicio** (o el botón **📲 Instalar app** del panel de padres cuando aparece). Mantén presionado el icono para ver los accesos directos.
- También se puede abrir como archivo local: descarga `index.html` y ábrelo con Chrome.

Tras la primera visita queda en caché y **funciona sin conexión**.

## Qué contiene

| Archivo | Qué es |
|---|---|
| `index.html` | La app completa en un solo archivo (voz, tipografía, Mimo y juegos incrustados) |
| `manifest.webmanifest` | Nombre, icono, modo `standalone` y 4 accesos directos (`shortcuts`) |
| `sw.js` | Service worker: guarda la app para abrirla sin conexión |
| `icon-192.png`, `icon-512.png` | Iconos de la app |

## Privacidad

- Sin cuentas, anuncios, compras, analítica, micrófono ni peticiones a terceros.
- El progreso (estrellas y vocal a practicar) se guarda **solo en el dispositivo** (`localStorage`).
- El hosting (GitHub Pages) solo entrega los archivos.

## Notas

- Versión **v9.0** (2026-12-29): 7 juegos (nuevo **Parejas**), **límite de tiempo** opcional con descanso de Mimo, **Instalar app** y **accesos directos** PWA; inicio tipo parque con profundidad 3D CSS y racha responsable (sin castigos ni bloqueos). Voz: `es-PE-CamilaNeural` vía `edge-tts` (servicio gratuito no oficial de Microsoft Edge); revisar licencias si se comercializa.
- La app no sustituye el juego con el adulto: incluye una guía de juegos sin pantalla en el panel «Para papás y mamás» (mantener presionado 1,4 s).
