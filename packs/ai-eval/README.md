# ai-eval

> **Alpha — pack implementado; el enganche del motor llega en 0.6.1.** El pack ya tiene rol, skills y
> contrato; el motor todavía no lo activa.

> English version: [README.en.md](README.en.md)

## Para qué

Certificación de sistemas que usan modelos: RAG y aplicaciones agénticas. La pregunta no es «¿funciona?»
sino «¿puedo demostrar, con evidencia y umbrales, que cumple lo que promete?».

## Contenido

| Archivo | Qué es |
|---|---|
| `pack.json` | Metadatos: `requires: ["qa"]`, rol, skills y contrato. |
| `contract.md` | Fragmento que se suma a `contract/qa.md` cuando el pack está activo. |
| `roles/eval-analyst.md` | Rol de análisis: decide si hace falta y diseña la batería mínima. |
| `skills/ai-triage/SKILL.md` | Preguntas de la fase 1 y veredicto de triaje. |
| `skills/eval-design/SKILL.md` | Conjunto de evaluación, métricas por familia, umbrales y calibración del juez. |

## Cuándo aplica

El `eval-analyst` aplica el pack solo si alguna señal de la fase 1 se cumple:

- la corrección de la salida no se puede verificar con reglas deterministas;
- la misma entrada produce salidas distintas entre ejecuciones;
- la recuperación influye en la respuesta;
- el sistema elige herramientas o pasos;
- una respuesta puede ser plausible y falsa.

Si **ninguna** se cumple, se devuelve al ciclo convencional con una línea que lo justifica. El pack no
aplica y no se fuerza ninguna métrica.

## Criterio del mínimo

**Ninguna métrica sin una decisión que pueda cambiar.** Si un resultado no altera un veredicto, una
prioridad o un diseño, no entra. Se parte de una métrica por criterio de aceptación y se añade otra solo
ante un modo de fallo concreto que la anterior no detecta. La familia se declara por separado:
recuperación, generación o agentes. Los umbrales se proponen con su fuente y los aprueba el humano antes
de ejecutar.

## Principios

1. **No determinismo.** Una ejecución no demuestra nada. Se mide una distribución, se repite y se declara
   la variabilidad. Un resultado aislado es una anécdota con formato de informe.
2. **El conjunto de evaluación no es un caso de prueba.** Es un dataset con regla de selección, versión y
   fecha. Se cita por identificador y nunca se incrusta el valor en el caso.
3. **Umbrales aprobados antes de ejecutar.** Un umbral elegido después de ver el número no es un criterio,
   es una racionalización.
4. **Recuperación y generación se miden por separado.** ¿Trajo los documentos correctos? ¿Respondió fiel a
   lo que trajo? Mezclarlas oculta cuál de las dos falla.
5. **Un modelo como juez exige calibración.** Sin comparación contra etiquetas humanas y una métrica de
   acuerdo entre jueces, el juicio automático es una opinión con formato.
6. **En sistemas agénticos se evalúa la trayectoria, no solo la respuesta final.** Herramientas elegidas,
   argumentos, pasos de más, abandono de la tarea.
7. **Reproducibilidad.** Versión de modelo, prompt, temperatura y dataset fijados y registrados. Sin eso no
   hay comparación entre ejecuciones, solo recuerdos.

## Flujo

```text
eval-analyst (triaje) → [no aplica] → ciclo convencional
                     → [aplica] → batería mínima → [aprobación de umbrales] → ejecución fuera del rol
```

`eval-analyst` no ejecuta pruebas, no escribe código y no redacta documentación oficial.

## Enlaces

- Bundle de calidad: <https://github.com/cedaniel200/atlas-qa>
- Motor: <https://github.com/cedaniel200/atlasctl>
