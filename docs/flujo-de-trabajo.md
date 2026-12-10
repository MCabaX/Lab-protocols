# Flujo de trabajo

## Ciclo de un SOP

1. **Inventario:** el protocolo se sube a `protocolos-crudos/` y se agrega a `INVENTARIO.md`.
2. **Asignación:** se crea un *Issue* en GitHub por protocolo y se asigna a una persona.
3. **Borrador:** esa persona crea una rama `sop/<área>-<nombre-corto>` y redacta el SOP con la plantilla (con ayuda de su Claude, que sigue `CLAUDE.md`).
4. **Pull request:** abre un *pull request* hacia `main` y vincula el Issue.
5. **Revisión:** **otra persona** revisa con `plantillas/checklist-revision-gxp.md`, comenta y pide cambios si hace falta.
6. **Integración:** con la revisión aprobada, se integra a `main` y se actualiza el estado en `INVENTARIO.md`.

## Reparto de trabajo

- Por **área**, no por etapa: cada persona toma un grupo de protocolos relacionados, que comparten equipos, reactivos y términos.
- La revisión es **cruzada**: nadie revisa sus propios SOPs.

## Decisiones pendientes

- Qué GxP aplica (GLP, GMP, GCP).
- Quién aprueba formalmente los SOPs y si este repositorio sirve como sistema de control documental o solo como espacio de trabajo.
- Formato final (Word, PDF) y membrete institucional.
