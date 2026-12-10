# Lab-protocols

Conversión de protocolos de laboratorio e investigación a **SOPs (Procedimientos Operativos Estándar) con calidad GxP**.

## Estructura

| Carpeta / archivo | Qué contiene |
|---|---|
| `protocolos-crudos/` | Protocolos originales, tal como llegaron (PDF, Word, etc.). **No se editan.** |
| `sops/` | SOPs generados, en Markdown, organizados por área. |
| `plantillas/sop/` | Plantilla base para escribir un SOP nuevo. |
| `plantillas/identidad-visual/` | Membretes, logos y estilos para exportar los SOPs a Word/PDF. |
| `plantillas/checklist-revision-gxp.md` | Lo que se verifica al revisar un SOP. |
| `comunes/` | Glosario, equipos y reactivos compartidos. Los SOPs los citan en vez de repetirlos. |
| `docs/` | Flujo de trabajo y decisiones del equipo. |
| `INVENTARIO.md` | Lista de todos los protocolos, su estado y quién los tiene asignados. |
| `CLAUDE.md` | Instrucciones para los agentes de IA (Claude) que trabajan en este repo. |
| `.claude/skills/` | Skills para Claude creados por el equipo. Claude Code los carga solo al abrir el repo. |

## Cómo se trabaja

Ver [`docs/flujo-de-trabajo.md`](docs/flujo-de-trabajo.md). En resumen:

1. Cada protocolo tiene un *Issue* en GitHub, asignado a una persona.
2. Quien lo toma crea una rama, redacta el SOP con la plantilla y abre un *pull request*.
3. **Otra persona** revisa el SOP con la checklist antes de integrarlo a `main`.

> ⚠️ Este repositorio contiene protocolos internos. Debe ser **privado**.
