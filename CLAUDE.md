# Instrucciones para agentes (Claude)

Este repositorio convierte protocolos de laboratorio en SOPs con calidad GxP. Lo usan varias personas, cada una con su propio Claude. Estas reglas existen para que todos los SOPs salgan con el mismo formato y criterio.

## Reglas

- **Nunca modifiques `protocolos-crudos/`.** Son los originales y la fuente de verdad.
- Todo SOP nuevo parte de `plantillas/sop/plantilla-sop.md` y se guarda en `sops/<área>/SOP-<ÁREA>-<NNN>-<nombre-corto>.md`.
- **No inventes datos.** Si el protocolo original no dice un valor (tiempo, temperatura, concentración, volumen, tolerancia), marcalo como `[COMPLETAR: qué falta]` en lugar de suponerlo.
- Señalá ambigüedades, pasos faltantes y riesgos como `[REVISAR: motivo]`.
- Usá los términos de `comunes/glosario.md`, y los equipos y reactivos de `comunes/`. Si falta uno, agregalo ahí, no lo definas dentro del SOP.
- Pasos del procedimiento: numerados, en infinitivo, una acción por paso, con valores y unidades explícitos (SI).
- Idioma: español.
- Antes de dar un SOP por terminado, revisalo contra `plantillas/checklist-revision-gxp.md`.
- Actualizá `INVENTARIO.md` cuando cambie el estado de un protocolo.

## Skills

- Los skills del equipo están en `.claude/skills/`. Si uno cubre la tarea pedida, usalo.
- Para crear un skill nuevo, seguí el formato de `.claude/skills/README.md` y agregalo a su tabla.

## Flujo de git

- Una rama por SOP: `sop/<área>-<nombre-corto>`.
- No hagas *push* directo a `main` con SOPs: abrí un *pull request* para que lo revise otra persona.
