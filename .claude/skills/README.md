# Skills del equipo

Skills para Claude que vamos creando entre todos. Al estar en `.claude/skills/`, **Claude Code los carga automáticamente** cuando se abre en este repo: no hace falta instalarlos.

## Formato

Cada skill es una carpeta con un archivo `SKILL.md`:

```
.claude/skills/
└── protocolo-a-sop/
    ├── SKILL.md          ← obligatorio
    └── ejemplo.md        ← opcional: ejemplos, scripts, referencias
```

`SKILL.md` empieza con un encabezado que dice cómo se llama y cuándo usarlo:

```markdown
---
name: protocolo-a-sop
description: Convierte un protocolo de protocolos-crudos/ en un SOP con la plantilla del repo. Usar cuando alguien pide pasar un protocolo a SOP.
---

# Protocolo a SOP

[Instrucciones paso a paso para Claude.]
```

La `description` es lo que Claude lee para decidir cuándo usar el skill: conviene que diga claramente qué hace y en qué situación.

## Reglas

- Nombre de carpeta: en minúsculas, con guiones, sin espacios ni acentos (`revisar-sop`, no `Revisar SOP`).
- Un skill nuevo o un cambio a uno existente entra por *pull request*, como los SOPs, para que el resto lo vea.
- Anotá el skill en la tabla de abajo.

## Si usás Claude en la web o la app (claude.ai)

Los skills no se cargan solos: comprimí la carpeta del skill en un `.zip` y subilo en *Settings → Capabilities → Skills*.

## Skills disponibles

| Skill | Qué hace | Autor |
|---|---|---|
| | | |
