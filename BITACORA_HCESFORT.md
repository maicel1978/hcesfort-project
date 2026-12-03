# HCESfort — Bitácora operativa y continuidad

Registro cronológico para retomar el proyecto desde la última tarea realmente terminada, sin depender de una conversación ni de un modelo concreto.

## Protocolo de uso

1. Leer INICIO_NUEVA_SESION.md, ESTADO_HCESFORT.md y PLAN_HCESFORT.md.
2. Leer esta bitácora desde la entrada más reciente hasta identificar la última tarea terminada y la siguiente tarea activa.
3. Verificar en GitHub que commits, archivos y artefactos citados siguen existiendo. La bitácora orienta; la evidencia primaria manda.
4. Continuar directamente lo que no requiera intervención del responsable. No reiniciar auditorías ni pedir que repita el contexto.
5. Al terminar un bloque, añadir una entrada y actualizar el estado consolidado si cambió.

Cada entrada distingue hechos realizados, evidencia, estado (Verificado/Pendiente/No demostrado), límites, decisiones, siguiente tarea y la intervención que requiere del responsable. No registrar propuestas como trabajo terminado ni pruebas sin comando, entorno, commit y resultado.

## Continuidad entre modelos

El procedimiento es independiente de ChatGPT, Claude, Arena.ai o Qwen. Cualquier modelo puede continuar leyendo estos documentos y verificando GitHub. Los modelos locales son opcionales para lectura, síntesis y revisión preliminar; no son autoridad de aceptación. No instalar agentes, MCP, bases vectoriales ni automatizaciones solo para conservar contexto: GitHub y esta bitácora bastan para el flujo actual.

No asumir que una aplicación denominada local procesa todo localmente: comprobar conectores, telemetría y herramientas. No enviar microdatos ENGIH a modelos externos. El análisis de datos sensibles se realiza en el entorno autorizado del responsable.

## Protección de datos

- No subir microdatos, identificadores, credenciales, rutas privadas ni datos personales a este repositorio público.
- No enviar microdatos a modelos externos.
- Revisar riesgo de divulgación de celdas pequeñas antes de compartir agregados.
- Si una tarea requiere datos que el modelo no puede ver de forma segura, definir un procedimiento local y pedir solo evidencia mínima no sensible.

---

## Registro cronológico

### 2026-12-03 — F0.1: reconstrucción posterior al handoff

**Estado:** Prácticamente cerrado; queda explícita la limitación de inspección no exhaustiva de ramas.

**Hechos realizados**
- Revisados el estado y plan de coordinación, handoff y roadmap del núcleo, y documentación de aceptación/resultados del adaptador.
- A4 confirmado como aceptación histórica documentada: 53/53 pruebas el 2026-11-21, ejecución asociada al commit 10f77c2; resultados agregados conservados mediante c8fcd78.
- 12c.15 confirmada pendiente. El diff de ad5be7b no incorporó la tabla y el roadmap vigente no la marca como completada.
- La rama claude/awesome-fermi-oxv0vv coincide con main en ambos repositorios. Se compararon algunas ramas adicionales, no todas.
- Actualizado ESTADO_HCESFORT.md.

**Evidencia**
- Núcleo: https://github.com/maicel1978/hcesfort/commit/d6d319fedd15fe9ba117b22145e322cd3a25f0cc
- Adaptador: https://github.com/maicel1978/hcesfort.engih2018/commit/ff797b01ea3b91345afee4d718c45b67001ee4a8
- Resultados A4: https://github.com/maicel1978/hcesfort.engih2018/commit/c8fcd78
- Commit de erratas revisado: https://github.com/maicel1978/hcesfort/commit/ad5be7b6e6d14f7e1f19fdfb52ede8e28feb2ef8
- Estado de coordinación: https://github.com/maicel1978/hcesfort-project/commit/2ae62c63207f2fee0a5434861cb4699952eeb440

