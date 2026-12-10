---
name: sop-gxp-bilingue
description: Convierte un borrador de laboratorio (protocolo, pasos de un experimento o uso de un equipo) en un SOP alineado a GxP, bilingüe es/en, como HTML editable con chequeo de equivalencia entre idiomas y un informe aparte. Usar cuando se pida convertir un borrador .doc/.docx/.txt en SOP, armar un SOP GxP, regenerar el HTML de un SOP o verificar un SOP contra su borrador.
---

# SOP GxP bilingüe (CRIP-CIMeT_GxP)

Convierte un borrador en `sops/<id>.json` (la fuente), y de ese JSON salen el HTML bilingüe y el informe. Es una ayuda de redacción alineada a GxP, **no un sistema validado** (21 CFR Part 11). Hablá en español.

## Reglas que no se negocian
- **No inventar.** Lo que el borrador no dice queda como `{{PC:...}}`. Nunca completes seguridad, EPP, bioseguridad ni valores de memoria.
- **No corregir en silencio** errores o datos cortados del borrador: reproducí lo que dice, marcá `{{PC}}` y anotá en `notas_para_revisor`.
- **Español e inglés dicen exactamente lo mismo**: mismos números, unidades, marcadores y pasos.
- **Nunca marques un SOP como aprobado o vigente.** Sale siempre en borrador 0.x con autor, revisor y aprobador vacíos. La versión 1.0 la declara una persona tras la aprobación en el sistema de calidad externo.
- **No marques una fuente como verificada ni un régimen como confirmado.** Eso lo hace una persona.
- Si el usuario no dijo que quiere agentes, no los lances. Si querés proponer uno (por ejemplo para verificar), preguntá antes.

## Preparar la carpeta de trabajo
Los scripts toman como raíz la carpeta que contiene `tools/`. Copiá la carpeta `tools/` de este skill a la raíz del proyecto de trabajo y creá `extraccion/`, `sops/` y `html/` ahí. Los borradores originales (`.doc`, `.docx`) **no** se guardan en el repo: son material no publicado.

## Flujo
1. **Extraer el texto.**
   - `.doc`: leelo con `antiword` y guardá la salida cruda en `extraccion/<id>_raw.txt`.
   - Pasá la salida por la puerta: `powershell -NoProfile -File tools\puerta_extraccion.ps1 -Entrada extraccion\<id>_raw.txt -Salida extraccion\<id>.txt -Reporte extraccion\<id>_sospechosos.md`. Decodifica cp1252, normaliza saltos de línea, recupera la fuente Symbol de Word (por ejemplo `IFNγ`) y lista cada carácter no ASCII.
   - **Mostrale al usuario el reporte de sospechosos** (µ, º, ", etc.) para que confirme los que alteran un valor o una unidad.
   - `.docx`: la puerta acepta texto UTF-8 con `-Utf8`, pero este skill **no trae un extractor de `.docx`**. Hay que sacar el texto de `word/document.xml` por otro medio y avisar al usuario.
   - `.pdf`: sin resolver.
2. **Convertir.** Leé `tools/ESQUEMA.md` completo (es el contrato del JSON y de cómo tratar lo que falta). Escribí `sops/<id>.json`. Cada oración del volcado tiene que quedar en el `origen` de un ítem o en `descartado` con motivo.
3. **Validar** hasta ver "OK: sin errores": `powershell -NoProfile -File tools\validar.ps1 -Json sops\<id>.json`.
4. **Generar:** `powershell -NoProfile -File tools\generar.ps1 -Json sops\<id>.json` produce `html\<id>.html` (SOP editable) y `html\<id>_informe.html` (huecos, descartes y tabla borrador → SOP). Los HTML se regeneran, no se editan a mano.
5. **Revisión humana**, que no se delega:
   - confirmar el régimen propuesto (GLP, GMP, GCP u otro; es ambiguo si hay más de uno razonable);
   - decidir qué hueco se completa y cuál se deja;
   - leer a mano advertencias y negaciones en es y en.
6. **Probar el HTML** en Edge headless (`--dump-dom`, `--screenshot`, `--print-to-pdf`), lanzándolo con `Start-Process -Wait`.

## Cómo tratar lo que falta
- Responsabilidades, alcance, seguridad, registros y referencias que el borrador no define van como `{{PC:...}}`, sin inventar cargos ni riesgos.
- `{{SUG:valor|fuente}}` solo si podés citar una fuente concreta e identificable. Una persona acepta o borra cada sugerencia. Ante la duda, `{{PC:...}}`.
- Un dato que una persona completa a mano **todavía no tiene dónde registrarse** en el esquema (`proc` solo admite `del-borrador`, `inferido` y `redactado`). No lo pongas como `del-borrador`: falsearía la procedencia.

## Verificar un SOP (verificador independiente)
Quien verifica no puede ser quien convirtió, y arranca con contexto limpio (sesión nueva).
- Lee **solo** el borrador, el volcado de `extraccion/` y el texto renderizado (`tools\texto_renderizado.ps1 -Html html\<id>.html -Salida <archivo>`). No abre `sops/`, `html/` ni `tools/`.
- Busca pasos inventados u omitidos, valores distintos al borrador (también los que son iguales en es y en), diferencias de sentido, y advertencias y negaciones alteradas. Cita evidencia de ambos textos.
- No corrige: reporta.
- Quien lanza la verificación planta al menos un error que el chequeo mecánico no ve (por ejemplo un valor cambiado igual en es y en, o un paso borrado en ambos idiomas) y comprueba que el verificador lo encuentra. Si no, esa verificación no vale.

## Límites (decilos cuando importe)
- El chequeo es/en compara números, números con unidad, marcadores y bloques vacíos. **No** verifica el sentido ni las negaciones, y no detecta un paso borrado en ambos idiomas.
- Los nombres del registro de cambios los declara quien edita y no son firma electrónica.
- Antes de la versión 1.0 no se registra ningún cambio.
- Scripts en PowerShell 5.1: los que tengan acentos o símbolos se guardan en UTF-8 con BOM, y ninguna función se llama `H` (es alias de `Get-History`).

## Archivos de este skill
- `tools/ESQUEMA.md`: contrato del JSON y reglas de equivalencia.
- `tools/puerta_extraccion.ps1`, `tools/validar.ps1`, `tools/generar.ps1`, `tools/plantilla.html`, `tools/texto_renderizado.ps1`.
- `guias/`: material de equipo, solo de referencia. `ROLES.md` (tres roles y sus agentes), `ENTRENAMIENTO.md` y `entrenamiento/` (ejercicio de a tres con Claude y pasos de GitHub). Sus rutas (`sops/`, `tools/`, etc.) son las del proyecto de trabajo, no las de esta carpeta.
