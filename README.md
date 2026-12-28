<p align="center"><img src="docs/assets/banner.png" alt="stackblitz-tanstack-query-component: Reusable React components with their own data, using TanStack Query and GraphQL" width="880"></p>
<p align="center"><strong>Reusable React components with their own data, using TanStack Query and GraphQL</strong></p>
<p align="center"><a href="https://github.com/conao3/stackblitz-tanstack-query-component/stargazers"><img src="https://img.shields.io/github/stars/conao3/stackblitz-tanstack-query-component?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#quick-start">Quick Start</a> | <a href="#preview">Preview</a> | <a href="#capabilities">Capabilities</a> | <a href="#license">License</a></p>

Sharing React UI components that fetch their own GraphQL data often leads to duplicated query logic and untyped responses. `stackblitz-tanstack-query-component` demonstrates how to colocate typed GraphQL queries inside reusable React components using TanStack Query 5, `graphql-request`, and GraphQL Code Generator on top of Vite 8 and React 19.

## Quick Start

```bash
git clone https://github.com/conao3/stackblitz-tanstack-query-component.git
cd stackblitz-tanstack-query-component
npm install
npm run dev
```

Additional npm scripts:

```bash
npm run graphql:codegen   # Regenerate TypeScript types from GraphQL operations
npm run build             # Create a production build with Vite
```

## Preview

Main component view:

![Top](images/top.png)

TanStack Query Devtools inspecting cached queries:

![Devtools](images/devtools.png)

## Capabilities

- **Self-contained data components**: reusable React 19 components encapsulate their own TanStack Query 5 hooks and cache keys.
- **Typed GraphQL client**: combines `graphql-request` with GraphQL Code Generator (`npm run graphql:codegen`) for end-to-end TypeScript types.
- **Modern build pipeline**: bundled with Vite 8 and TypeScript.

## License

Licensed under the [Apache License 2.0](LICENSE).