**Límites**
- La inspección de ramas no fue exhaustiva.
- No se ejecutaron pruebas R ni se accedió a microdatos en esta revisión.
- A4 es evidencia histórica; no equivale a una nueva ejecución ni a validación científica independiente.

**Decisiones**
- No reabrir F0.1 para una auditoría exhaustiva de ramas salvo que aparezca evidencia concreta de trabajo relevante no integrado.
- Dejar los informes con microdatos reales para revisión pausada del responsable en su entorno autorizado.
- No cerrar la definición de QUINTIL sin fuente documental de la ONE.
- Construir 12c.15 desde los artefactos agregados del adaptador privado, con revisión de divulgación.

**Siguiente tarea prioritaria**
- F1-DOC.1 — Investigar la definición oficial de QUINTIL en documentación de la ONE.
- Criterio de finalización: localizar fuente primaria aplicable a ENGIH 2018, identificar variable y unidad de análisis, y determinar si el quintil es per cápita, por hogar u otra construcción. Si no hay evidencia suficiente, mantenerlo Pendiente y precisar qué falta.
- Preparar en paralelo la especificación de 12c.15 sin publicar valores de celdas pequeñas ni copiar archivos privados al repositorio público.
- No solicitar todavía la revisión de informes: el responsable los verá con calma cuando lo considere oportuno.

**Intervención del responsable**
- Ninguna para la siguiente tarea documental.
- Más adelante deberá revisar localmente los dos informes y compartir observaciones o evidencia no sensible.

---

### 2026-12-03 — Continuación: cierre de F0.1 y F1-DOC.1

**Estado:** F0.1 **Verificado/cerrado** en cuanto a la comparación de ramas actuales. F1-DOC.1 **Parcialmente verificado**: definición conceptual oficial confirmada; correspondencia exacta del campo pendiente.

**Hechos realizados**
- Se compararon todas las ramas actuales devueltas por GitHub contra `main`: 50 ramas de trabajo de `hcesfort` y 17 del adaptador. Ninguna tiene commits exclusivos por delante de `main`; la rama `claude/awesome-fermi-oxv0vv` es idéntica a `main` en ambos repositorios.
- En `analisis_ENGIH2018`, `claude/intelligent-cori-3aev98` está 2 commits por delante y contiene las 21 tablas de etapas A1, su LEEME y el script exportador. El README del adaptador documenta esta rama como fuente histórica de A1 y la decisión de no fusionarla.
- La publicación oficial del BCRD de ENGIH 2018 (marzo de 2020), pp. 52 y 62–63, define los quintiles como quintiles de ingreso corriente mensual per cápita del hogar.
- El análisis original importa `quintil` desde `Sociodemograficas_e_ingresos.xlsx` y comenta que ya venía calculado en la encuesta (`scripts/01_import.R`, alrededor de línea 353). Sin embargo, el informe de factibilidad lo llama «quintil de gasto».
- Se creó la nota de evidencia F1-DOC.1 y la especificación de la tabla 12c.15.

**Evidencia**
- Comparaciones de ramas: GitHub Compare API, base `main` frente a cada rama actual listada en los tres repositorios.
- Publicación oficial ENGIH 2018: https://cdn.bancentral.gov.do/documents/estadisticas/encuesta-de-gastos-e-ingresos/documents/ENGIH_2018.pdf
- Importación original: https://github.com/maicel1978/analisis_ENGIH2018/blob/main/scripts/01_import.R
- Informe de factibilidad original: https://github.com/maicel1978/analisis_ENGIH2018/blob/main/reports/INFORME_factibilidad.qmd
- A1 y procedencia de las tablas: https://github.com/maicel1978/hcesfort.engih2018/blob/main/inst/acceptance/README.md
- Nota de quintil: [docs/F1-DOC-1-QUINTIL-ENGIH2018.md](docs/F1-DOC-1-QUINTIL-ENGIH2018.md)
- Especificación 12c.15: [docs/SPEC-12C15-TABLA-ERRATAS.md](docs/SPEC-12C15-TABLA-ERRATAS.md)
- Actualización del estado: https://github.com/maicel1978/hcesfort-project/commit/5374dc3a1331245d3139352ac6f2b2e5424cf35e

