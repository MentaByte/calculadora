# 🧮 Calculadora

Calculadora Android fake (PWA) con menú de personalización oculto. Es una versión simplificada de `calculadora-auth`: **sin sistema de licencias, sin verificación de código en base de datos y sin Supabase**. La app se abre y funciona directo, sin activación ni internet.

## 📋 Estructura del proyecto

```
calculadora/
├── index.html          # Calculadora (skin Android)
├── manifest.json       # Configuración PWA (Android)
├── sw.js                # Service Worker (Android)
├── icon-192.png
└── icon-512.png
```

## 🚀 Cómo funciona

La app carga la calculadora inmediatamente, sin pantalla de activación ni validación de red. Todo el estado (número a forzar, colores, fuente, tamaños) se guarda en `localStorage` del dispositivo.

## 📱 Instalación como PWA

- **Chrome/Edge:** Menú → Instalar app
- **Safari iOS:** Compartir → Agregar a pantalla de inicio
- **Firefox:** Menú → Instalar

## ⚡ Modo offline

El Service Worker cachea los archivos locales (HTML, manifest, iconos) con estrategia cache-first, así que después de la primera carga la app funciona sin conexión.

## 🎨 Menú secreto

Presiona el botón **⚙️** para acceder al menú de configuración:

1. **⭐ Número a forzar** — define qué número mostrará el botón `=` al presionar `-` y luego cualquier dígito. Dos modos:
   - **✏️ Manual:** escribes el número o tocas uno de tus números guardados.
   - **🕒 Por horario:** el número cambia solo según la hora del celular.
   - **📅 Fecha y hora:** fuerza la fecha y hora del momento en que aparece el número, adelantada 2, 3 o 4 minutos, en formato `DDMMHHMM`. La hora va sin cero adelante y por defecto en formato 12 h (17/12 a las 9:05 + 2 min → `1712907`; a las 15:30 + 2 min → `1712332`). También se puede elegir 24 h. Los días 01–09 salen sin el 0 inicial.

   Antes de presionar `-` la calculadora funciona normal: `=` da el resultado y se puede seguir calculando, y `×` y `÷` también funcionan (el forzaje cuadra con sumas y multiplicaciones, ej. `23×45+12 - …`).
2. **📋 Números y franjas horarias** — lista de números con nombre (ej. *28330 · Dental 83*) y hora de inicio opcional. En modo Por horario, cada número se fuerza desde su hora hasta que empieza la siguiente franja (antes de la primera franja del día sigue la última de la noche anterior). Los números sin hora sirven como acceso rápido en modo Manual. El número se fija al presionar `-`, así que no cambia en mitad de un truco.
3. **🎨 Personalización de colores** — botones numéricos, de signos, botón igual, fondo y fuente.
4. **🔤 Fuente** y **📏 Tamaño de fuente** (display y botones).
5. **👁️ Opacidad y tamaño** del botón de configuración y del indicador de dígitos.
6. **📱 Apariencia iPhone**: alterna entre el skin Android y un preset estilo iOS.

Toda la configuración se guarda automáticamente y se restaura al abrir la app. Botón "Restaurar" para volver a los valores por defecto (conserva la lista de números).

## 🔧 Diferencias con `calculadora-auth`

- Sin `auth.js`, sin Supabase, sin `fenix.html` ni pantalla de activación por código.
- Sin `device_id` / `session_token`: no hay ningún dato enviado a un servidor.
- El Service Worker ya no distingue rutas "de validación" — todo se cachea igual (cache-first).
- La calculadora vive directamente en `index.html` , no dentro de una carpeta `/core/` protegida.

## 🧪 Testing local

```bash
npx serve .
# o
python -m http.server 8000
```

Abre `http://localhost:8000/`.

---

**Listo para usar** 🚀
