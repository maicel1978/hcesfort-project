# HCESfort — Estado del proyecto

**Corte:** 2026-12-03  
**Estado global:** F0.1 reconstrucción documental prácticamente cerrada, con una limitación explícita en la inspección de ramas. La reproducción ENGIH aún no está cerrada. Este estado no certifica validez científica ni estabilidad de una versión liberada.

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

### Ramas y alcance de la revisión

- La rama `claude/awesome-fermi-oxv0vv` coincide con `main` en ambos repositorios.
- Se compararon algunas ramas adicionales; las consultadas no mostraron commits exclusivos por delante de `main`.
- **No se inspeccionaron exhaustivamente todas las ramas.** No se afirma que no exista trabajo aislado o no integrado en otras ramas. Esta limitación queda registrada y no invalida los hechos verificados en `main`.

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

1. **Render y revisión de informes reales:** el responsable ejecuta ambos informes en su entorno autorizado; después se revisan los artefactos y sus resultados, sin transferir microdatos.
2. **Definición del quintil:** localizar documentación de la ONE que aclare la construcción y unidad de análisis de `QUINTIL`; mantenerlo abierto hasta contar con fuente.
3. **Tabla 12c.15:** construirla a partir de los archivos de `acceptance-results/step2/`, comprobando contenido y riesgo de divulgación de celdas pequeñas. No copiar esos archivos al repositorio público.
4. **Cierre de reproducción ENGIH:** solo cuando se hayan revisado los informes reales, aclarado la definición del quintil y completado la tabla de erratas, o documentado formalmente cualquier limitación aceptada.
5. **Transición a validación científica independiente:** preparar revisión de decisiones metodológicas de mayor impacto; no confundirla con reproducción ni con pruebas del software.

No iniciar una nueva implementación mientras no se cierre la reproducción, salvo que la revisión encuentre un defecto que requiera una corrección justificada y trazable.

## 6. Registro de sesión

- 2026-12-03: reconstrucción de estado posterior al handoff; se revisaron documentación del núcleo y del adaptador, resultados de aceptación del paso 2, roadmap y commits pertinentes.
- Se confirmó A4 como aceptación histórica documentada: 53/53 el 2026-11-21; resultados agregados conservados en el adaptador privado.
- Se confirmó que 12c.15 sigue pendiente: el diff de `ad5be7b` no incorpora la tabla y el roadmap vigente no la marca como completada.
- Se registró como pendiente el render/revisión de los informes con microdatos reales y la definición documentada de `QUINTIL`.
- Se comparó la rama del handoff con `main` y algunas ramas adicionales; la revisión de ramas no fue exhaustiva.
- No se modificó código de los repositorios técnicos, no se ejecutaron pruebas R y no se accedió ni se copiaron microdatos durante esta revisión.
