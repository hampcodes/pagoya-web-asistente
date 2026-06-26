# Pago Ya — Frontend

Interfaz web del asistente de gastos. Es un sitio **estático** (HTML, CSS y JavaScript,
sin framework ni build) que consume la API del backend. Permite iniciar sesión, hacerle
preguntas al asistente en lenguaje natural y ver un gráfico de gasto por categoría que
se actualiza solo.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?logo=netlify&logoColor=white)

**Autor:** Henry Antonio Mendoza Puerta

---

## Tabla de contenido

1. [Características](#características)
2. [Estructura](#estructura)
3. [Requisitos](#requisitos)
4. [Ejecutar en local](#ejecutar-en-local)
5. [Configuración](#configuración)
6. [Cómo funciona](#cómo-funciona)
7. [Despliegue en Netlify](#despliegue-en-netlify)
8. [Notas](#notas)

---

## Características

- **Login por correo y contraseña** contra el backend.
- **Sesión persistente**: si recargas la página, sigues dentro (se guarda en `localStorage`). Incluye botón **Salir**.
- **Asistente en lenguaje natural**: escribes una pregunta y muestra la respuesta.
- **Gráfico de gasto por categoría** (Chart.js): siempre visible y se actualiza tras cada operación.
- **Saludo según la hora** (buenos días / tardes / noches) con el nombre del asistente.

---

## Estructura

```
frontend/
├── index.html    Estructura de la página (login + asistente)
├── styles.css    Estilos
├── script.js     Lógica (login, preguntar, gráfico, sesión)
└── README.md
```

---

## Requisitos

- Un navegador moderno (Chrome, Edge, Firefox, Brave).
- El **backend en marcha**. Repositorio del backend: https://github.com/hampcodes/pagoya-asistente
- Visual Studio Code con la extensión **Live Server** instalada.

---

## Ejecutar en local

Se usa la extensión **Live Server** de Visual Studio Code (no abras el archivo con doble
clic, porque el navegador bloquea las peticiones desde `file://`).

1. En VS Code, abre el panel de Extensiones e instala **Live Server** (de Ritwick Dey).
2. Abre el archivo `index.html`, haz clic derecho y elige **"Open with Live Server"**.
3. Se abrirá en el navegador (por ejemplo `http://127.0.0.1:5500`).

Asegúrate de que el backend esté corriendo en `http://127.0.0.1:8000`.

---

## Configuración

La única configuración está al inicio de `script.js`:

```js
// URL del backend. En local apunta a localhost; en producción, a tu URL de Render.
const BACKEND = "http://127.0.0.1:8000";

// Nombre del asistente (cámbialo por el que quieras)
const ASISTENTE = "PagoYaBot";
```

Cuando despliegues el backend en Render, cambia `BACKEND` por tu URL, por ejemplo:
`https://pagoya-backend.onrender.com`.

---

## Cómo funciona

1. **Login**: envía `correo` y `clave` a `POST /login`. Si es correcto, guarda el id del
   usuario y muestra el panel del asistente.
2. **Preguntar**: envía `{ texto, usuario_id }` a `POST /preguntar` y muestra la respuesta.
3. **Gráfico**: pide `GET /grafico/{usuario_id}` y dibuja un gráfico de barras. Se actualiza
   al entrar y después de cada operación.
4. **Sesión**: el id del usuario se guarda en `localStorage`, así que al recargar sigues dentro.
   El botón **Salir** lo borra y vuelve al login.

Preguntas que puedes escribir, por ejemplo:

- "¿cuánto gasté en total?"
- "mi gasto por categoría"
- "mis últimos gastos"
- "registra 50 en comida"

---

## Despliegue en Netlify

Es un sitio estático: no necesita configuración ni build.

1. Cambia `BACKEND` en `script.js` por la URL del backend en Render.
2. En Netlify: **Add new site → Deploy manually** y arrastra la carpeta `frontend`
   (o conecta el repo indicando esta carpeta como directorio a publicar).
3. Netlify te dará una URL pública del sitio.

---

## Notas

- **Chart.js** se carga por CDN desde `index.html`, así que se necesita conexión a internet
  para que el gráfico se muestre.
- El backend tiene CORS abierto (`allow_origins=["*"]`), por eso el frontend puede llamarlo
  desde otro dominio (Netlify → Render) sin problema.
