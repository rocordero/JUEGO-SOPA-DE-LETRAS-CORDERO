# Sopa de Letras Polinomial — Teoremas de Cordero

Aplicación web estática desarrollada por **Ronald Cordero Méndez**, basada en los **Teoremas Polinomiales de Cordero** y configurada para desplegarse en **GitHub Pages**.

## Características principales
- **Cuadrículas configurables:** Tamaños de `12×12` (8 palabras), `14×14` (10 palabras) y `16×16` (12 palabras) con selección aleatoria a partir de un banco de 100 palabras.
- **Motor polinomial y pistas:** Evalúa enteros $k$ en $F_1(k)$ y $F_2(k)$ generados mediante las formas cuadráticas de Cordero; obtener al menos un número primo otorga una carga de pista para revelar la letra inicial de una palabra pendiente.
- **Interacción multiplataforma:** Selección por puntero/clic o pantalla táctil (primera letra y última letra en horizontal, vertical o diagonal).
- **Pase de acceso:** Sistema de pase de 48 horas integrado con PayPal (`sopa_polinomial_cordero_pase_expira` en `localStorage`).

## Despliegue en GitHub Pages
1. Sube `index.html` (y opcionalmente `404.html`, `.gitignore` y `.nojekyll`) a la rama principal del repositorio.
2. En GitHub, entra en **Settings** -> **Pages**, selecciona la rama principal y `/ (root)`, y guarda.
3. Abre la URL pública generada en `https://rocordero.github.io/NOMBRE-DEL-REPOSITORIO/`.
