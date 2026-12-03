# Inicio de sesión — HCESfort

**Instrucción general para cualquier sesión, modelo o colaborador autorizado:** continúa el proyecto desde su último estado registrado. No inicies una auditoría nueva ni pidas al responsable que repita el contexto.

## Protocolo de arranque obligatorio

1. Lee este archivo, README.md, PLAN_HCESFORT.md, ESTADO_HCESFORT.md y BITACORA_HCESFORT.md.
2. En la bitácora, identifica la última tarea realmente terminada y la siguiente tarea prioritaria.
3. Comprueba el estado actual de GitHub: rama, commits y documentos relevantes. La bitácora orienta; los repositorios y artefactos son la evidencia.
4. Contrasta la tarea activa con el estado consolidado. Si ya está resuelta, no la repitas: registra evidencia y pasa a la siguiente.
5. Continúa directamente el trabajo que no requiera intervención del responsable. Pregunta solo cuando falte una decisión científica, autorización o acción en su entorno local.
6. Evita mensajes de progreso vacíos. Comunica hallazgos útiles y registra checkpoints al cerrar bloques.
7. Antes de terminar, actualiza BITACORA_HCESFORT.md y, si cambió el estado, ESTADO_HCESFORT.md. Deja una siguiente tarea concreta y su criterio de finalización.

## Si la conversación se interrumpe

No hace falta reconstruir ni redactar un handoff largo. En la siguiente sesión basta con decir:

> Continúa HCESfort desde la bitácora. Lee las instrucciones y retoma la última tarea pendiente.

El modelo debe ejecutar el protocolo y continuar, no limitarse a resumir ni preguntar qué se estaba haciendo.

## SDD ligero

Para cambios que afecten cálculos, contratos, estructuras, resultados o comportamiento público, definir: objetivo, problema, comportamiento esperado, entradas/salidas/unidades/supuestos, qué no debe cambiar, criterios de aceptación, pruebas/evidencia y riesgo científico/técnico. No imponer esta ficha completa a tareas editoriales triviales.

## Reglas no negociables

- La evidencia prevalece sobre la explicación de cualquier IA.
- Distinguir reproducción histórica, validación técnica y validación científica.
- Usar los estados Verificado, Pendiente y No demostrado.
- No declarar pruebas sin comando, entorno, commit y resultado.
- No modificar código ni ejecutar pruebas sin necesidad justificada.
- No aceptar que un modelo apruebe su propio cambio solo por su explicación.
- No cerrar decisiones metodológicas sin fuente o justificación.
- No enviar microdatos ENGIH ni información sensible a modelos externos.
- No publicar microdatos, credenciales, resultados identificables o agregados sensibles en el repositorio público.
- No multiplicar agentes, MCP, automatizaciones o infraestructura por el mero hecho de conservar contexto.

## Uso opcional de modelos locales y externos

La continuidad no depende de un modelo concreto. ChatGPT, Claude, Arena.ai o Qwen en LM Studio pueden leer estos documentos y continuar.

- Un modelo local puede ayudar con lectura, síntesis, coherencia y revisión preliminar.
- Antes de procesar material sensible, verificar que el procesamiento, conectores, telemetría y herramientas sean realmente locales y estén autorizados.
- No enviar microdatos a Arena.ai, ChatGPT ni otros servicios externos.
- Un segundo modelo puede realizar una revisión adversarial puntual; no es necesario usar varios modelos en cada tarea.
- La aceptación científica y metodológica corresponde al responsable y, cuando proceda, a especialistas humanos.

## Cierre de sesión

1. Registrar hechos y evidencia en BITACORA_HCESFORT.md.
2. Actualizar ESTADO_HCESFORT.md si cambió el estado.
3. Registrar decisiones duraderas en el plan o documento de decisiones, no solo en el chat.
4. Dejar una sola siguiente tarea prioritaria, su criterio de finalización y las intervenciones requeridas al responsable.
