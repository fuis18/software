---
title: Ops CI
subtitle: Integración continua
group: CI/CD y Release Ops
order: 13
summary: "Integración continua: pipelines que compilan, prueban y escanean cada cambio de código antes de que llegue a producción."
---

La integración continua automatiza lo que pasa con el código nuevo desde que un desarrollador hace commit: cada cambio se compila, se prueba y se escanea en un pipeline, para atrapar problemas antes de que lleguen a producción.

## Pipelines

Un **pipeline** es una secuencia de pasos que se ejecuta automáticamente ante un evento (normalmente un push o un PR).

| Plataforma         | Dónde vive               | Perfil                                      | Artefactos                    |
| ------------------ | ------------------------ | ------------------------------------------- | ----------------------------- |
| **GitHub Actions** | Mismo repo que el código | CI alojada con el código, ecosistema enorme | GitHub Packages (npm, Docker) |
| **GitLab CI**      | Con GitLab               | Pipeline en el mismo sistema que el repo    | Package Registry integrado    |
| **Jenkins**        | Self-hosted              | Control total, madurez, on-premise          | Nexus / Artifactory           |

**Cómo elegir:** si el código vive en una plataforma, el CI integrado es lo natural (menos que mantener); un CI self-hosted se justifica por requisitos de aislamiento, compliance o la necesidad de runners custom cerca de la infraestructura.

- **Artefactos por plataforma** — el registry de artefactos es parte de la plataforma, no una herramienta aparte: GitHub Actions publica en GitHub Packages (imágenes, npm, Maven), GitLab CI en su Package Registry, y un CI self-hosted apunta a Nexus o Artifactory — las imágenes de contenedor, a su vez, viven en los registries de [ops-containers](../ops-containers/).

## Fases típicas

| Fase        | Qué hace                                                     |
| ----------- | ------------------------------------------------------------ |
| **Build**   | Compila/empaqueta: del código al artefacto (imagen, bundle)  |
| **Test**    | Ejecuta la suite de pruebas automáticas contra el cambio     |
| **Scan**    | Análisis de seguridad/calidad sobre el código y dependencias |
| **Publish** | Empuja el artefacto verificado al registry                   |
| **Alert**   | Falla visible y notificada si algún paso no pasa             |

- **Build reproducible** — un mismo commit produce siempre el mismo artefacto; sin sorpresas entre entornos.
- **Deploy no es CI** — el paso de desplegar a producción es entrega continua (ver [ops-cd](../ops-cd/)); el CI termina con el artefacto validado.

## Pipelines como código

El pipeline se versiona, se revisa en PR y se ejecuta igual en local que en CI — herramientas livianas, en Go o Rust, sin la JVM de los Jenkinsfile en Groovy.

| Herramienta       | Perfil                                                                      |
| ----------------- | --------------------------------------------------------------------------- |
| **Dagger**        | Pipelines programables (Go, Python, TypeScript), cada paso en un contenedor |
| **Earthly**       | Builds de CI con sintaxis de Makefile, ejecutables en local                 |
| **Woodpecker CI** | CI self-hosted en Go, licencia libre (fork mantenido de Drone)              |
| **Tekton**        | CI/CD nativo de Kubernetes: pipelines como CRDs en el clúster               |

- **Por qué existen** — el pipeline atado al YAML de una sola plataforma o al script Groovy de Jenkins no es portable ni reproducible fuera de su host; estas herramientas tratan el pipeline como código de verdad — versionado, testeable, ejecutable en cualquier lado.
- **Cómo elegir** — GitHub Actions o GitLab CI cuando el código ya vive en esa plataforma; Dagger o Earthly cuando el pipeline necesita correr idéntico en local y en CI; Woodpecker o Tekton para self-hosted libre (Tekton, sobre Kubernetes).
- **Jenkins hoy** — sigue siendo válido para flotas on-premise existentes, pero su scripting (Jenkinsfile en Groovy, JVM) es el camino legacy que estas alternativas reemplazan.

## Runner Farm

Los pipelines corren en **runners**, y "runner farm" es la gestión de esos ejecutores: cuántos, de qué tamaño y dónde.

| Sesgo         | Qué implica                                                                         |
| ------------- | ----------------------------------------------------------------------------------- |
| **Autoscale** | Arrancar runner cuando hay cola, apagarlos cuando no — no pagar por runners ociosos |
| **Tipos**     | Runners por tarea: modo seguro con aislamiento vs. runner potente con GPU           |
| **Seguridad** | El runner corre trabajo de otros: se decide qué puede ver y hacer (secrets)         |

> El pipeline hereda los permisos de quien lo disparó: secrets en variables protegidas, runners aislados, y jamás código de terceros con acceso a credenciales de producción.

## Testing en el Pipeline

El pipeline ejecuta la suite por niveles, de lo más barato a lo más caro — cada nivel corre antes de pasar al siguiente, y falla aborta el pipeline:

| Nivel           | Qué corre                              | Herramientas           |
| --------------- | -------------------------------------- | ---------------------- |
| **Unit**        | Tests aislados, en paralelo            | Vitest / Jest          |
| **Integration** | Componentes contra dependencias reales | Testing Library        |
| **E2E**         | Flujos completos contra el build       | Playwright / Stagehand |

**Qué es cada nivel, cómo escribir los tests y cómo combatir los flaky** es materia de [dev-testing](../../dev/dev-testing/); acá importa la ejecución:

- **Orden barato → caro** — la suite de unit corre en segundos y filtra la mayoría de los errores; integration y e2e corren recién si los anteriores pasan. Ejecutar e2e primero es gastar minutos de runner en bugs que un test de milisegundos atrapaba.
- **Paralelismo y sharding** — la suite se reparte entre runners (sharding) para que crecer en tests no signifique crecer en tiempo de pipeline.
- **Quality gates** — el despliegue a producción se bloquea automáticamente si alguna prueba falla, o si el escaneo de código y la cobertura no alcanzan el umbral mínimo exigido.
- **Flaky policy** — el test que falla «a veces» no se re-ejecuta y se ignora: se arregla o se retira el mismo día. El rojo que nadie confía convierte el quality gate en decorado.

> La CI convierte el "¿anda esto?" humano en una respuesta objetiva y repetible por cada commit — la disciplina de ramas y PRs que alimenta cada commit se ve en [dev-vcs](../../dev/dev-vcs/). El eslabón siguiente — cómo se publica y despliega — se ve en [ops-cd](../ops-cd/).
