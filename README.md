# Terminal Skin para T3 Code

Skin monocromo moderno con estética de terminal y una lluvia binaria sutil.

## Temas

- `themes/terminal-skin.json` — neutro
- `themes/terminal-slate.json` — gris frío
- `themes/terminal-paper.json` — cálido

Cada tema incluye variante clara y oscura.

## Instalación

1. Abre T3 Code → Ajustes → Temas → **Import theme**.
2. Pega el contenido JSON de `themes/<tema>.json` y confirma.
3. Selecciona el tema y alterna claro/oscuro según prefieras.

Alternativa: copia el archivo al directorio de temas de T3 Code como `<id>.json`
(por ejemplo `terminal-skin.json`).

## Detalles

- Paleta monocroma con acento negro/blanco.
- Fondo de lluvia de `0` y `1` en dos capas, con máscara suave detrás del texto.
- Tipografía monoespaciada en el composer y en el código.
- Scrollbars, selección, foco y bordes afinados.
- Respeta `prefers-reduced-motion`.
- Un único color de señal (rojo apagado) reservado para errores.

## Captura

![Terminal Skin — variante clara](assets/terminal-skin-light.png)

Mockup de la variante clara con lluvia de `0` y `1`.
