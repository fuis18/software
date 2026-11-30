---
title: Dev Planning
subtitle: Lo que se hace antes de programar
group: Gestión de proyectos
order: 19
summary: "¿Qué escribir antes del primer commit para que «listo» no se discuta?"
---

## Requerimientos

El requerimiento responde una sola pregunta: ¿qué debe hacer el sistema y cómo sabremos que lo hace? Escribirlo obliga a resolver las ambigüedades antes de que las resuelva el código — el código siempre las resuelve a su manera.

- **Funcionales** — qué debe hacer: comportamientos observables desde fuera («el usuario puede restablecer su contraseña»). Se escriben como historias de usuario con criterios de aceptación (Given/When/Then) para que «está listo» sea verificable y no una opinión.
- **No funcionales** — cómo debe hacerlo: rendimiento, seguridad, disponibilidad, límites («99,9% de disponibilidad», «respuesta < 200 ms»). No son opcionales: suelen ser los que rompen el proyecto en producción cuando nadie los escribió.
- **El documento de requerimientos** — cuando el proyecto justifica más que una issue: una primera página de visión (problema, usuarios, objetivos medibles) y, detrás, el detalle agrupado por módulo con los requisitos numerados (REQ-001...) para poder referenciarlos en specs, tests y ADRs. El formato clásico es el SRS, pero el criterio vale más que la plantilla: numerado, trazable y en el repo.
- **El mínimo que haga falta** — no todo merece documento: para una tarea chica basta un bullet en la issue; el formato completo merece la pena cuando participa más de una persona o cuando lo «listo» se empieza a discutir.

## Trazabilidad de pruebas

El complemento natural de los requisitos numerados: qué prueba cubre qué requisito, definido antes de programar, no reconstruido después.

- **Matriz REQ ↔ test** — cada requisito numerado del documento se cruza contra los casos de prueba que lo cubren; la celda vacía es el bug esperando producción. Si un requisito no se puede probar, no está bien escrito.
- **Criterios de aceptación como casos** — los Given/When/Then de las historias se convierten casi 1:1 en casos de prueba; así «está listo» lo define la matriz, no la opinión de quien cierra la issue.
- **El momento correcto** — armar la matriz en el planeo fuerza a descubrir requisitos improbables (¿cómo se prueba «99,9% de disponibilidad»?) cuando cambiarlos es gratis. Reconstruirla a fin de proyecto solo mide lo que quedó, no guía lo que se construye.

## Documentos

El documento correcto es el que se lee sin que nadie lo recuerde. Regla práctica: si vive en el repo, vive junto al código que describe.

- **One-pager** — una página que resume el qué y el porqué de una feature: contexto, objetivo, alcance y fuera de alcance. El formato barato, que cabe en la descripción de la issue o en `docs/`.
- **Spec completa** — cuando hay varios equipos, interfaces o dinero de por medio: comportamientos, casos borde y métricas de éxito. Se revisa en PR como cualquier otro código ([dev-vcs](../dev-vcs/)).
- **Dónde vive** — en el repo (`docs/` o junto a la feature), versionada y revisada en PR. Las herramientas donde el equipo mantiene el resto de su documentación (wikis, docs-as-code) están en [dev-project-management](../dev-project-management/).

## ADR

Un _Architecture Decision Record_ es la nota que responde «¿por qué decidimos esto?» seis meses después, cuando el chat ya no existe. Uno por decisión cara de revertir — no por cada elección técnica.

```adr
# ADR-001: Postgres en vez de MongoDB

## Contexto
Qué estaba pasando y qué presiones había (volumen de datos, equipo, plazos).

## Decisión
Elegimos X porque... (y qué opción se descarta).

## Consecuencias
Qué ganamos, qué cedemos y qué hay que vigilar.
```

- **Formato** — contexto / decisión / consecuencias; cabe en media página. Sin él la decisión se pierde; con demasiado texto, nadie lo escribe.
- **Cuándo escribir uno** — cuando la opción descartada también era razonable (cambio de framework, elección de base de datos, sync vs. async). Si solo había una opción viable, no hay decisión que registrar.
- **Dónde vive** — en `docs/adr/` con un número correlativo, creado en PR; desde ahí se enlazan los patrones de [back-architectures](../back-architectures/) y los principios de [dev-principles](../dev-principles/).

> Cuando la explicación necesita un dibujo —casos de uso, clases, secuencias, actividades, el modelo de datos—, está la página de [dev-diagrams](../dev-diagrams/): qué diagrama usar y con qué herramienta.
