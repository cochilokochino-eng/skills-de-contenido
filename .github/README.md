# Kiro YouTube Skills

Pack listo para subir a GitHub e importar en Kiro.

## Estructura

```text
kiro-youtube-skills/
├── motion-graphics-animator/
│   └── SKILL.md
├── static-visual-creator/
│   └── SKILL.md
├── video-editor/
│   └── SKILL.md
├── carousel-creator/
│   └── SKILL.md
└── gpt-image-prompt-generator/
    └── SKILL.md
```

## Cómo subirlo a GitHub

1. Descomprime este ZIP.
2. Crea un repositorio nuevo en GitHub, por ejemplo `kiro-youtube-skills`.
3. Sube las carpetas y este README a la raíz del repo.
4. No subas este ZIP como un solo archivo. GitHub no lo descomprime automáticamente para Kiro.

## Cómo importarlas en Kiro

En Kiro:

1. Abre **Agent Steering & Skills**.
2. Pulsa **+**.
3. Elige **Import a skill**.
4. Elige **GitHub**.
5. Pega la URL directa de cada carpeta o de cada archivo `SKILL.md`.

Ejemplos de URLs, cambia `TU_USUARIO` y `TU_REPO`:

```text
https://github.com/TU_USUARIO/TU_REPO/tree/main/motion-graphics-animator
https://github.com/TU_USUARIO/TU_REPO/tree/main/static-visual-creator
https://github.com/TU_USUARIO/TU_REPO/tree/main/video-editor
https://github.com/TU_USUARIO/TU_REPO/tree/main/carousel-creator
https://github.com/TU_USUARIO/TU_REPO/tree/main/gpt-image-prompt-generator
```

También puedes usar links directos al archivo:

```text
https://github.com/TU_USUARIO/TU_REPO/blob/main/motion-graphics-animator/SKILL.md
```

## Nombres de slash commands

Después de importarlas, deberían aparecer como:

```text
/motion-graphics-animator
/static-visual-creator
/video-editor
/carousel-creator
/gpt-image-prompt-generator
```

## Nota importante

Estas son skills de instrucciones. Si quieres que Kiro controle herramientas externas como MCP, Magnific, APIs o editores con dependencias instalables, conviene convertir esa parte en una **Power**.
