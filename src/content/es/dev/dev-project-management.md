---
title: Dev Project Management
subtitle: Herramientas de gestión de proyectos
group: Gestión de proyectos
order: 18
summary: "¿Cómo coordinar quién hace qué y cuándo está listo en un equipo ágil?"
---

## Metodologías

| Metodología | Cuándo conviene                                                     |
| ----------- | ------------------------------------------------------------------- |
| **SCRUM**   | Trabajo en sprints fijos (1-4 sem) con roles y ceremonias definidos |
| **Kanban**  | Flujo continuo con límite de WIP, sin sprints fijos                 |
| **XP**      | Calidad técnica central: TDD, pair programming, CI y refactoring    |
| **Lean**    | Recortar desperdicio y optimizar el flujo de valor                  |
| **SAFe**    | Coordinar muchos equipos y portafolios en una organización grande   |

## Agile

Agile es el marco que da sentido a SCRUM, Kanban, XP y Lean: entregas incrementales, feedback corto y equipos autoorganizados. SAFe extiende ese enfoque a grandes organizaciones con varios equipos y portafolios.

| Principio ágil          | Cómo se aplica                                                        |
| ----------------------- | --------------------------------------------------------------------- |
| Entregas incrementales  | Cada ciclo termina con algo usable, no con un informe de avance       |
| Feedback corto          | La demo y la retrospectiva ajustan el siguiente ciclo                 |
| Equipos autoorganizados | Quien hace el trabajo decide cómo; el liderazgo quita impedimentos    |
| Cambio esperado         | El backlog se reordena con información nueva, no se congela al inicio |

## Plataformas

| Plataforma       | Cuándo elegirla                                                           |
| ---------------- | ------------------------------------------------------------------------- |
| **Plane**        | El equipo vive en issues, ciclos y sprints, con vínculo directo al código |
| **Vikunja**      | Tareas para toda la organización (áreas no-dev), con calendarios y Gantt  |
| **AppFlowy** 🦀  | Trabajo offline en escritorio y móvil, datos en la propia máquina         |
| **Kaneo**        | Solo el tablero, sin máquina de sprints                                   |
| **Teable**       | Trabajo sobre tablas visuales, con SQL directo sobre los datos            |
| **Forge issues** | Caso base gratis, viviendo junto al código (ver [dev-vcs](../dev-vcs/))   |

Todas son self-hosted con licencia libre (AGPL salvo Kaneo, MIT). Plane importa desde Jira y GitHub, y sus webhooks llevan commits, PRs y estados de CI al issue, con las alertas de [ops-incident](../../ops/ops-incident/) abriendo tickets automáticamente.

## Plane en profundidad

| Función          | Qué puedes hacer                                                                           |
| ---------------- | ------------------------------------------------------------------------------------------ |
| Workflows        | Un flujo de estados por tipo de issue (To Do → In Progress → Done), diseñado por proyecto  |
| Automatizaciones | Reglas "cuando esto, haz aquello": PR mergeado → issue a Done, bloqueador cerrado → avisar |
| Vistas y filtros | Kanban, lista, spreadsheet y calendario sobre los mismos issues                            |
| Cycles y modules | Marcar el ritmo de sprint y agrupar temas de largo aliento                                 |
