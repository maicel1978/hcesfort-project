# HCESfort — Estado del proyecto

**Corte:** 2026-12-03  
**Estado global:** Reconstrucción inicial; no es una certificación de estabilidad ni de validez científica.

## 1. Mapa de repositorios

| Repositorio | Función | Visibilidad observada | Estado/observación |
|---|---|---|---|
| [hcesfort](https://github.com/maicel1978/hcesfort) | Núcleo R genérico | Público | README lo declara experimental y previo a primera versión. |
| [hcesfort.engih2018](https://github.com/maicel1978/hcesfort.engih2018) | Adaptador y aceptación ENGIH 2018 | Privado | Las pruebas de aceptación requieren `ENGIH2018_DATA`; se omiten en CI si no está configurada. |
| [analisis_ENGIH2018](https://github.com/maicel1978/analisis_ENGIH2018) | Análisis original | Público | Referencia histórica, fuente de decisiones y comparador; no es verdad metodológica automática. |
| [hcesfort-project](https://github.com/maicel1978/hcesfort-project) | Coordinación | Público | Repositorio creado; rama `main`. Contiene plan, estado e instrucciones de continuidad. |

La visibilidad y la rama del repositorio de coordinación se comprobaron el 2026-12-03. La visibilidad pública exige revisar cuidadosamente cualquier contenido nuevo antes de publicarlo.

## 2. Hechos comprobados en esta revisión

### Repositorio de coordinación
- Existe en GitHub como `maicel1978/hcesfort-project`.
- La rama observada es `main`.
- Antes de esta actualización contenía `PLAN_HCESFORT.md`, `ESTADO_HCESFORT.md` e `INICIO_NUEVA_SESION.md`.
- Esta actualización corrige la referencia obsoleta a que el repositorio estaba por crear y añade un README de navegación.

### Núcleo
- El README describe HCESfort como paquete experimental, anterior a su primera liberación y pendiente de revisión externa.
- El README declara limitaciones importantes de interpretación: resultados a nivel de hogares, ingesta aparente sin ajuste a ingesta usual y uso como cifras de cribado/comparación de escenarios, no como prevalencias de inadecuación.
- El README remite a `docs/roadmap.md` y `docs/specification.md`.

Fuentes:
- https://github.com/maicel1978/hcesfort
- https://github.com/maicel1978/hcesfort/blob/main/docs/roadmap.md
- https://github.com/maicel1978/hcesfort/blob/main/docs/specification.md

### Adaptador
- No incluye microdatos.
- La aceptación se ejecuta cuando `ENGIH2018_DATA` está configurada; el README indica que en CI se omite cuando no está configurada.
- El procedimiento documentado compara etapas y genera resultados de comparación y `sessionInfo()`.

Fuente:
- https://github.com/maicel1978/hcesfort.engih2018

### Análisis original
- Contiene una cadena reproducible de análisis, informes y manual técnico.
- Su README documenta cifras de control y procedimientos para reproducir el análisis.
- Debe utilizarse como comparador histórico y fuente documental, no como patrón infalible.

Fuente:
- https://github.com/maicel1978/analisis_ENGIH2018

### Handoff del 21-11-2026
El `docs/handoff.md` del núcleo indica que quedaban por hacer, entre otros:
- renderizar y revisar los informes con microdatos reales;
- completar la tabla de erratas;
- aclarar la definición/fuente del quintil de gasto;
- documentar la procedencia de `GRUPO_REGION`.

**Importante:** son pendientes declarados en ese handoff, no necesariamente pendientes actuales. Debe comprobarse si hubo cambios posteriores.

Fuente:
- https://github.com/maicel1978/hcesfort/blob/main/docs/handoff.md

## 3. No demostrado todavía

- Que los hitos A1–A4 estén respaldados por toda la evidencia primaria necesaria.
- Que la aceptación completa del adaptador se haya ejecutado recientemente con los microdatos autorizados.
- Que ambos informes finales hayan sido revisados por el responsable con microdatos reales.
- Que las decisiones del quintil de gasto y `GRUPO_REGION` hayan sido resueltas después del handoff.
- Que la metodología haya recibido validación científica independiente.
- Que el paquete esté listo para CRAN, rOpenSci o JOSS.
- Que las pruebas reportadas históricamente correspondan al estado actual de las ramas principales.

## 4. Riesgos/prioridades iniciales

1. **Desfase documental:** los handoffs y roadmaps pueden no reflejar cambios posteriores.
2. **Confusión CI/aceptación:** CI verde no implica que la aceptación con microdatos haya corrido.
3. **Reproducción vs validez:** coincidencia con el análisis original no demuestra corrección metodológica.
4. **Decisiones sin fuente:** no cerrar decisiones sobre quintiles, regiones, denominadores o umbrales sin fuente y justificación.
5. **Contexto sensible:** no copiar microdatos ni credenciales a repositorios de coordinación o servicios externos.

## 5. Siguiente tarea

**Tarea F0.1 — Reconstruir el estado posterior al handoff del 21-11-2026.**

- Revisar el historial de commits de `hcesfort` y `hcesfort.engih2018` desde el handoff.
- Identificar documentos nuevos o modificados que cambien el estado de tareas 12c, informes, erratas y aceptación.
- Revisar la hoja de ruta del adaptador y los resultados de aceptación disponibles.
- Registrar cada hito como Verificado, Pendiente o No demostrado, con enlace a evidencia.
- No ejecutar cambios de código ni declarar pruebas ejecutadas durante esta tarea.

**Criterio de aceptación:** se puede señalar, para cada pendiente del handoff, el documento/commit/evidencia que demuestra su resolución o mantenerlo explícitamente abierto.

## 6. Registro de sesión

- 2026-12-03: revisión inicial de README del núcleo, adaptador y análisis original, además del handoff y roadmap del núcleo.
- 2026-12-03: se creó el repositorio público de coordinación; se verificaron su existencia y rama `main`.
- 2026-12-03: se actualizaron este estado y el plan para reflejar el repositorio real; se añadió un README de navegación.
- No se modificó código de los repositorios técnicos.
- No se ejecutaron pruebas de R ni se accedió a microdatos durante esta sesión.
