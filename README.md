# software

[![Astro](https://img.shields.io/badge/Astro-7.4-BC52EE?logo=astro&logoColor=white)](https://astro.build)
[![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![pnpm](https://img.shields.io/badge/pnpm-12-F69220?logo=pnpm&logoColor=white)](https://pnpm.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A knowledge base of the modern software ecosystem: what each tool is, what it solves, and when to choose it. Focused on the current stack of each discipline — the tools in active use and development today — rather than tool-specific tutorials.

**Live site:** <https://fuis18.github.io/software/>

## Content

The guides are organized in five disciplines, each with its own section on the site.

**Dev** covers application development — web, backend, mobile and desktop — the frameworks and architectures to choose between, and the practices that apply to any layer: version control, testing and authentication. **Sec** deals with network, system and supply chain security, from networking fundamentals and red team tooling to static analysis and identity management. **Ops** spans the whole infrastructure lifecycle, from physical hardware and datacenters to containers, orchestration, delivery automation, observability and reliability. **AI** goes from the mathematics and fundamentals to model architectures, execution and usage patterns. **Games** covers game development: the universal concepts, the math and physics behind movement, the graphics pipeline and the asset workflow.

## Tech stack

Built with [Astro](https://astro.build) 7 and TypeScript, with sitemap generation and a content validation step enforced at build time. Packaged with pnpm 12.

## Development

Requires Node.js 24+ and pnpm 12.

```bash
git clone https://github.com/fuis18/software.git
cd software
pnpm install
pnpm dev
```

| Command              | Action                                          |
| -------------------- | ----------------------------------------------- |
| `pnpm dev`           | Start the dev server at `http://localhost:4321` |
| `pnpm build`         | Validate content and build to `dist/`           |
| `pnpm preview`       | Serve the production build locally              |
| `pnpm check`         | TypeScript diagnostics for `.astro` files       |
| `pnpm check:content` | Validate content metadata and language parity   |

## License

Released under the [MIT License](LICENSE). The guide content in `src/content/` is part of this repository and covered by the same license.
