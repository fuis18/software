---
title: Back Architectures
subtitle: Cómo se organiza el backend
group: Backend
order: 9
summary: "¿Qué patrón de sistema y qué estilo de código sostienen un backend que cambia sin reescribirse?"
---

## Patrones de sistema

| Patrón             | Cuándo conviene                                                    | Coste                                                    |
| ------------------ | ------------------------------------------------------------------ | -------------------------------------------------------- |
| **Monolith**       | Punto de partida: MVPs, sistemas internos, equipos chicos           | Un solo deploy: escalar una parte escala todo             |
| **SOA**            | Integración entre sistemas corporativos con contratos formales      | Contratos rígidos y bus de integración                    |
| **Microservicios** | Plataformas grandes, equipos distribuidos, deploys independientes   | Observabilidad y orquestación de la comunicación          |
| **Event-Driven**   | Alta concurrencia, tiempo real, IoT, fintech                        | Consistencia eventual y depuración más difícil            |
| **Serverless**     | Tráfico intermitente, APIs ligeras, edge                            | Arranque en frío y límite de CPU por petición             |
| **Layered / MVC**  | Web tradicional, APIs estructuradas, sistemas enterprise            | Cambiar una capa obliga a revisar las vecinas             |

### Cómo decidir

- **Monolith → microservicios** — extraer cuando el tamaño del equipo, la velocidad de deploy o la escala justifiquen la complejidad; no antes.
- **SOA vs. microservicios** — SOA son unidades corporativas reutilizables con contratos formales; microservicios son unidades de negocio pequeñas y autónomas. La observabilidad y el service mesh están en [back-technologies](../back-technologies/) y [ops-sdn](../../ops/ops-sdn/).
- **Event-Driven** — desacopla productores de consumidores; es la base de la mensajería asíncrona de [back-technologies](../back-technologies/).
- **Serverless** — las plataformas que lo hospedan están en [ops-cloud](../../ops/ops-cloud/).

Un sistema puede combinarlos: una API pública con capas, un flujo interno event-driven y funciones serverless para tareas puntuales. Lo que se decida vale la pena escribirlo en un ADR de [dev-planning](../dev-planning/).

## Capas internas

Dentro de un servicio, el esquema repetido es `handler → service → repository`: el handler traduce la request, el service aplica las reglas de negocio y el repository habla con la base de datos. Separar presentación, lógica y datos es lo que permite cambiar una sin reescribir las otras.

## Estilos de código

| Estilo                 | Permite                                                          | Cuándo                                                        |
| ---------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------- |
| **Clean Architecture** | Cambiar infraestructura sin tocar las reglas de negocio           | Dominio complejo con muchas dependencias externas             |
| **Hexagonal**          | Sustituir adaptadores (BD, cola, API) sin tocar el dominio        | Servicios con varias entradas y salidas                       |
| **Onion**              | Mantener el dominio en el centro y las dependencias hacia adentro | Equipos que quieren una regla simple de dependencias          |
| **DDD**                | Modelar el negocio con su propio lenguaje                        | Reglas de negocio ricas y vocabulario compartido              |

MVC queda cubierto por la fila **Layered / MVC** de los patrones de sistema; no se repite aquí.

## Patrones de datos

| Patrón                          | Qué resuelve                                             | Cuándo adoptarlo                                                                 |
| ------------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **Data Mesh**                   | Descentralizar la propiedad de los datos por dominio      | 5+ equipos independientes y el equipo central es cuello de botella               |
| **Data Fabric**                 | Integración automatizada guiada por metadatos             | La integración manual entre fuentes es el cuello de botella                      |
| **Capa semántica centralizada** | Una definición de verdad por métrica                      | Marketing, finanzas y ops definen «ingresos» de formas distintas                 |
| **MCP para datos**              | Agentes que consultan el pipeline sin API a medida        | Los agentes necesitan datos del warehouse sin endpoints manuales                 |

El mesh cambia la organización (dominios dueños de sus datos); el fabric cambia la infraestructura (la plataforma integra guiada por metadatos). Suelen aparecer juntos. Las piezas técnicas están en [ops-modern-data-stack](../../ops/ops-modern-data-stack/) y el protocolo para agentes en [ai-mcp](../../ai/ai-mcp/).

## Recursos

- Awesome Software and Architecture Design Patterns — https://awesome-architecture.com/
