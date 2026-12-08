# Guía para la prueba técnica frontend

| Archivo | Para qué |
|---|---|
| [index.html](index.html) | Ejemplo completo del simulacro con Tailwind v3, sin JavaScript propio |
| [COMPONENTES.md](COMPONENTES.md) | Piezas por si piden algo distinto |
| [SUSTENTACION.md](SUSTENTACION.md) | Preguntas probables y respuestas |

## Antes de escribir (10 min)
1. Lee el enunciado completo.
2. Anota: ¿qué framework permite? ¿se puede JavaScript? ¿qué secciones e `id` pide? ¿colores y fuente?
3. Copia solo lo que el enunciado pida. Cambia textos, `id` y colores.

## Orden de trabajo
1. HTML de todas las secciones, con sus `id`.
2. Colores y fuente en `tailwind.config`.
3. Estilos para móvil.
4. `md:` (768 px) y `lg:` (1024 px).
5. Menú, carrusel y formularios.
6. Extras, solo si lo obligatorio funciona.

## Revisión final
- [ ] `<title>` y `meta description` cambiados
- [ ] Un solo `<h1>`; después `h2` y `h3` sin saltos
- [ ] Cada `href="#x"` tiene un `id="x"` **igual**, con las mismas mayúsculas
- [ ] No quedan textos de ejemplo ni `href="#"`
- [ ] Cada campo tiene `<label>`
- [ ] Imágenes con `alt`, `width` y `height`
- [ ] A 320 px no hay scroll horizontal (F12 → vista móvil)
- [ ] Se puede navegar con la tecla Tab
- [ ] [validator.w3.org](https://validator.w3.org): 0 errores
- [ ] Commits con mensajes claros
