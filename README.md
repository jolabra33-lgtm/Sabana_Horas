# Sábana de Horas — IES Vall de la Safor

Aplicación de planificación de horas, departamentos, guardias, tutorías y cargos. Es una app de una sola página (HTML+JS), no necesita servidor ni instalación: funciona directamente en el navegador.

## 📦 Qué hay en esta carpeta

```
index.html        ← la aplicación (antes "Sábana.html")
manifest.json      ← permite "Añadir a pantalla de inicio" en iPad como si fuera una app
icons/              ← iconos para el acceso directo del iPad
.nojekyll           ← indica a GitHub Pages que sirva los archivos tal cual
```

## 🚀 Publicarla en GitHub Pages (para usarla desde el iPad con una URL)

1. Crea un repositorio nuevo en GitHub (público), por ejemplo `sabana-de-horas`.
2. Sube el **contenido** de esta carpeta a la raíz del repositorio (no la carpeta en sí):
   ```
   git init
   git add .
   git commit -m "Sábana de Horas"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/sabana-de-horas.git
   git push -u origin main
   ```
   (O, si prefieres no usar la terminal: en la página del repo en GitHub, "Add file" → "Upload files" y arrastra estos archivos y la carpeta `icons/`.)
3. En el repositorio, ve a **Settings → Pages**.
4. En "Build and deployment" → "Source", elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`. Guarda.
5. Espera 1-2 minutos. Tu app quedará publicada en:
   ```
   https://TU-USUARIO.github.io/sabana-de-horas/
   ```

Como es un repo público, esa URL es visible para cualquiera que la tenga — no hay datos personales en el código (las materias, cursos y departamentos precargados son estructura del centro, sin nombres de profesores ni alumnos). Los datos que vayas introduciendo (desideratas, asignaciones, guardias...) se guardan **solo en el navegador de cada dispositivo** (ver más abajo), nunca se suben a GitHub.

## 📱 Usarla en el iPad como una app

1. Abre la URL de GitHub Pages en **Safari** (importante: en Safari, no en Chrome, para que "Añadir a pantalla de inicio" funcione a pantalla completa).
2. Toca el icono de compartir (el cuadrado con la flecha hacia arriba).
3. Elige **"Añadir a pantalla de inicio"**.
4. Se creará un icono propio; al abrirlo, la app se ve a pantalla completa, sin la barra de Safari.

## ✏️ Cambios hechos para que funcione bien en iPad

Respecto al archivo original, se han añadido estos ajustes (sin tocar la lógica ni el diseño de la app):

- **Meta-etiquetas iOS/PWA**: permiten que "Añadir a pantalla de inicio" abra la app a pantalla completa, con icono y color de barra de estado propios.
- **Arrastrar y soltar con el dedo**: las listas que se reordenan arrastrando (guardias, extras de desideratas, niveles de equipos docentes, adscripción de materias...) usan el estándar HTML5 de drag & drop. Ese estándar funciona de forma nativa en iPad con **Apple Pencil, trackpad o ratón Bluetooth**, pero no con el dedo. Se ha añadido un pequeño polyfill (`drag-drop-touch`, vía CDN) que traduce los gestos táctiles al mismo sistema, así que ahora también funciona **con el dedo**, sin cambiar el comportamiento en ordenador.
- **Altura de pantalla**: ajustada con `100dvh` para que la barra de Safari (que aparece/desaparece al hacer scroll) no recorte la interfaz.
- **Icono y manifest**: para el acceso directo del iPad.

No se ha tocado el resto del diseño responsive: la app ya traía bastantes puntos de ruptura (`@media`) que cubren razonablemente los anchos típicos de iPad en vertical y horizontal.

## 💾 Sobre el guardado de datos (importante)

La app guarda los datos en el **almacenamiento local del navegador** (`localStorage`), no en un servidor. Esto significa:

- Los datos son **por navegador y por dispositivo**: lo que introduzcas en el iPad no aparecerá automáticamente en tu ordenador, y viceversa.
- Si borras datos de navegación/caché de Safari, o usas modo privado, puedes perder los datos guardados.
- La propia app ya incluye un aviso para exportar periódicamente (Excel/JSON) como copia de seguridad — conviene hacerlo con cierta frecuencia, especialmente en el iPad.

## 🔧 Requisitos

- Conexión a internet la primera vez que se carga (usa Google Fonts y un par de librerías por CDN: `xlsx`, `lz-string`, `drag-drop-touch`). Una vez cargada, Safari la cachea, pero no está pensada para funcionar 100% sin conexión.
- Safari en iPadOS reciente (o cualquier navegador de escritorio moderno).
