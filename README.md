# Omnius ($0)

Asistente de voz minimalista mobile-first para Android hecho con HTML, CSS y JavaScript puro, sin librerías externas ni costos.

## Cómo funciona

La interfaz de **Omnius** es únicamente el rostro geométrico sobre fondo oscuro (`#0d0f12`):

- **Reposo (`idle`)**: brillo azul tenue, respiración suave y parpadeo natural.
- **Escuchando (`listening`)**: brillo verde menta, ojos más abiertos y pulso suave.
- **Pensando (`thinking`)**: brillo violeta suave y ojos mirando hacia arriba y al costado.
- **Hablando (`speaking`)**: brillo celeste y onda de 5 barras animada con la voz.

### Gestos

- **Un toque en cualquier parte**: empieza a escuchar en español argentino (`es-AR`). Si Omnius está hablando, lo interrumpe al instante y vuelve a reposo.
- **Doble toque en cualquier parte**: abre un cuadro nativo para pegar tu API Key gratuita de Gemini (se guarda solo en el `localStorage` de tu dispositivo bajo `omnius_gemini_key`). Sin clave funciona en **modo demo**, repitiendo lo que dijiste.

---

## Cómo publicarlo en GitHub Pages (HTTPS gratis para el micrófono)

Android Chrome exige **HTTPS** para habilitar el micrófono con `SpeechRecognition`. GitHub Pages te da HTTPS gratuito en dos minutos:

1. Creá un repositorio nuevo en GitHub (puede ser público), por ejemplo `omnius`.
2. Subí los archivos `index.html` y `README.md` a la rama `main`.
3. En el repositorio, entrá a **Settings → Pages**.
4. En **Build and deployment → Source**, elegí **Deploy from a branch**.
5. Seleccioná la rama **`main`** y la carpeta **`/ (root)`**, y tocá **Save**.
6. Esperá 1 a 2 minutos y abrí la URL HTTPS que aparece arriba (`https://tu-usuario.github.io/omnius/`) desde **Google Chrome en Android**.

### Cómo conseguir la API Key gratuita de Gemini

1. Entrá a [Google AI Studio](https://aistudio.google.com/apikey) con tu cuenta de Google.
2. Creá una API Key gratuita (sin tarjeta).
3. Abrí **Omnius** en Android, hacé **doble toque** en la pantalla y pegá la clave.

> **Tip Android**: desde el menú de Chrome tocá **Agregar a la pantalla principal** para abrir Omnius a pantalla completa como si fuera una app nativa.
