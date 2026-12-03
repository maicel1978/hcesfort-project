# Especificación 12c.15 — Tabla de erratas ENGIH 2018

**Fecha:** 2026-12-03  
**Estado:** Especificación de trabajo; no es una tabla de resultados ni autoriza su publicación.

## Objetivo

Documentar de forma trazable las diferencias entre las cifras del informe analítico entregado originalmente y las cifras del análisis corregido que produce HCESfort, utilizando los resultados agregados conservados en `acceptance-results/step2/` del repositorio privado `hcesfort.engih2018`.

La tabla no debe presentar una comparación híbrida ni atribuir al paquete cifras que no procedan de la corrida de aceptación documentada.

## Fuente y contrato de datos

El README de `acceptance-results/step2/` documenta:

- Corrida de aceptación del paso 2 realizada por el responsable sobre microdatos ENGIH 2018 el 2026-11-21.
- Adaptador en el commit `10f77c2`.
- Resultado: 53/53 pruebas superadas.
- Archivos agregados conservados mediante el commit `c8fcd78`.
- Los 18 archivos `step2_<id>.csv` contienen, para cada etapa o sensibilidad, cifras nacionales antes y después: `bloque`, `etapa`, `medida`, `old`, `new`, `difference`, `change`.

README de la fuente: https://github.com/maicel1978/hcesfort.engih2018/blob/main/acceptance-results/step2/README.md

## Requisitos de la tabla

1. Comparar la cifra original con la cifra corregida final, sin confundir cambios intermedios con el resultado final.
2. Identificar cada resultado mediante bloque, etapa y medida; mantener unidades y denominadores.
3. Mostrar valor original, valor corregido, diferencia absoluta y cambio relativo solo cuando este último sea matemáticamente interpretable.
4. Conservar la precisión publicada por el informe y evitar redondeos que oculten cambios relevantes.
5. Añadir una explicación breve para los cambios que modifican la interpretación sustantiva; no inventar explicaciones causales.
6. Distinguir una corrección de cálculo de una sensibilidad metodológica (por ejemplo, E8); no mezclar ambas como si fueran el mismo tipo de errata.
7. Incorporar referencia al error/decisión correspondiente (E1–E30, P242, etc.) solo cuando la relación esté documentada.
8. Si una medida no cambia, decidir explícitamente si se omite de la tabla principal o se conserva en un anexo de auditoría. La tabla principal debe priorizar las diferencias que afectan resultados o interpretación.
9. Mantener un rastro que permita reconstruir cada fila hasta su archivo y registro de origen.

## Protección de datos y publicación

- Los CSV de aceptación permanecen en el repositorio privado del adaptador.
- No copiarlos a `hcesfort-project` ni a un repositorio público.
- No incluir colas de revisión (`step2_missing_values.csv`, `step2_unmatched_foods.csv`) en la tabla de erratas.
- Revisar cualquier recuento pequeño y cualquier celda que pueda revelar uno o dos hogares antes de compartir la tabla, incluso si el dato es agregado.
- La tabla pública debe contener únicamente cifras que hayan superado la revisión de divulgación y que estén autorizadas para publicación.
- No incluir microdatos, identificadores, rutas locales ni información confidencial.

## Criterios de aceptación

- Todas las filas tienen trazabilidad al archivo y registro fuente.
- Se ha comprobado que los valores originales corresponden al informe entregado y los corregidos al estado final del paso 2.
- Se han revisado unidades, denominadores, redondeo y clasificación entre corrección y sensibilidad.
- Las diferencias sustantivas (incluidas E1, E7 y E8) se explican con evidencia y sin exagerar su alcance.
- Se ha realizado y documentado una revisión de divulgación.
- La versión que se publique no contiene archivos de aceptación privados ni datos de celdas pequeñas.

## Dependencias y límites

La tabla no debe cerrarse hasta disponer de la revisión local de los informes renderizados por el responsable, o hasta documentar por qué una observación no afecta la comparación. La definición de `QUINTIL` es una cuestión separada: no usar la etiqueta de quintil para afirmar una interpretación que siga pendiente de confirmación directa del diccionario de microdatos.
