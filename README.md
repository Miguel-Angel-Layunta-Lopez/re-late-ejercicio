# 💓 Re-Late · Ejercicio Saludable

> PWA de ejercicio cardiosaludable: registra tus sesiones, controla tus zonas de frecuencia cardíaca y consulta consejos de salud cardiovascular — **todo en tu dispositivo, sin cuentas ni servidores**.

[🚀 **Abrir aplicación**](https://miguel-angel-layunta-lopez.github.io/re-late-ejercicio/)

---

## ✨ Características

- 📋 **Registro de sesiones**: tipo de ejercicio, intensidad, duración y notas.
- ❤️ **Zonas de frecuencia cardíaca**: guía visual de zonas de esfuerzo para entrenar con seguridad.
- 📊 **KPIs e historial**: evolución de tu actividad en el tiempo, con filtros.
- 🧭 **Consejos de salud cardiovascular**: pautas antes, durante y después del ejercicio.
- 🔗 **Ecosistema Re-Late**: acceso destacado a las apps complementarias desde la pestaña Consejos.
- 🌙 **Modo día/noche**: alternable desde la cabecera, recuerda tu elección y respeta la preferencia del sistema.
- 📴 **Funciona sin conexión** (PWA instalable): una vez cargada, la app sigue disponible offline.
- 🔒 **Privacidad total**: ningún dato sale del dispositivo. No hay analítica, ni servidores, ni cuentas.

---

## 🆜 Novedades de la v4.2

| Novedad | Detalle |
|---|---|
| 🌙 **Modo día/noche** | Botón en la cabecera; persistencia en `localStorage` (clave `relate-ej-theme`) y adaptación del `theme-color` en móviles. |
| ⭐ **Tarjeta «Apps Re-Late»** | Tres enlaces destacados al inicio de la pestaña **Consejos**: Bienestar emocional, Nutrición saludable y Aprende a comprar sano. |
| 🛡️ **Registro seguro del Service Worker** | En `file://` se omite con un aviso en consola (en lugar de error); el aviso al usuario solo aparece si falla realmente en HTTPS/localhost. |
| 📦 **Caché v4.2.0** | `CACHE_NAME = relate-offline-v4.2.0` en `sw.js`, para que las instalaciones previas reciban la actualización. |

---

## 🔗 Ecosistema Re-Late

Aplicaciones complementarias, todas con la misma filosofía (local, gratuita, sin registro):

| App | Para qué sirve | Enlace |
|---|---|---|
| 🧠 **Mi bienestar emocional** | Diario de ánimo, ansiedad y sueño, botón SOS y ayuda verificada (024 / 112). | [Abrir](https://miguel-angel-layunta-lopez.github.io/re-late-salud-mental/) |
| 🥗 **Nutrición saludable** | Registro de comidas, recetario cardiosaludable y seguimiento de tensión, pulso y peso. | [Abrir](https://miguel-angel-layunta-lopez.github.io/re-late-nutricion) |
| 🛒 **Aprende a comprar sano** | Escáner de etiquetas, diagnóstico de la cesta según tu perfil e informe de compra. | [Abrir](https://miguel-angel-layunta-lopez.github.io/re-late-compra/) |
| 💓 **Ejercicio saludable** *(esta app)* | Sesiones, zonas de FC y consejos cardiovasculares. | — |

---

## 📲 Cómo instalarla (PWA)

1. Abre el enlace en **Chrome, Edge o Safari** (móvil o escritorio).
2. Menú del navegador → **«Instalar aplicación»** / **«Añadir a pantalla de inicio»**.
3. Listo: la app tendrá su icono y funcionará sin conexión.

> 💡 Si ya la tenías instalada de una versión anterior, usa el botón **«🔄 Buscar actualización»** de los ajustes (o cierra y vuelve a abrir la app) para recibir la v4.2.

---

## ⚕️ Aviso importante

Esta aplicación es una **herramienta de apoyo** para el seguimiento del ejercicio. **No sustituye** la valoración, el diagnóstico ni las indicaciones de tu médico, cardiólogo o equipo de rehabilitación cardíaca. Consulta con tu profesional sanitario antes de iniciar o modificar un programa de ejercicio, especialmente si tienes patología cardiovascular.

---

## 🛠️ Notas técnicas

- **Arquitectura**: un único `index.html` (HTML + CSS + JS embebidos) + `sw.js` + `manifest.webmanifest`. Sin dependencias ni build.
- **Tema día/noche**:
  - Estado en `document.body.classList` (`.dark`).
  - Persistencia: `localStorage['relate-ej-theme']` → `'dark' | 'light'`.
  - Primera visita: se usa `prefers-color-scheme` del sistema.
  - El CSS oscuro sobrescribe las superficies principales (tarjetas, formularios, navegación, modales, badges).
- **Service Worker**:
  - `CACHE_NAME = 'relate-offline-vX.Y.Z'` en `sw.js`.
  - **Cada vez que cambies el `index.html`, sube esta versión** para forzar la actualización en los dispositivos.
  - No puede registrarse en `file://` (limitación del navegador): usa `http://localhost` o GitHub Pages.
- **Probar en local**:
  ```bash
  python -m http.server 8080   # y abre http://localhost:8080
  ```
  o la extensión **Live Server** de VS Code.

---

## 🗂️ Estructura del repositorio

```
├── index.html            # La app completa (UI, lógica y estilos)
├── sw.js                 # Service Worker (modo offline y caché versionada)
├── manifest.webmanifest  # Metadatos de instalación PWA
├── icons/                # Iconos de la aplicación
└── README.md             # Este archivo
```

---

## 👤 Autor

**Miguel Ángel Layunta López**

Proyecto sin ánimo de lucro, orientado a pacientes en rehabilitación cardíaca y a cualquier persona que quiera hacer ejercicio con cabeza.

---

*Hecho con ❤️ y datos que nunca salen de tu bolsillo.*