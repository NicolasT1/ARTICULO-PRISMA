# Inteligencia artificial generativa en el desarrollo de software: revisión sistemática de la literatura

Repositorio del artículo de revisión sistemática del curso **PETI SI-988**, Escuela de Ingeniería de Sistemas, Universidad Privada de Tacna (2026).

- **Docente:** Dr. Oscar Juan Jimenez Flores
- **Integrantes:**
  - Vargas Gutiérrez, Angel José (2020066922)
  - Telleria Espinoza, Nicolas Alonso (2011040737)
  - Mango Puma, Franco (2022075741)
- **Metodología:** PRISMA 2020 (Page et al., 2021) y Kitchenham y Charters (2007)
- **Flujo de trabajo:** agentes de IA y habilidades de [KalarisLabs/research-agent-skills](https://github.com/KalarisLabs/research-agent-skills), con control humano en cada fase

## Estado del proyecto

| Fase | Estado |
|---|---|
| 1. Pregunta y objetivos | Terminada |
| 2. Protocolo | Terminado (CE5 y CE6 agregados el 03/12/2026, antes del cribado) |
| 3. Búsqueda | Terminada: Scopus, IEEE Xplore, ACM Digital Library y arXiv, 03/12/2026 (1416 registros; 1155 sin duplicados) |
| 4. Selección | Preselección por IA terminada; cribado por dos revisores en curso |
| 5. Extracción y riesgo de sesgo | Plantillas listas |
| 6. Síntesis | Completada |
| 7. Redacción | Borrador en `06-manuscrito/` |
| 8. Auditoría | Informe parcial en `09-auditoria/` |

## Estructura

```
01-protocolo/        Pregunta PICOC, objetivos y criterios de selección
02-busqueda/         Ecuaciones por base, bases consultadas y registros exportados
03-seleccion/        Matriz de selección (cribado), motivos de exclusión y duplicados
04-extraccion/       Matriz de extracción y evaluación del riesgo de sesgo
05-analisis/         Síntesis de resultados y tablas
06-manuscrito/       Borrador y versión final del artículo
07-prisma/           Diagrama PRISMA 2020 y checklist de 27 ítems
08-referencias/      Referencias en BibTeX
09-auditoria/        Informe del agente auditor y correcciones
```

## Uso de inteligencia artificial

Se usó Claude (Anthropic) para refinar las ecuaciones, realizar el cribado de títulos y resúmenes (dos pasadas, con autorización del docente), organizar matrices y redactar borradores. Un integrante (NATE) verificó las decisiones de cribado del agente: todos los incluidos, todos los dudosos y una muestra aleatoria del 10 % de los excluidos. No hubo doble revisión humana independiente; esto se declara como amenaza a la validez en la sección 4.7 del artículo.
