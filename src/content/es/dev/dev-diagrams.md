---
title: Dev Diagrams
subtitle: Dibujar para comunicar
group: Gestión de proyectos
order: 20
summary: "¿Qué dibujar para acordar alcance, flujos y estructura sin depender de reuniones?"
---

## Qué diagrama, para qué

| Pregunta que hay que responder                     | Diagrama                 |
| -------------------------------------------------- | ------------------------ |
| ¿Quién usa el sistema y para qué?                  | Casos de uso             |
| ¿Cómo está estructurado el dominio?                | Clases / modelo de datos |
| ¿Qué pasa en el tiempo entre componentes?          | Secuencia                |
| ¿Cuál es el flujo de un proceso con decisiones?    | Actividad                |
| ¿Por qué estados pasa una entidad y quién dispara? | Estado                   |
| ¿Cómo se ve el sistema para distintas audiencias?  | C4                       |

Dibujar es para comunicar, no para archivar: un diagrama se entiende en una reunión y se obsoleta en tres meses si nadie lo actualiza. Úsalo mientras resuelva una conversación; si solo documenta, casi siempre sobra.

## UML

| Diagrama      | Para decidir                                                                            |
| ------------- | --------------------------------------------------------------------------------------- |
| Casos de uso  | Alcance: actores y qué pueden hacer; lo que queda fuera del recuadro queda fuera del proyecto |
| Clases        | Dominio antes de escribir el ORM: entidades, atributos y relaciones                     |
| Secuencia     | Un endpoint con más de dos participantes: request, validación, query, respuesta y errores |
| Actividad     | Procesos con decisiones y bifurcaciones: alta de usuario, pipelines y workflows          |
| Estado        | Ciclo de vida y transiciones válidas: la spec cuando la base tiene reglas               |

## Modelo de datos

| Situación     | Qué mantener                                                                        |
| ------------- | ----------------------------------------------------------------------------------- |
| SQL           | Tablas reales con columnas, PK/FK y cardinalidades: la foto de la base              |
| Con ORM       | Un solo dialecto (clases o ER) sincronizado con migrations: evitar dos fuentes de verdad |

## Herramientas

| Herramienta                | Modelo                 | Cuándo                                                                                  |
| -------------------------- | ---------------------- | --------------------------------------------------------------------------------------- |
| **Mermaid**                | Diagramas como código  | El default: vive en el markdown, se revisa en PR; secuencia, clases, estado, actividad y ER |
| **draw.io (diagrams.net)** | Editor visual gratuito | Layout complejo que Mermaid no logra; commitea el `.drawio` y regenera el SVG/PNG exportado |
| **PlantUML**               | Diagramas como código  | Alternativa as-code con más tipos UML                                                   |
| **Excalidraw**             | Lienzo libre           | Bocetos de pizarra, no para archivar                                                    |

Si el diagrama se mantiene vivo, as-code (Mermaid/PlantUML); si es una foto puntual de arquitectura para presentar, draw.io alcanza y no paga la deuda de sincronizar.

## C4

Arquitectura en cuatro niveles (contexto, contenedores, componentes, código) para explicar el sistema a distintas audiencias: el C4 contexto para el producto, contenedores para el equipo. El complemento natural de los patrones de [back-architectures](../back-architectures/). Se dibuja en Mermaid, PlantUML (con la librería C4) o Structurizr.

> Lo que antecede a estos diagramas —qué se pide, qué se decide y qué se prueba— está en [dev-planning](../dev-planning/); el diagrama ilustra, el requerimiento manda.
