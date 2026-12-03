# HCESfort — Estado del proyecto

**Corte:** 2026-12-03  
**Estado global:** F0.1 reconstrucción documental cerrada, incluida la comparación de las ramas actuales de los tres repositorios técnicos. La reproducción ENGIH aún no está cerrada. La definición conceptual del quintil oficial está documentada, pero la correspondencia exacta con el campo de microdatos `quintil` sigue pendiente. Este estado no certifica validez científica ni estabilidad de una versión liberada.

## 1. Mapa de repositorios

| Repositorio | Función | Visibilidad observada | Estado/observación |
|---|---|---|---|
| [hcesfort](https://github.com/maicel1978/hcesfort) | Núcleo R genérico | Público | Experimental, previo a primera versión y pendiente de revisión externa. |
| [hcesfort.engih2018](https://github.com/maicel1978/hcesfort.engih2018) | Adaptador y aceptación ENGIH 2018 | Privado | La aceptación con microdatos requiere `ENGIH2018_DATA`; no se ejecuta en CI cuando falta. |
| [analisis_ENGIH2018](https://github.com/maicel1978/analisis_ENGIH2018) | Análisis original | Público | Comparador histórico y fuente de decisiones; no es verdad metodológica automática. |
| [hcesfort-project](https://github.com/maicel1978/hcesfort-project) | Coordinación | Público | Fuente persistente de plan, estado y continuidad. |

La visibilidad pública exige revisar cuidadosamente cualquier contenido nuevo antes de publicarlo. No incluir microdatos, resultados identificables, credenciales ni información sensible en este repositorio.

## 2. Reconstrucción F0.1

### Núcleo

- Último commit localizado en `main`: [`d6d319f`](https://github.com/maicel1978/hcesfort/commit/d6d319fedd15fe9ba117b22145e322cd3a25f0cc), del 2026-11-21.
- El handoff del 2026-11-21 enumeraba como pendientes el render/revisión de informes con microdatos reales, la tabla de erratas 12c.15, la definición/fuente del quintil y la procedencia de `GRUPO_REGION`.
- El README mantiene las limitaciones de interpretación: resultados a nivel de hogares, ingesta aparente sin ajuste a ingesta usual y no interpretación como prevalencias de inadecuación.
- El roadmap documenta la preparación de informes y las tareas 12c.14/12c.15. La tabla de erratas 12c.15 continúa sin completarse.

### Adaptador ENGIH 2018

- Último commit localizado en `main`: [`ff797b0`](https://github.com/maicel1978/hcesfort.engih2018/commit/ff797b01ea3b91345afee4d718c45b67001ee4a8), del 2026-11-21.
- **A4 — Verificado históricamente:** el README de [acceptance-results/step2](https://github.com/maicel1978/hcesfort.engih2018/tree/main/acceptance-results/step2) registra la ejecución con microdatos ENGIH del 2026-11-21: 53/53 pruebas superadas en el commit `10f77c2`. Los 23 archivos de resultados agregados se conservaron mediante `c8fcd78`.
- Esta evidencia acredita aquella ejecución documentada; no demuestra por sí sola una nueva ejecución sobre el estado actual ni sustituye la revisión de los informes finales.
- Los resultados conservados son agregados, no microdatos. Algunas colas de revisión pueden contener recuentos pequeños (uno o dos hogares); no reproducir su contenido en el repositorio público.
- La aceptación está condicionada a la disponibilidad local de `ENGIH2018_DATA`; CI no demuestra por sí misma la aceptación con microdatos reales.

### Etiquetas, informes y decisiones pendientes

| Hito | Estado | Evidencia/observación |
|---|---|---|
| A4, aceptación del paso 2 | **Verificado** históricamente | 53/53 en la ejecución documentada del 2026-11-21; resultados agregados conservados. |
| 12c.14a, etiquetas | **Verificado** | Etiquetas bilingües incorporadas. |
| 12c.14b, preparación de informes | **Verificado** | Preparación de informes incorporada en el adaptador. |
| 12c.14c, render con encuesta sintética | **Verificado como documentado** | Los dos informes se probaron con encuesta sintética; no se volvieron a ejecutar en esta revisión. |
| `GRUPO_REGION` | **Verificado** | Texto con cuatro valores: Este, Gran Santo Domingo, Norte o Cibao, Sur. |
| Etiqueta «Quintil de gasto» | **Verificado** | La denominación está incorporada. |
| Naturaleza per cápita/fuente de `QUINTIL` | **Pendiente** | Falta documentación de la ONE que confirme la definición. |
| Render y revisión de ambos informes con microdatos reales | **Pendiente** | Debe ejecutarlo el responsable en su entorno autorizado; no se solicitarán ni copiarán microdatos a servicios externos. |
| 12c.15, tabla de erratas | **Pendiente** | El roadmap vigente no la marca como completada. |

### Comprobación específica de 12c.15

El commit [`ad5be7b`](https://github.com/maicel1978/hcesfort/commit/ad5be7b6e6d14f7e1f19fdfb52ede8e28feb2ef8) puede inducir a pensar, por su mensaje, que la tabla de erratas quedó resuelta. La inspección de su diff mostró cambios en el handoff/roadmap, pero no la incorporación de la tabla. El contenido vigente del roadmap mantiene 12c.15 pendiente. Por tanto, no se considera completada.

### Ramas y alcance de la revisión (comparación completada el 2026-12-03)

Se compararon contra `main` todas las ramas devueltas por el inventario de GitHub en esta revisión:

- **`hcesfort`:** 50 ramas de trabajo comparadas; ninguna está por delante de `main` (ahead = 0). `claude/awesome-fermi-oxv0vv` es idéntica a `main`; las restantes están detrás.
- **`hcesfort.engih2018`:** 17 ramas de trabajo comparadas; ninguna está por delante de `main` (ahead = 0). `claude/awesome-fermi-oxv0vv` es idéntica a `main`; las restantes están detrás.
- **`analisis_ENGIH2018`:** `claude/intelligent-cori-3aev98` está 2 commits por delante de `main`. El diff añade las 21 tablas de etapas de A1, su `LEEME.txt` y el script exportador. El README de aceptación del adaptador documenta expresamente esta rama como fuente histórica de A1 y la decisión de no fusionarla en `main`.

**Conclusión:** no se encontró trabajo de implementación pendiente de integrar en las ramas actuales de los dos repositorios técnicos. La única rama adelantada pertenece al análisis original y contiene evidencia histórica de A1 que debe permanecer separada; no es una rama de desarrollo del paquete. La comparación se refiere a las ramas existentes y devueltas por GitHub el 2026-12-03, no a ramas eliminadas ni a repositorios externos.

## 3. Separación de tipos de evidencia

- **Reproducción histórica:** A4 tiene evidencia documentada de una ejecución con microdatos el 2026-11-21 (53/53).
- **Reproducción pendiente:** falta renderizar y revisar ambos informes finales con microdatos reales.
- **Validación técnica:** los resultados históricos de pruebas/checks no equivalen a una ejecución nueva sobre el estado actual.
- **Validación científica independiente:** no iniciada. La coincidencia con el análisis original no demuestra por sí sola validez metodológica.

## 4. Riesgos y criterios

1. **CI frente a aceptación real:** CI verde no implica que las pruebas de aceptación con microdatos se hayan ejecutado.
2. **Reproducción frente a validez:** reproducir el análisis original no demuestra que sus decisiones sean metodológicamente correctas.
3. **Definiciones sin fuente:** no cerrar la definición de quintiles ni otras decisiones metodológicas sin documentación y justificación.
4. **Resultados agregados sensibles:** revisar el riesgo de divulgación de celdas pequeñas antes de compartir resultados, incluso si no contienen microdatos individuales.
5. **Alcance de ramas:** la inspección no fue exhaustiva; evitar afirmaciones absolutas sobre todo el trabajo no integrado.
6. **Protección de datos:** no copiar microdatos ni credenciales a repositorios públicos o servicios externos.

## 5. Próximos pasos

1. **QUINTIL — correspondencia del campo:** la publicación oficial del BCRD define los quintiles de ENGIH 2018 como quintiles de ingreso corriente mensual per cápita del hogar (secciones I.3.1.1 e I.4.1, pp. 52 y 62–63). El análisis original importa `quintil` ya calculado desde `Sociodemograficas_e_ingresos.xlsx`, pero su informe de factibilidad lo llamó «quintil de gasto». Falta un diccionario o metadato que vincule explícitamente el campo con la clasificación publicada. Mantener la correspondencia exacta como **Pendiente**. Evidencia y evaluación: [F1-DOC.1](docs/F1-DOC-1-QUINTIL-ENGIH2018.md).
2. **Tabla 12c.15:** su especificación está preparada en [SPEC-12C15](docs/SPEC-12C15-TABLA-ERRATAS.md). Construirla desde los archivos agregados de `acceptance-results/step2/` del adaptador privado, comprobando trazabilidad, correspondencia con el informe entregado y riesgo de divulgación. No copiar esos archivos al repositorio público.
3. **Informes reales:** el responsable los revisará en su entorno autorizado cuando pueda hacerlo con calma. No solicitar ni transferir microdatos; revisar después solo artefactos y observaciones no sensibles.
4. **Cierre de reproducción ENGIH:** cuando se hayan revisado los informes, aclarado o documentado la limitación de `QUINTIL` y completado 12c.15, o se haya justificado formalmente cualquier limitación aceptada.
5. **Validación científica independiente:** después, preparar una revisión focalizada de decisiones metodológicas de mayor impacto. No confundirla con reproducción ni con pruebas del software.

No iniciar una nueva implementación mientras no se cierre la reproducción, salvo que la revisión encuentre un defecto que requiera una corrección justificada y trazable.

## 6. Registro de sesión

- 2026-12-03: reconstrucción de estado posterior al handoff; se revisaron documentación del núcleo y del adaptador, resultados de aceptación del paso 2, roadmap y commits pertinentes.
- Se confirmó A4 como aceptación histórica documentada: 53/53 el 2026-11-21; resultados agregados conservados en el adaptador privado.
- Se confirmó que 12c.15 sigue pendiente: el diff de `ad5be7b` no incorpora la tabla y el roadmap vigente no la marca como completada.
- Se registró como pendiente la revisión de los informes con microdatos reales y la correspondencia exacta del campo `QUINTIL`; la definición conceptual oficial como quintil de ingreso per cápita sí quedó verificada.
- Se compararon todas las ramas actuales devueltas por GitHub en los tres repositorios técnicos: 50 ramas de trabajo en `hcesfort`, 17 en el adaptador y la rama histórica de A1 en `analisis_ENGIH2018`. Ninguna rama de los dos repositorios técnicos está por delante de `main`; la rama de A1 está dos commits por delante y su contenido está documentado como evidencia histórica intencionadamente no fusionada.
- Se contrastó la definición de quintiles de la publicación oficial ENGIH 2018 con el uso del campo `quintil` en el análisis original. La definición publicada es ingreso per cápita; la correspondencia exacta del campo aún no tiene diccionario/metadato directo.
- Se crearon `docs/F1-DOC-1-QUINTIL-ENGIH2018.md` y `docs/SPEC-12C15-TABLA-ERRATAS.md` en el repositorio de coordinación.
- No se modificó código de los repositorios técnicos, no se ejecutaron pruebas R y no se accedió ni se copiaron microdatos durante esta revisión.


## Actualización de continuidad — 2026-12-03

F1-DOC.2 fue investigada con el script original y búsquedas documentales públicas adicionales. **Permanece Pendiente / No demostrado**: no se encontró un diccionario público específico de ENGIH 2018 que vincule el campo `quintil` con la definición oficial. Los diccionarios de ENHOGAR y ENESIM localizados pertenecen a otras encuestas y se excluyen como evidencia.

No se accedió a microdatos, no se ejecutó R y no se cambió código ni etiqueta. La siguiente acción requiere el diccionario/ficha local de variables de ENGIH 2018 o una confirmación documental de BCRD/ONE. Cuando exista, comprobar también que el valor del quintil sea constante entre los miembros de cada hogar. Véase [F1-DOC.1](docs/F1-DOC-1-QUINTIL-ENGIH2018.md) y la entrada correspondiente en la bitácora.
