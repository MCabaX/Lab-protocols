# Prototipos de SOP

SOPs de prueba, **no validados y no aprobados**. Sirven para ajustar el formato y el flujo de trabajo antes de generar los SOPs definitivos. Ninguno se usa en el laboratorio.

## Cómo se generaron

Siguiendo las reglas del skill `sop-gxp-bilingue` de Mauricio (`.claude/skills/SKILL.md`), pero **sin sus herramientas** (`tools/`: esquema JSON, validador, generador de HTML), que no están en el repositorio. Por eso:

- La fuente es Markdown bilingüe, no el JSON + HTML que define el skill.
- No se corrieron el validador ni el chequeo mecánico de equivalencia entre español e inglés.
- El skill declara que la extracción de `.pdf` está "sin resolver"; el texto se extrajo leyendo los PDF directamente.

Cuando esté la carpeta `tools/` completa, hay que regenerar estos SOPs en el formato del skill.

## Reglas que sí se respetaron

- Nada inventado: lo que el protocolo original no dice queda como `{{PC:...}}`.
- Los errores y contradicciones del original se reproducen y se marcan con `{{REVISAR:...}}`, no se corrigen en silencio.
- Español e inglés dicen lo mismo, con los mismos valores.
- Versión 0.1, estado borrador, autor/revisor/aprobador vacíos.

## Verificación

Cada SOP lo revisó un agente verificador independiente, con contexto limpio, que leyó **solo** el protocolo original y el SOP. A cada verificador se le entregó una copia con un error plantado a propósito; si no lo encontraba, su verificación no valía.

Esa verificación **no reemplaza la revisión humana**: falta confirmar el régimen GxP, decidir qué huecos se completan y leer a mano las advertencias y negaciones en ambos idiomas.
