---
title: Web Architectures
subtitle: How the frontend is organized
group: Frontend - Web
order: 1
summary: "How to organize folders and components so a frontend grows without becoming unreadable?"
---

## Folder structure

| Structure                 | When it fits                                                            | Cost                                                          |
| ------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------- |
| **By layer**              | Small projects where file type rules                                    | A feature ends up spread across several folders                |
| **Feature-based**         | Several features touch the same layers and move or get deleted as a unit | Requires defining what each feature exports                    |
| **Feature-Sliced Design** | Large apps with cross-feature dependencies                               | Strict import rules: more ceremony, less coupling              |

### Layer-based

```
src/
  components/
  hooks/
  services/
  pages/
  utils/
```

Group by file type: each folder answers "what is this file?", not "which feature does it belong to?". It's the starting point when the project is small and a feature doesn't cross several layers.

### Feature-based

```
src/
  features/
    auth/
      components/    # LoginButton, LoginForm
      hooks/         # useAuth, useUser
      services/      # loginApi, registerApi
      types/         # UserInterface
      index.ts       # Feature's public API
    shopping-cart/
      components/
      store/
      index.ts
  shared/            # Buttons, inputs, and global pieces
```

Each feature's `index.ts` is the only entry point: anything not exported there can't be used from another feature. The structure "screams" what the app is about, not which framework it uses.

### Feature-Sliced (FSB)

```
src/
  app/          # Bootstrap, providers, router, global styles
  processes/    # Flows crossing several features (checkout, onboarding)
  pages/        # Feature composition for a route
  widgets/      # Reusable composite blocks (header, sidebar)
  features/     # Business use cases (auth, cart)
  entities/     # Domain models (user, product, order)
  shared/       # UI, API, lib, and config with no business dependencies
```

Golden rule: a layer only imports from those below it (`app → processes → pages → widgets → features → entities → shared`); two slices at the same level don't import each other. Each slice is organized into segments (`ui/`, `model/`, `api/`, `lib/`) and exposes a public API. The extra ceremony pays off as less coupling in large apps.

## Component architecture

| Level         | When to use it                                                |
| ------------- | ------------------------------------------------------------- |
| **Atoms**     | Button, input, label, avatar: pieces that can't be split further |
| **Molecules** | Reusable unit of atoms: a search box (input + button)          |
| **Organisms** | Section with its own identity: header with nav, logo, search   |
| **Templates** | Layout without real data: agree on structure before loading it |
| **Pages**     | The template with concrete content: what the user sees         |

The boundary between levels is what's useful: an organism used on three pages moves up to `shared/`; a template with a single use doesn't deserve to exist.

## Relationship with the backend

Code styles (Clean, Hexagonal, Onion, DDD) and system patterns (monolith, microservices, event-driven) are decided once and explained in [back-architectures](../back-architectures/). The principles behind these decisions are in [dev-principles](../dev-principles/). To explain the structure to different audiences, the C4 levels are in [dev-diagrams](../dev-diagrams/).
