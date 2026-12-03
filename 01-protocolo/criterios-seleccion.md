# Criterios de selección

## Inclusión

| Código | Criterio |
|---|---|
| CI1 | Estudio empírico (experimento, ensayo, encuesta, estudio de caso o benchmark) con resultados medidos |
| CI2 | Evalúa una herramienta de IAG basada en LLM aplicada a una tarea de desarrollo de software o de aprendizaje de la programación |
| CI3 | Publicado entre enero de 2021 y diciembre de 2025, en inglés o español |
| CI4 | Texto completo disponible, en revista, congreso revisado por pares o preprint con método completo |

## Exclusión

| Código | Criterio |
|---|---|
| CE1 | Artículos de opinión, editoriales, tutoriales o resúmenes sin resultados |
| CE2 | Estudios sobre IA no generativa (p. ej., clasificadores clásicos) |
| CE3 | Duplicados o versiones previas de un estudio ya incluido |
| CE4 | Estudios centrados en el modelo (entrenamiento, ataques, privacidad o seguridad del propio LLM), no en su uso para desarrollar software |
| CE5 | Estudios cuyo aporte principal es una técnica, modelo, framework o herramienta nueva, y en los que la evaluación solo valida esa propuesta |
| CE6 | Estudios sin participantes humanos, que solo evalúan el código o las respuestas que producen las herramientas o modelos |

## Cambios al protocolo

| Fecha | Cambio | Motivo | Aprobado por |
|---|---|---|---|
| 03/12/2026 | CI3 se amplió de junio a diciembre de 2025 | Incluir estudios del segundo semestre de 2025 (p. ej., Becker et al., 2025, publicado en julio) | Integrantes del grupo |
| 03/12/2026 | Se agregó CE5 | La búsqueda en Scopus recuperó muchos estudios que proponen técnicas nuevas y no evalúan el uso de herramientas existentes | Integrantes del grupo |
| 03/12/2026 | Se agregó CE6 y se reformuló la PI2 | Con CE5 seguían pasando 234 de 532 registros, demasiados para el equipo; la población PICOC son personas que usan las herramientas | Integrantes del grupo |
| 03/12/2026 | El cribado de título y resumen lo hace el agente de IA en dos pasadas, verificado por un integrante, en lugar de dos revisores humanos independientes | El docente del curso autorizó que la IA realice el cribado; solo un integrante estaba disponible | Docente del curso |

Los tres primeros cambios se hicieron **antes** del cribado. El cuarto cambia el procedimiento de selección, no los criterios.

## Procedimiento de selección

1. Los registros de cada base se reúnen y se eliminan los duplicados por DOI y título.
2. **1ª pasada.** El agente de IA lee título y resumen de los 1155 registros y asigna un código de decisión (I o el criterio de exclusión).
3. **2ª pasada.** El agente vuelve a leer los registros que pasaron la 1ª pasada, aplica los criterios con más rigor, justifica cada decisión y marca las dudosas.
4. **Verificación.** Un integrante (NATE) revisa todos los incluidos, todos los dudosos y una muestra aleatoria del 10 % de los excluidos (semilla 2026). Si no está de acuerdo, anota el código correcto y su decisión prevalece. La decisión final se calcula sola en la matriz.
5. Los registros incluidos se leen a texto completo; cada exclusión se anota con su motivo.
