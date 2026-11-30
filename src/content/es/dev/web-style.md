---
title: Front Style
subtitle: Con qué se estiliza la interfaz
group: Frontend - Web
order: 5
summary: "¿Con qué estilizar los componentes de la interfaz?"
---

## Librerías de estilo

| Librería               | Uso                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Tailwind CSS**       | Framework utility-first: estilos directo en el markup, sin salir del componente                                          |
| **Tailwind Animation** | Utilidades de animación (keyframes, transiciones) sobre Tailwind                                                         |
| **twekcn**             | Theming de colores personalizados para shadcn/ui                                                                         |
| **CSS Modules**        | Archivos `.module.css` con scope local: cada clase vive aislada por componente, CSS estándar sin runtime ni dependencias |

## Arquitectura CSS

| Metodología    | Formato                                        | Uso principal                                                  |
| -------------- | ---------------------------------------------- | -------------------------------------------------------------- |
| **BEM**        | `.block__element--modifier`                    | Naming convention: organiza clases por componente y sus partes |
| **SUIT**       | `.Component-property--modifier`                | Naming convention: variante estricta de BEM con prefijos       |
| **Atomic CSS** | Clases utilitarias (una clase = una propiedad) | Enfoque: estilos reutilizables y combinables, base de Tailwind |

### BEM (Block Element Modifier)

La metodología de naming más usada. Separa el CSS en bloques autocontenidos.

```css
/* Block: componente principal */
.card {
}

/* Element: partes internas del block */
.card__title {
}
.card__image {
}
.card__body {
}

/* Modifier: variante del block o element */
.card--featured {
}
.card__title--large {
}
```

### SUIT (Structure Use Animation Template)

Variante más estricta de BEM con reglas de nombrado claras.

```css
/* Componente */
.Card {
}
.Card-title {
}
.Card-image {
}

/* Utilidad */
.u-flex {
}
.u-text-center {
}

/* Estado */
.is-active {
}
.is-hidden {
}
```

### Atomic CSS

Un solo estilo por clase, combinables en el markup. Filosofía detrás de Tailwind.

```css
/* Cada clase hace una sola cosa */
.mt-4 {
  margin-top: 1rem;
}
.text-bold {
  font-weight: bold;
}
.bg-blue {
  background-color: blue;
}
```

## Component UI

| Lib            | Necesitas…                                      |
| -------------- | ----------------------------------------------- |
| **shadcn/ui**  | Control total del estilo, código en tu repo     |
| **radix/ui**   | Construir primitivos desde cero (sin estilos)   |
| **Mantine**    | Todo incluido: componentes + hooks, estilado    |
| **HeadlessUI** | Solo lógica headless para combinar con Tailwind |
| **HeroUI**     | Prototipar rápido con buen look por defecto     |

## Patrones de CSS moderno

Media queries de uso frecuente, sin depender de JS para detectarlas.

- `prefers-color-scheme` — dark mode a nivel sistema operativo, sin toggle manual.
- `orientation` — layout distinto según landscape/portrait (útil en mobile/tablet).
- `display-mode: fullscreen` — estilos específicos cuando la app corre como PWA en fullscreen.

## Novedades

- **[gridlanes.webkit.org](https://gridlanes.webkit.org/)** — demo interactiva de WebKit sobre el nombrado de líneas en CSS Grid: escribir reglas y ver en tiempo real cómo las interpreta el navegador (`grid-template-columns: [inicio] 1fr [medio] 1fr [fin]`).
