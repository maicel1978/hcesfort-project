# HCESfort — Plan de trabajo y aseguramiento

**Versión:** 0.2-draft  
**Fecha:** 2026-12-03  
**Estado:** plan de coordinación vigente, sujeto a revisión basada en evidencia

## 1. Propósito

Consolidar HCESfort como software científico reproducible, mantenible y defendible ante revisión especializada. El objetivo inmediato es estabilizar y documentar la versión inicial; no ampliar su alcance prematuramente.

## 2. Principios de trabajo

1. La evidencia prevalece sobre las afirmaciones de cualquier persona o IA.
2. Reproducir el análisis original no equivale a demostrar que su metodología es correcta.
3. La validación del software y la validación científica/metodológica son dimensiones distintas.
4. Los cambios serán pequeños, trazables y reversibles.
5. No se integrará código sin especificación proporcional al riesgo, pruebas y revisión.
6. Los microdatos y materiales sensibles permanecerán en entornos autorizados; no se enviarán a modelos externos sin autorización.
7. GitHub será la fuente persistente de verdad; ninguna conversación de IA será el único registro.
8. Los estados se expresarán como **Verificado**, **Pendiente** o **No demostrado**.

## 3. Repositorios y límites

- [`maicel1978/hcesfort`](https://github.com/maicel1978/hcesfort): núcleo genérico del paquete.
- [`maicel1978/hcesfort.engih2018`](https://github.com/maicel1978/hcesfort.engih2018): adaptador y aceptación específica ENGIH 2018.
- [`maicel1978/analisis_ENGIH2018`](https://github.com/maicel1978/analisis_ENGIH2018): análisis original, referencia histórica y fuente para reconstruir decisiones.
- [`maicel1978/hcesfort-project`](https://github.com/maicel1978/hcesfort-project): coordinación, estado, decisiones y especificaciones.

El repositorio de coordinación existe, es público y utiliza la rama `main` (verificación inicial del 2026-12-03). No duplicará código ni datos de los otros repositorios. No contendrá microdatos, credenciales, información personal sensible ni resultados cuya publicación no esté autorizada. Antes de publicar cualquier material nuevo se comprobará que puede hacerse público.

## 4. Responsabilidades

- **Responsable científico y mantenedor (Maicel):** decisiones científicas finales, priorización, programación cuando aporte valor, comprobaciones independientes y aceptación de cambios.
- **Coordinación/arquitectura (ChatGPT u otra IA):** estructurar tareas, preparar especificaciones, cuestionar decisiones, comprobar coherencia y mantener continuidad documental.
- **Implementación (modelos disponibles en Arena.ai):** cambios acotados, pruebas, documentación y evidencias técnicas.
- **Revisión independiente (otro modelo de Arena.ai o Qwen local):** buscar defectos, casos límite y desviaciones sin depender de la conclusión del implementador.
- **Apoyo local (Qwen 3.5 9B en LM Studio):** lectura, síntesis, revisión preliminar y scripts auxiliares. No será autoridad única para aceptar resultados.
- **Especialistas humanos externos:** revisión metodológica o técnica cuando la cuestión lo requiera. La revisión de IA no sustituye la revisión experta.

Una misma herramienta puede asumir distintos perfiles en sesiones separadas. La independencia se juzgará por el procedimiento y la evidencia, no por el número de modelos.

## 5. Método de desarrollo: SDD ligero y basado en riesgo

Toda tarea que cambie cálculos, contratos, estructuras, resultados o comportamiento público tendrá una especificación breve con:

1. Problema y objetivo.
2. Comportamiento esperado.
3. Entradas, salidas, unidades y supuestos relevantes.
4. Límites y comportamientos que no deben cambiar.
5. Criterios de aceptación comprobables.
6. Pruebas y evidencia requerida.

Cambios editoriales triviales no necesitan una especificación formal. La profundidad de especificación y revisión será proporcional al riesgo científico y técnico.

## 6. Ciclo de cambio

1. Acordar la especificación.
2. Implementar en una rama separada.
3. Ejecutar pruebas relevantes y registrar entorno/commit.
4. Revisar el cambio desde una perspectiva independiente.
5. Realizar comprobación humana y científica cuando corresponda.
6. Aceptar, rechazar o devolver para corrección.
7. Integrar y actualizar el estado.

Ningún agente debe integrar por sí mismo un cambio en la rama estable. No se aceptará una prueba como ejecutada sin evidencia verificable.

## 7. Ruta por fases

### Fase 0 — Reconstrucción y congelación del estado
Inventariar documentos y evidencias de los tres repositorios técnicos; identificar commits, ramas, resultados, decisiones y cambios posteriores al último handoff. No modificar código.

**Salida:** estado de partida verificable y lista priorizada de incertidumbres.

### Fase 1 — Cierre de la reproducción ENGIH
Comprobar la ejecución de aceptación con el entorno y microdatos autorizados; revisar los informes renderizados; aclarar decisiones pendientes y completar la tabla de erratas.

**Salida:** reproducción documentada, informes revisados y discrepancias explicadas.

### Fase 2 — Validación científica independiente
Seleccionar procedimientos de mayor impacto; contrastar cálculos con métodos independientes y casos trazables. Priorizar según riesgo, no por número de funciones.

**Salida:** matriz de validación con método, resultado, evidencia, limitaciones y revisor.

### Fase 3 — Calidad del paquete y documentación
Completar documentación de usuario, viñetas y experiencia de instalación/uso; evaluar estándares de paquetes R y brechas para revisión externa.

**Salida:** versión candidata documentada y brechas de calidad priorizadas.

### Fase 4 — Revisión especializada
Solicitar revisiones enfocadas en preguntas concretas de software, estadística, nutrición y encuestas de hogares, según corresponda. Separar revisión de IA de revisión humana experta.

**Salida:** observaciones clasificadas, respuestas y decisiones justificadas.

### Fase 5 — Correcciones y liberación
Corregir hallazgos aceptados, repetir pruebas/regresión, documentar limitaciones y decidir si procede preparar envío a CRAN, rOpenSci o JOSS.

**Salida:** versión candidata defendible y expediente de evidencia.

Las fases pueden solaparse cuando una revisión temprana evite trabajo costoso. No se avanzará por calendario si faltan criterios de salida.

## 8. Preparación para estándares externos

- **rOpenSci:** utilizar sus estándares como referencia de calidad y valorar una revisión formal cuando el paquete y su documentación estén maduros.
- **CRAN:** mantener una lista progresiva de requisitos técnicos, legales, de portabilidad y mantenimiento. La aceptación en CRAN no certifica validez metodológica.
- **JOSS:** evaluar elegibilidad editorial, contribución científica, historia de desarrollo público, documentación, pruebas y reproducibilidad. No se asumirá que cumplir CRAN implica cumplir JOSS.

Estos destinos son objetivos de preparación independientes, no una secuencia obligatoria.

## 9. Criterios de cierre de una tarea

Una tarea se considera aceptada cuando:
- cumple los criterios de su especificación;
- las pruebas pertinentes se ejecutaron y su evidencia está disponible;
- los hallazgos de revisión están resueltos o explícitamente aceptados como limitaciones;
- no quedan cambios sin explicar;
- el estado y, si procede, las decisiones se actualizaron.

## 10. Regla de continuidad

Al cerrar cada sesión se actualizará `ESTADO_HCESFORT.md` con:
- qué se hizo;
- qué evidencia se obtuvo;
- qué quedó sin comprobar;
- decisiones tomadas;
- siguiente tarea concreta;
- contexto mínimo que necesita la siguiente sesión.

Este plan se revisará cuando la evidencia o el alcance lo exijan, no por rutina.
