# Gradient-form

Interfaz web de inicio de sesión y registro con un fondo de degradado animado. Es un proyecto estático construido con HTML, CSS y JavaScript, sin frameworks ni herramientas de compilación.

[Ver demo](https://gradient-form.vercel.app)

## Funcionalidades
La interfaz alterna entre Sign in y Sign up y actualiza sus textos. Valida el correo y la contraseña obligatorios (mínimo 8 caracteres), permite mostrar u ocultar la contraseña y volver mediante el historial del navegador.

El fondo es animado y cambia de colores al pulsar los botones de Facebook, GitHub o Instagram. El diseño se adapta a distintas pantallas e incluye etiquetas para los controles.

## Alcance
Es una demostración de interfaz: el envío se detiene en el navegador y no autentica ni crea cuentas. Remember no persiste datos, Forgot password no inicia una recuperación y los botones sociales no están conectados a OAuth.

## Estructura
`index.html` contiene el formulario y los iconos SVG; `styles.css` define los estilos, degradados, animaciones y ajustes responsivos; `script.js` gestiona las interacciones y la validación. `README.md` documenta el proyecto.

## Uso local
Descarga el repositorio desde Code > Download ZIP y descomprímelo, o clónalo con `git clone https://github.com/Hauser23/Gradient-form.git`. Abre `index.html` en un navegador moderno. No es necesario instalar dependencias ni ejecutar un proceso de compilación.

## Personalización
Los colores del degradado se definen en las variables de `styles.css` y en las reglas `body[data-background]`. Los textos y la estructura pueden modificarse en `index.html`; el cambio de modo y los eventos del formulario están en `script.js`.