**Límites**
- La definición publicada como quintil de ingreso per cápita está verificada; no se localizó un diccionario/metadato que vincule expresamente el campo de microdatos `quintil` con esa definición. La correspondencia exacta queda **Pendiente**.
- La fuente primaria pública localizada es del BCRD, que publicó los resultados y realizó el levantamiento con colaboración de la ONE; no se encontró una ficha de ONE que documente el nombre del campo.
- No se ejecutaron pruebas R ni se accedió a microdatos.
- La revisión de ramas cubre las ramas actuales devueltas por GitHub el 2026-12-03; no ramas eliminadas ni refs externas.

**Decisiones**
- F0.1 queda cerrado: no se encontró trabajo de desarrollo sin integrar en las ramas actuales del núcleo ni del adaptador.
- No fusionar la rama histórica de A1 en `analisis_ENGIH2018`.
- No etiquetar `QUINTIL` como gasto. La evidencia oficial apunta a ingreso per cápita, pero no cambiar todavía la etiqueta del adaptador hasta confirmar el vínculo exacto del campo.
- Los informes con microdatos quedan para revisión tranquila del responsable; no pedir esa revisión ahora ni transferir microdatos.
- La tabla 12c.15 se construirá solo en el adaptador privado y después de verificar trazabilidad y riesgo de divulgación.

**Siguiente tarea prioritaria**
- F1-DOC.2 — Confirmar el significado exacto del campo `quintil` en el archivo sociodemográfico mediante diccionario de microdatos, metadatos oficiales o confirmación documental del BCRD/ONE.
- Criterio de finalización: evidencia directa que identifique el campo, la variable de ordenamiento y la unidad de análisis. Si no se consigue, conservar la limitación y no afirmar una correspondencia no demostrada.
- En paralelo, preparar la extracción privada de 12c.15 conforme a [SPEC-12C15](docs/SPEC-12C15-TABLA-ERRATAS.md), sin publicar resultados hasta completar la revisión de divulgación.

**Intervención del responsable**
- Ninguna inmediata. Cuando le resulte cómodo, podrá aportar el diccionario/metadato que acompaña a `Sociodemograficas_e_ingresos.xlsx`; no es necesario compartir el archivo de microdatos.

---

## Plantilla para futuras entradas

~~~markdown
### AAAA-MM-DD — ID y nombre de la tarea

**Estado:** Verificado / Pendiente / No demostrado

**Hechos realizados**
- ...

**Evidencia**
- ...

**Límites**
- ...

**Decisiones**
- ...

**Siguiente tarea prioritaria**
- ...
- Criterio de finalización: ...

**Intervención del responsable**
- ...
~~~


### 2026-12-03 — F1-DOC.2: búsqueda documental adicional del campo QUINTIL

**Estado:** Pendiente / No demostrado. La investigación documental se amplió; no se obtuvo el vínculo directo entre el campo y la definición publicada.

**Hechos realizados**
- Releído el script original `scripts/01_import.R`: `quintil` se importa desde `Sociodemograficas_e_ingresos.xlsx`, hoja `Base`; el comentario indica que ya venía calculado en la encuesta. No hay fórmula ni definición de origen en el script.
- Buscada documentación pública de ENGIH 2018 en catálogos y sitios de BCRD/ONE. Se confirmó nuevamente la definición de los quintiles publicados como ingreso corriente mensual per cápita del hogar.
- Se descartaron expresamente como evidencia aplicable los diccionarios encontrados de otras encuestas ONE (ENHOGAR 2018 y ENESIM 2018): no describen el archivo ENGIH.
- Revisada documentación del proyecto que describe la hoja sociodemográfica como registros por persona. Se identificó una comprobación pendiente importante: determinar si `quintil` es constante para todos los miembros del mismo hogar y cómo se asignó.

