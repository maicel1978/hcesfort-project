# F1-DOC.1 — Definición de QUINTIL en ENGIH 2018

**Fecha de revisión:** 2026-12-03  
**Estado:** Evidencia conceptual verificada; correspondencia exacta del campo pendiente.

## Pregunta

¿La variable `quintil` que el análisis original importa desde `Sociodemograficas_e_ingresos.xlsx` representa un quintil de gasto, un quintil de ingreso per cápita u otra clasificación?

## Evidencia primaria localizada

El informe oficial **Encuesta Nacional de Gastos e Ingresos de los Hogares (ENGIH) 2018: Principales resultados y síntesis metodológica**, publicado por el Banco Central de la República Dominicana en marzo de 2020, con colaboración de la ONE en el levantamiento, describe explícitamente:

- En la sección I.3.1.1, página 52, los grupos del 20% de hogares ordenados por el **ingreso corriente mensual per cápita**.
- En la sección I.4.1, página 62, la comparación de gasto e ingreso por quintil de ingreso corriente mensual per cápita del hogar.
- En la tabla de la página 63, la etiqueta **«Quintil de ingreso per cápita del hogar»**.

Fuente oficial: https://cdn.bancentral.gov.do/documents/estadisticas/encuesta-de-gastos-e-ingresos/documents/ENGIH_2018.pdf

## Evidencia del análisis original

En `maicel1978/analisis_ENGIH2018`:

- `scripts/01_import.R`, alrededor de la línea 353, importa `quintil` desde la hoja `Base` de `Sociodemograficas_e_ingresos.xlsx`; el comentario del autor indica que la variable ya venía calculada en la encuesta.
- `reports/INFORME_factibilidad.qmd`, alrededor de las líneas 224 y 1014, la describe como «quintil de gasto».

Referencias:
- https://github.com/maicel1978/analisis_ENGIH2018/blob/main/scripts/01_import.R
- https://github.com/maicel1978/analisis_ENGIH2018/blob/main/reports/INFORME_factibilidad.qmd

## Evaluación

| Afirmación | Estado | Fundamento |
|---|---|---|
| La publicación oficial de ENGIH 2018 usa quintiles de ingreso corriente mensual per cápita del hogar | **Verificado** | Informe BCRD, secciones I.3.1.1 y I.4.1, pp. 52 y 62–63 |
| El análisis original importa `quintil` ya calculado en la encuesta | **Verificado** | `scripts/01_import.R` |
| El informe de factibilidad del análisis original lo llamó «quintil de gasto» | **Verificado** | `reports/INFORME_factibilidad.qmd` |
| El campo `quintil` del archivo de microdatos es exactamente el quintil publicado de ingreso per cápita | **No demostrado todavía** | No se localizó en esta revisión un diccionario/ficha de microdatos que vincule explícitamente el nombre del campo con la definición publicada |

## Conclusión operativa

La denominación «Quintil de gasto» no está respaldada por la publicación oficial localizada y entra en conflicto con la clasificación que el BCRD presenta para ENGIH 2018. La denominación oficial publicada es «Quintil de ingreso per cápita del hogar».

**No cambiar todavía la etiqueta ni cerrar la decisión de forma automática.** Antes, obtener una evidencia directa de la correspondencia del campo `quintil` en el archivo sociodemográfico: diccionario de variables, metadatos entregados con los microdatos o confirmación documental del BCRD/ONE. Si no existe esa evidencia, mantener explícita la limitación y no afirmar que el campo ha sido validado semánticamente.

La fuente pública encontrada es del BCRD, institución que publicó los resultados y realizó el levantamiento con colaboración de la ONE. No se localizó en esta búsqueda una ficha de la ONE que identifique el campo `quintil` del archivo de microdatos.


## Ampliación de la investigación — F1-DOC.2 (2026-12-03)

Se revisaron de nuevo el script de importación original y las fuentes públicas localizables de BCRD/ONE:

- `scripts/01_import.R` importa `quintil` directamente desde la hoja `Base` de `Sociodemograficas_e_ingresos.xlsx`. El comentario dice que ya venía calculado en la encuesta. El script no muestra la fórmula, variable de ordenamiento, unidad usada para formar los quintiles ni la regla para asignarlos a cada persona/hogar.
- La publicación del BCRD identifica expresamente la clasificación publicada como quintil de ingreso corriente mensual per cápita del hogar (secciones I.3.1.1 e I.4.1, pp. 52 y 62–63). Esto confirma el concepto de la publicación, pero no enlaza por nombre el campo del archivo de microdatos.
- La búsqueda en los catálogos públicos de ONE no localizó un diccionario específico de ENGIH 2018 que documente ese campo. Aparecieron diccionarios de otras encuestas (por ejemplo, ENHOGAR 2018 y ENESIM 2018); no son evidencia transferible al archivo ENGIH y no deben usarse para completar el significado de `quintil`.
- La documentación de trabajo del proyecto describe la hoja sociodemográfica como registros por persona. Si el campo se conserva en esa tabla, debe verificarse que representa una clasificación del hogar y que es constante entre sus miembros; la unidad de almacenamiento de una variable no demuestra por sí sola su unidad conceptual.

### Resultado de F1-DOC.2

**Estado: Pendiente / No demostrado.** La evidencia pública refuerza que la etiqueta oficial del indicador publicado es «quintil de ingreso per cápita del hogar», pero no prueba que el campo importado `quintil` sea exactamente esa variable.

Para cerrar se necesita al menos uno de estos elementos:
1. diccionario o ficha técnica entregada junto con los microdatos ENGIH 2018 que identifique el campo `quintil`;
2. sintaxis o programa oficial que genere esa variable y documente el ingreso usado, el cálculo per cápita, la población de referencia, la ponderación y el tratamiento de empates;
3. confirmación documental del BCRD/ONE que vincule el nombre del campo con la clasificación publicada.

No se debe calcular de nuevo ni renombrar el campo por inferencia. Si no se consigue documentación directa, la salida correcta será conservar la limitación semántica y describir la variable como «quintil suministrado en el archivo de microdatos, definición exacta no documentada».
