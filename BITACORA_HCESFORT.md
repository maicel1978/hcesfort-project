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