**Evidencia**
- Script de importación: https://github.com/maicel1978/analisis_ENGIH2018/blob/main/scripts/01_import.R
- Publicación oficial BCRD, ENGIH 2018, secciones I.3.1.1 e I.4.1, pp. 52 y 62–63: https://cdn.bancentral.gov.do/documents/estadisticas/encuesta-de-gastos-e-ingresos/documents/ENGIH_2018.pdf
- Diccionario ONE ENHOGAR 2018 (encuesta distinta; descartado como evidencia de ENGIH): https://www.one.gob.do/catalogo-datos/ENHOGAR/ENHOGAR-2018-Base-SPSS-PUB/Libro%20de%20c%C3%B3digos_Personas_ENH2018.htm
- Diccionario ONE ENESIM 2018 (encuesta distinta; descartado como evidencia de ENGIH): https://www.one.gob.do/catalogo-datos/ENESIM/ENESIM18_Anonimizada/Elegidas_ENESIM18.htm

**Límites**
- No se encontró un diccionario público específico de ENGIH 2018 que documente el campo `quintil`.
- No se accedió al archivo de microdatos ni a su diccionario local; no se ejecutó R ni se inspeccionaron valores.
- No se demuestra la variable exacta de ordenamiento, ponderación, universo, unidad de clasificación ni asignación a personas.
- La definición de la publicación no puede trasladarse automáticamente al campo de microdatos.

**Decisiones**
- Mantener sin cambios la etiqueta/campo en el adaptador hasta obtener evidencia directa.
- No llamar al campo «quintil de gasto».
- Si no aparece documentación directa, describirlo provisionalmente como «quintil suministrado en el archivo de microdatos, definición exacta no documentada» y mantener la limitación explícita.
- No solicitar ni transferir microdatos. Si el responsable tiene el diccionario local, basta compartir el fragmento no sensible que describa el campo.

**Siguiente tarea prioritaria**
- F1-DOC.2 — Obtener evidencia documental directa del campo `quintil` en los materiales locales de entrega de ENGIH 2018 o mediante consulta documental al BCRD/ONE.
- Criterio de finalización: identificar variable de ordenamiento, medida per cápita, unidad/población de referencia, ponderación y regla de asignación a personas/hogares. Si no existe evidencia, documentar formalmente la limitación como aceptada, sin inferir el significado.
- En cuanto se disponga del diccionario, comprobar además que el valor es constante dentro de cada hogar; hacerlo en el entorno autorizado, sin compartir microdatos.

**Intervención del responsable**
- No se requiere compartir microdatos. Para continuar el cierre basta aportar el diccionario/ficha de variables de ENGIH 2018 que acompañó a `Sociodemograficas_e_ingresos.xlsx`, o confirmar que no se dispone de ese material y autorizar una consulta documental al BCRD/ONE.


### 2026-12-03 — F1-DOC.2: ampliación de búsqueda en fuentes oficiales

**Estado:** Pendiente / No demostrado. La búsqueda pública adicional no encontró un diccionario que vincule directamente el campo de microdatos `quintil` con la clasificación publicada.

**Hechos realizados**
- Reabierta la fuente primaria oficial del BCRD, *ENGIH 2018: Principales resultados y síntesis metodológica* (marzo de 2020), y contrastados los apartados pertinentes:
  - La sección I.3.1.1 (p. 52) describe los grupos del 20% de hogares ordenados por ingreso corriente mensual per cápita.
  - La sección I.4.1 (pp. 62–63) vuelve a identificar explícitamente la clasificación como «quintil de ingreso per cápita del hogar» y aclara que cada quintil contiene el 20% de los hogares.
  - La ficha técnica (p. 77) indica que los factores de expansión se calculan a nivel de hogares.
