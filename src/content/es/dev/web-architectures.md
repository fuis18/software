---
title: Web Architectures
subtitle: Cómo se organiza el frontend
group: Frontend - Web
order: 1
summary: "¿Cómo organizar carpetas y componentes para que el frontend crezca sin volverse ilegible?"
---

## Estructura de carpetas

| Estructura                | Cuándo conviene                                                         | Coste                                                         |
| ------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Por capas**             | Proyectos chicos donde el tipo de archivo manda                         | Una feature queda repartida en varias carpetas                |
| **Feature-based**         | Varias features tocan las mismas capas y se mueven o borran como unidad | Exige definir qué exporta cada feature                        |
| **Feature-Sliced Design** | Apps grandes con dependencias cruzadas entre features                   | Reglas de import estrictas: más ceremonia, menos acoplamiento |

### Layer-based

```
src/
  components/
  hooks/
  services/
  pages/
  utils/
```

Agrupar por tipo de archivo: cada carpeta responde «qué es este archivo», no «a qué feature pertenece». Es el punto de partida cuando el proyecto es chico y una feature no cruza varias capas.

### Feature-based

```
src/
  features/
    auth/
      components/    # LoginButton, LoginForm
      hooks/         # useAuth, useUser
      services/      # loginApi, registerApi
      types/         # UserInterface
      index.ts       # Public API de la feature
    shopping-cart/
      components/
      store/
      index.ts
  shared/            # Botones, inputs y piezas globales
```

El `index.ts` de cada feature es la única puerta de entrada: lo que no exporta ahí no puede ser usado desde otra feature. La estructura "grita" de qué trata la app, no qué framework usa.

### Feature-Sliced (FSB)

```
src/
  app/          # Bootstrap, providers, router, estilos globales
  processes/    # Flujos que cruzan varias features (checkout, onboarding)
  pages/        # Composición de features para una ruta
  widgets/      # Bloques compuestos reutilizables (header, sidebar)
  features/     # Casos de uso del negocio (auth, cart)
  entities/     # Modelos del dominio (user, product, order)
  shared/       # UI, API, lib y configuración sin dependencias de negocio
```

Regla de oro: una capa solo importa a las que están debajo (`app → processes → pages → widgets → features → entities → shared`); dos slices del mismo nivel no se importan entre sí. Cada slice se organiza en segmentos (`ui/`, `model/`, `api/`, `lib/`) y expone una API pública. La ceremonia extra se paga con menos acoplamiento en apps grandes.

## Arquitectura de componentes

| Nivel         | Cuándo usarlo                                                    |
| ------------- | ---------------------------------------------------------------- |
| **Atoms**     | Botón, input, label, avatar: piezas que no se dividen más        |
| **Molecules** | Unidad reutilizable de atoms: buscador (input + botón)           |
| **Organisms** | Sección con identidad propia: header con nav, logo y buscador    |
| **Templates** | Layout sin datos reales: acordar la estructura antes de cargarla |
| **Pages**     | El template con contenido concreto: lo que ve el usuario         |

El límite entre niveles es lo útil: un organism que se usa en tres páginas sube a `shared/`; un template con un solo uso no merece existir.

## Relación con el backend

Los estilos de código (Clean, Hexagonal, Onion, DDD) y los patrones de sistema (monolito, microservicios, event-driven) se deciden una sola vez y se explican en [back-architectures](../back-architectures/). Los principios detrás de estas decisiones están en [dev-principles](../dev-principles/). Para explicar la estructura a distintas audiencias, los niveles C4 están en [dev-diagrams](../dev-diagrams/).
