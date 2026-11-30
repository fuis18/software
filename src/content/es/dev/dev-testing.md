---
title: Dev Testing
subtitle: Qué y cómo se prueba
group: Gestión de proyectos
order: 21
summary: "¿Qué probar en cada nivel para que la suite sea rápida y sobreviva a los refactors?"
---

## La pirámide

| Nivel           | Prueba                                         | Velocidad    | Cuántos |
| --------------- | ---------------------------------------------- | ------------ | ------- |
| **Unit**        | Funciones y módulos aislados                   | Milisegundos | Miles   |
| **Integration** | Componentes colaborando (BD, API, cola)        | Segundos     | Decenas |
| **E2E**         | Flujos completos de usuario en el sistema real | Minutos      | Pocos   |

La forma de pirámide importa: muchos tests baratos abajo y pocos caros arriba. Invertirla — pocos unit y una suite de e2e pesada — es la receta clásica de CI lenta, flaky y que nadie mantiene. La suite de testing que corre en cada commit es el pipeline de [ops-ci](../../ops/ops-ci/); esta página es sobre escribir los tests que ese pipeline ejecuta.

## Unit

Validan unidades aisladas del código — una función, un hook, una utilidad — sin tocar red, disco ni base de datos.

- **Qué cubrir** — la lógica con decisiones: casos felices, bordes y errores. Si una función no tiene ramas ni estados, quizá no necesita un test propio; el esfuerzo va donde está la complejidad.
- **Aislar con test doubles** — cuando la unidad colabora con algo lento o externo, se reemplaza esa dependencia:

| Double   | Qué hace                                                       |
| -------- | -------------------------------------------------------------- |
| **Stub** | Respuestas fijas: «cuando preguntes X, devuelvo Y»             |
| **Mock** | Verifica interacciones: «esto debió llamarse con Z»            |
| **Fake** | Implementación liviana real (una BD en memoria, un repo falso) |

La regla práctica: stubs para entradas, mocks con moderación — un test lleno de mocks verifica la implementación en vez del comportamiento, y se rompe en cada refactor sin atrapar bugs.

- **Nomenclatura** — el nombre del test es la especificación: `rechaza el pago si la tarjeta está vencida` comunica más que `testPayment3`.

## Integration

Verifican que las piezas colaboran: el endpoint contra la base real, el handler contra la cola, el componente de UI contra el store.

- **El punto** — es donde viven los bugs que los unit no atrapan: contratos mal entendidos, SQL inválido, serialización rota. Un unit test con la base mockeada nunca va a descubrir que el query tiene un typo.
- **Realismo acotado** — base de datos real (en contenedor, desechable), no mocks de la base: fakear lo que se supone que se está probando anula el nivel.
- **Herramientas** — Testing Library para la interacción de UI con el sistema, testcontainers o equivalentes para las dependencias externas efímeras.

## E2E

Simulan flujos completos de usuario sobre el sistema desplegado: abrir la app, loguearse, comprar, verificar el resultado.

- **Playwright** — la herramienta estándar: multi-navegador, autowait (espera elementos en vez de sleep), traces para debuggear el paso que falló.
- **Stagehand** — automatización de navegador sobre Playwright dirigida por scripts o IA; útil para explorar flujos y bootstrapear tests antes de asentarlos como código determinista. La regla: lo que queda en la suite permanente debe ser reproducible, no probabilístico.
- **Solo el camino crítico** — cada test de e2e es caro de escribir, lento de correr y frágil por naturaleza; el criterio es probar los flujos que no pueden romperse jamás (registro, login, pago) y confiar en los niveles inferiores para el resto.
- **Estabilidad de selectores** — la diferencia entre suite mantenible y montón de flaky tests; prioridad de selección:

  1. **Roles (ARIA)** — lo más estable.
  2. **Texto / labels / placeholders**.
  3. **data-testid** — cuando no queda otra.
  4. **Selectores CSS** — último recurso, se rompen fácil.

## Cobertura

- **Qué mide** — el porcentaje del código que ejecutan los tests. Útil como detector de huecos: un módulo crítico al 20% dice algo.
- **Sus límites** — 100% de cobertura no significa nada probado: se puede cubrir todo el código con asserts débiles. La métrica incentiva tests triviales cuando se vuelve objetivo.
- **Uso sano** — umbral piso modesto (que baje la cobertura sea un fallo de build), pero la calidad se juzga leyendo los tests, no mirando el número. Un quality gate por cobertura vive en el pipeline de [ops-ci](../../ops/ops-ci/).

## Suite sana

- **Determinista** — un test pasa siempre o falla siempre; nunca «a veces». El test flaky se arregla o se elimina el mismo día: si queda, el equipo aprende a re-ejecutar y a ignorar el rojo, y la suite entera pierde autoridad. Causas típicas: dependencia del orden, sleeps fijos en vez de waits, datos compartidos, hora/fecha del sistema.
- **Rápidas y paralelas** — la suite que corre en cada push define cuán seguido se integra; si corre en 30 segundos, se corre siempre. Si tarda 30 minutos, la gente deja de correrla en local y el CI se vuelve el cuello.
- **Comportamiento, no implementación** — el test sobrevive a los refactors cuando afirma qué sale (resultado, contrato, estado observable), no cómo se llegó (llamadas internas, orden de métodos privados).
- **Dónde vive** — junto al código que prueban, versionados en el mismo repo y revisados en PR ([dev-vcs](../dev-vcs/)): un PR sin su test es la mitad de un cambio.
- **TDD como opción, no dogma** — escribir el test primero es una herramienta excelente cuando el contrato está claro (algoritmos, parsers, APIs); forzado sobre UI exploratoria o prototipos, cuesta más de lo que da.

> Lo que se prueba viene del planeo — requisitos y criterios de aceptación en [dev-planning](../dev-planning/), trazados en la matriz REQ ↔ test. Quién ejecuta la suite en cada commit es [ops-ci](../../ops/ops-ci/).