- Se buscaron en los sitios públicos del BCRD y de la ONE diccionarios, metadatos y fichas de microdatos ENGIH 2018. No apareció un diccionario específico que identifique el campo `quintil` del archivo `Sociodemograficas_e_ingresos.xlsx`.
- Se confirmó en el script original que `quintil` se importa desde la hoja `Base` del archivo sociodemográfico; el comentario indica que venía calculado en la encuesta, pero no documenta su fórmula ni la regla de asignación.
- Se examinó también la referencia divulgativa del BCRD de 2018 que habla de quintiles según niveles de recursos/gasto. No sustituye la definición estadística explícita de la publicación metodológica final y no identifica el campo de microdatos; no se usa para resolver la correspondencia.

**Evidencia**
- Publicación oficial BCRD, ENGIH 2018, p. 52 y secciones I.3.1.1/I.4.1, pp. 62–63: https://cdn.bancentral.gov.do/documents/estadisticas/encuesta-de-gastos-e-ingresos/documents/ENGIH_2018.pdf
- Resultado textual de la tabla de la p. 63: quintil de ingreso per cápita del hogar y distribución de hogares/personas: https://cdn.bancentral.gov.do/documents/estadisticas/encuesta-de-gastos-e-ingresos/documents/ENGIH_2018.pdf?v=1594425600131#page=63
- Ficha técnica BCRD, p. 77: https://cdn.bancentral.gov.do/documents/estadisticas/encuesta-de-gastos-e-ingresos/documents/ENGIH_2018.pdf?v=1584030541423#page=77
- Script original de importación: https://github.com/maicel1978/analisis_ENGIH2018/blob/main/scripts/01_import.R
- Nota consolidada: docs/F1-DOC-1-QUINTIL-ENGIH2018.md

**Límites**
- La definición oficial publicada como quintil de ingreso corriente mensual per cápita del hogar está **Verificada**.
- La correspondencia exacta entre esa clasificación publicada y la columna `quintil` del archivo sociodemográfico sigue **No demostrada**.
- La publicación indica clasificación de hogares y ponderadores a nivel de hogares, pero no describe cómo se codificó/trasladó el quintil a cada registro individual del archivo sociodemográfico.
- No se accedió a microdatos ni a archivos locales, no se ejecutó R y no se modificó código.
- La búsqueda pública no demuestra que el diccionario no exista; solo que no se localizó en las fuentes consultadas.

**Decisiones**
- Mantener la etiqueta y el código sin cambios hasta disponer de evidencia directa del campo.
- No describir `quintil` como quintil de gasto. La publicación metodológica final define los quintiles publicados por ingreso corriente mensual per cápita.
- No dar por validada semánticamente la columna importada solo por compartir el nombre o el concepto.
- Mantener separadas la definición conceptual publicada y la identidad del campo de microdatos.

**Siguiente tarea prioritaria**
- F1-DOC.2 — Obtener el diccionario/ficha de variables que acompañó a `Sociodemograficas_e_ingresos.xlsx`, la sintaxis oficial que creó `quintil`, o una confirmación documental del BCRD/ONE que identifique expresamente ese campo.
- Criterio de finalización: evidencia directa del nombre del campo, variable de ordenamiento, medida per cápita, unidad/población de referencia, ponderación y regla de asignación a hogares/personas. Si no existe, registrar la limitación como no resoluble documentalmente y acordar una descripción provisional sin inferir el significado.
- Una vez obtenido el diccionario, verificar en el entorno autorizado que el valor de `quintil` sea constante entre los miembros del mismo hogar. No compartir microdatos.

**Intervención del responsable**
- Para avanzar, basta aportar el diccionario/ficha no sensible que acompañó al archivo o confirmar que no se conserva. No enviar el archivo de microdatos.
