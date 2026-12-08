# Terminal Skin para T3 Code

Skin monocromo moderno con estética de terminal y un fondo de estipple sutil.

## Temas

- `themes/terminal-skin.json` — neutro
- `themes/terminal-slate.json` — gris frío
- `themes/terminal-paper.json` — cálido
- `themes/terminal-matrix.json` — verde fósforo, lluvia de glifos y CRT

Cada tema incluye variante clara y oscura.

## Instalación

1. Abre T3 Code → Ajustes → Temas → **Import theme**.
2. Pega el contenido JSON de `themes/<tema>.json` y confirma.
3. Selecciona el tema y alterna claro/oscuro según prefieras.

Alternativa: copia el archivo al directorio de temas de T3 Code como `<id>.json`
(por ejemplo `terminal-skin.json`).

## Detalles

- Paleta monocroma con acento negro/blanco.
- Fondo de agujero negro estipulado, con máscara suave detrás del texto.
- Tipografía monoespaciada en el composer y en el código.
- Scrollbars, selección, foco y bordes afinados.
- Respeta `prefers-reduced-motion`.
- Un único color de señal (rojo apagado) reservado para errores.

### Terminal Geo Matrix

- Lluvia de glifos en dos capas (SVG en `data:`, sin archivos externos).
- Scanlines, viñeta CRT y aberración cromática sutil.
- Mensaje rotativo tipo terminal en la cabecera con parpadeo/glitch ocasional.
- La lluvia se intensifica al enfocar el composer y se pausa al pasar el ratón por los mensajes.
- Respeta `prefers-reduced-motion`.

## Captura

Pendiente.
