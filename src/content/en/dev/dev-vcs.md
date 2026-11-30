---
title: Dev VCS
subtitle: Version control
group: Universal Library
order: 15
summary: "How to version, branch, and review changes without losing history?"
---

## Git vs Jujutsu (jj)

| Concept              | Git                                  | jj                                              |
| -------------------- | ------------------------------------ | ----------------------------------------------- |
| **Working copy**     | separate from history                | is a commit (`@`), a snapshot on every command  |
| **Staging**          | `git add` / index                    | doesn't exist                                   |
| **Work in progress** | `git stash`                          | unnecessary: every change is already a commit   |
| **Identity**         | commit ID, changes when rewritten    | stable change ID, survives rebase and amend     |
| **Conflicts**        | block the operation                  | first-class: stored and resolved later          |
| **Undo**             | reflog, complex                      | `jj op undo` over an atomic op log              |
| **Branches**         | structural                           | bookmarks: explicit, only for published work    |
| **History**          | scrolling the log                    | revsets: filtering is a query                   |
| **Compatibility**    | the standard                         | works on top of git repos (colocated checkout)  |

## Dependencies between repos: Submodule vs Subtree

| Aspect                | Submodule                                                       | Subtree                                                                             |
| --------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Relationship**      | reference to a commit in the external repo                      | copy of the content inside the containing repo                                      |
| **Clone**             | requires extra `init` + `update`                                | everything comes in the clone, no extra steps                                       |
| **Changes back**      | direct push to the external repo                                | `pull` / `push` filtered by subdirectory                                             |
| **History**           | separate, not duplicated                                        | embedded in the repo (duplicated)                                                    |
| **When**              | explicit versioned dependency, permissions or separate releases | vendoring, sharing code without publishing packages, libraries in monorepos          |

## Branching flows

| Flow             | Structure                                                       | When                                    | With jj                                                        |
| ---------------- | --------------------------------------------------------------- | --------------------------------------- | -------------------------------------------------------------- |
| **Trunk-based**  | everything on trunk, branches under a day, features behind flags | Mature CI, continuous deployment        | Anonymous commits allow working directly on trunk              |
| **Stacked PRs**  | chains of stacked commits, each with its own PR                 | Incremental review on forges            | `split` and `rebase` with stable change IDs                     |
| **GitHub Flow**  | main + a bookmark per feature + PR                              | The default for web projects            | Short bookmark, PR, merge, deploy                              |
| **GitFlow**      | main + develop + release/hotfix branches                         | Version-packaged software               | Heavy for web with continuous deployment                       |
| **Release Flow** | stable main + a long-lived bookmark per release line             | Several versions supported in parallel | Hotfixes backported from each release bookmark                  |

## Pull Requests

The PR is the unit of integration: it proposes the diff, discusses it, triggers the pipeline, and after approval gets merged.

- **Code review** — at least one approval and green checks (tests, quality gates) before merging; it's for catching bugs and sharing context, not for policing styles.
- **Small PRs** — reviewed in minutes and merged the same day; in jj, `jj split` makes it cheap to break a giant PR into layers.
- **Convention** — the commit and PR descriptions document the why, and the whole history stays searchable.

## Monorepo vs Polyrepo

| Approach     | Structure                                 | Strong in                                             | Cost                                                      |
| ------------ | ----------------------------------------- | ----------------------------------------------------- | --------------------------------------------------------- |
| **Monorepo** | one repo for many services and libraries  | atomic changes, shared tooling and dependencies       | Incremental builds and path-based CI                      |
| **Polyrepo** | one repo per service                      | independent releases, simple permissions and cycles   | Coordinating cross-repo changes: versioning dependencies  |

For shared code without merging repos, subtree is the middle ground.

## Forges

| Forge                | Model                                    | When to choose it                                                        |
| -------------------- | ---------------------------------------- | ------------------------------------------------------------------------ |
| **GitHub**           | Freemium, proprietary                    | The default network: Actions, Packages, the largest ecosystem             |
| **GitLab**           | Freemium + self-hosted Community Edition | All-in-one: repo, CI/CD, registries, and security scanning                 |
| **Codeberg**         | 100% free (Forgejo), donation-based      | The only criterion is free licensing                                      |
| **Forgejo / Gitea**  | Free (MIT)                               | Lightweight self-hosted, single binary, low resource use                   |
| **Radicle**          | Free, p2p (Rust)                         | Decentralized forge, no central server                                    |

## Tooling

- **delta** 🦀 — diff pager with syntax highlighting, side-by-side view, and line numbering; works for git and for jj via configuration.
