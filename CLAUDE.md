# Bandera Valpo

Juego web para encontrar una bandera escondida en un mapa 3D de Valparaíso.

- Responder en español.
- No construir nada del juego sin mostrar antes el diseño a Rene y tener su aprobación.
- Tecnología: TypeScript, Vite y MapLibre, sitio estático en Vercel. Sin backend ni IA en la primera versión.

## Skills (`.claude/skills`)

Estas reglas mandan sobre lo que digan las skills:

- El mapa es MapLibre. Las skills `threejs-*` son para lo que va encima (personajes, objetos, efectos); no usar su plantilla `create_threejs_game.py` como base del juego.
- `threejs-3d-generator`, `threejs-image-generator` y `threejs-audio-generator` usan servicios de pago (Tripo, Gemini, ElevenLabs). Aunque haya claves configuradas, pedir aprobación antes de generar.
- No usar subagentes salvo que Rene lo pida.

Origen, versión y licencia de cada skill: `.claude/skills/_licencias/FUENTES.md`.
