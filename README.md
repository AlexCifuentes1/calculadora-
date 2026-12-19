# Calculadora de precios en Lux 🧮

Página de prueba hecha con [Lux](https://lux.carc3lt.com/), el lenguaje de programación en español de carc3lt1.

El cálculo no corre en JavaScript: la función `total` está escrita en Lux (`calculadora.lux`), compilada a WebAssembly (`calculadora.wasm`), y la página (`index.html`) la ejecuta en el navegador.

## Archivos

- `index.html` — la página con los campos de producto, envío y descuento.
- `calculadora.lux` — el código fuente en Lux.
- `calculadora.wasm` — el código de Lux ya compilado para el navegador.

## Probarla

Abre la página publicada con GitHub Pages, cambia los números y toca **Calcular con Lux**.
