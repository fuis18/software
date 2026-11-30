---
title: Dev VCS
subtitle: Control de versiones
group: Librerías
order: 15
summary: "¿Cómo versionar, ramificar y revisar cambios sin perder el historial?"
---

## Git vs Jujutsu (jj)

| Concepto             | Git                             | jj                                             |
| -------------------- | ------------------------------- | ---------------------------------------------- |
| **Working copy**     | separada del historial          | es un commit (`@`), snapshot en cada comando   |
| **Staging**          | `git add` / index               | no existe                                      |
| **Trabajo a medias** | `git stash`                     | innecesario: todo cambio ya es commit          |
| **Identidad**        | commit ID, cambia al reescribir | change ID estable, sobrevive a rebase y amend  |
| **Conflictos**       | bloquean la operación           | first-class: se guardan y se resuelven después |
| **Deshacer**         | reflog, complejo                | `jj op undo` sobre un op log atómico           |
| **Ramas**            | estructurales                   | bookmarks: explícitas, solo para lo publicado  |
| **Historial**        | scroll del log                  | revsets: filtrar es una consulta               |
| **Compatibilidad**   | el estándar                     | funciona sobre repos git (checkout colocado)   |

## Dependencias entre repos: Submodule vs Subtree

| Aspecto               | Submodule                                                       | Subtree                                                                               |
| --------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **Relación**          | referencia a un commit del repo externo                         | copia del contenido dentro del repo contenedor                                        |
| **Clone**             | requiere `init` + `update` extra                                | todo viene en el clone, sin pasos extra                                               |
| **Cambios de vuelta** | push directo al repo externo                                    | `pull` / `push` filtrando por subdirectorio                                           |
| **Historial**         | separado, no duplicado                                          | embebido en el repo (lo duplica)                                                      |
| **Cuándo**            | dependencia versionada explícita, permisos o releases separados | vendoring, compartir código sin publicar paquetes, librerías en monorepos              |

## Flujos de ramas

| Flujo            | Estructura                                                      | Cuándo                                      | Con jj                                                        |
| ---------------- | --------------------------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------- |
| **Trunk-based**  | todo en trunk, ramas de menos de un día, features con flags      | CI madura, deploy continuo                  | Commits anónimos permiten trabajar directo en trunk           |
| **Stacked PRs**  | cadenas de commits apilados, cada uno con su PR                  | Review incremental en forges                | `split` y `rebase` con change IDs estables                     |
| **GitHub Flow**  | main + bookmark por feature + PR                                | El caso default de proyectos web            | Bookmark corto, PR, merge, deploy                             |
| **GitFlow**      | main + develop + ramas release/hotfix                           | Software empaquetado por versiones          | Pesado para web con despliegue continuo                       |
| **Release Flow** | main estable + bookmark largo por línea de release              | Varias versiones soportadas en paralelo     | Hotfixes backporteados desde cada bookmark de release          |

## Pull Requests

El PR es la unidad de integración: propone el diff, lo discute, dispara el pipeline y, tras la aprobación, se mergea.

- **Code review** — una aprobación mínima y checks verdes (tests, quality gates) antes del merge; sirve para atrapar bugs y compartir contexto, no para policíar estilos.
- **PRs chicos** — se revisan en minutos y se mergean el mismo día; en jj, `jj split` hace barato partir un PR gigante en capas.
- **Convención** — la descripción del commit y del PR documentan el porqué, y el historial entero queda buscable.

## Monorepo vs Polyrepo

| Enfoque      | Estructura                                | Fuerte en                                            | Coste                                                     |
| ------------ | ----------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------- |
| **Monorepo** | un repo para muchos servicios y librerías | cambios atómicos, tooling y dependencias compartidos | Builds incrementales y CI por paths                       |
| **Polyrepo** | un repo por servicio                      | releases independientes, permisos y ciclos simples   | Coordinar cambios que cruzan repos: versionar dependencias |

Para código compartido sin unir repos, subtree ofrece el punto medio.

## Forges

| Forge               | Modelo                                   | Cuándo elegirla                                                         |
| ------------------- | ---------------------------------------- | ----------------------------------------------------------------------- |
| **GitHub**          | Freemium, propietario                    | La red por defecto: Actions, Packages, el ecosistema más grande         |
| **GitLab**          | Freemium + Community Edition self-hosted | Todo-en-uno: repo, CI/CD, registries y security scanning                |
| **Codeberg**        | 100% libre (Forgejo), donativo           | El criterio es únicamente la licencia libre                             |
| **Forgejo / Gitea** | Libre (MIT)                              | Self-hosted ligero, binario único, bajo consumo                         |
| **Radicle**         | Libre, p2p (Rust)                        | Forge descentralizado, sin servidor central                             |

## Tooling

- **delta** 🦀 — pager de diffs con syntax highlighting, side-by-side y line numbering; funciona para git y para jj vía configuración.
