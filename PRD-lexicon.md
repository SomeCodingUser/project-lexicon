# PRD: Project Lexicon — Interactive Codebase Knowledge Map

## Problem Statement

Developers building or onboarding onto a codebase struggle to understand its architecture at a glance. READMEs go stale, architecture diagrams are manually maintained, and there's no live, interactive map of how modules, symbols, and dependencies fit together. The cognitive debt of understanding a codebase grows with every commit, and traditional documentation can't keep up.

## Solution

Lexicon is a tool that generates and maintains an interactive, navigable architecture documentation of any codebase. It parses the source tree, extracts structure and relationships, and renders a clickable knowledge graph. Critically, it updates **incrementally** by analyzing git diffs rather than requiring full regeneration, so the documentation stays fresh with every push.

The system consists of a CLI tool (for scanning and updating), a React-based explorer UI (for navigating the knowledge graph), and a GitHub Action template (for automated updates on push).

## User Stories

1. As a new team member, I want to see a high-level map of all modules and how they depend on each other, so that I can understand the codebase architecture in minutes rather than days.
2. As a developer, I want to click on a module in the map and see its exported symbols (classes, functions, types), so that I can discover what's available without grepping through files.
3. As a developer, I want to see documentation extracted from JSDoc/TSDoc comments next to each symbol, so that I can understand what a function does without opening the source file.
4. As a developer, I want to trace dependencies between modules visually, so that I can understand the impact of changing a module.
5. As a tech lead, I want the documentation to update automatically on every push to main, so that it never goes stale.
6. As a tech lead, I want the documentation to update incrementally (only what changed), so that large codebases don't require prohibitively long regeneration times.
7. As a developer, I want to see what changed in the architecture between two commits or branches, so that I can review architectural impact of changes.
8. As a developer, I want to search across all symbols in the codebase, so that I can quickly find a specific function, class, or type.
9. As a developer, I want a CLI tool I can run locally (`lexicon serve`) to explore the codebase, so that I don't need internet access or a deployment.
10. As a maintainer, I want to configure Lexicon as a GitHub Action with minimal setup, so that I can add it to any project in minutes.
11. As a developer, I want to drill down from a module to see its internal structure (subdirectories, files, symbols), so that I can navigate the codebase hierarchically.
12. As a developer, I want the explorer UI to be deployable as a static site on GitHub Pages, so that the team can access it via a URL without running anything locally.
13. As a developer, I want to see type information and signatures for exported functions and classes, so that I know how to use them without reading implementation.
14. As a developer, I want links from the dependency graph to source files (e.g., GitHub URLs), so that I can jump directly to the code I need.
15. As a developer working on a non-TypeScript project, I want Lexicon to gracefully handle and display file structure even without deep symbol extraction, so that it's useful for any project.
16. As a developer, I want to filter the graph by module name or symbol kind, so that I can focus on the parts of the architecture relevant to my task.

## Implementation Decisions

### Module Architecture

The system is split into independent, deep modules, each with a small interface and substantial encapsulated complexity:

**CodebaseScanner** — Walks a directory tree and produces a structured module tree. Detects module boundaries (directories with index files, packages, etc.), respects ignore rules, and identifies file types. Interface: `scan(rootPath)` returning a `ModuleTree`.

**SymbolExtractor** — Extracts typed symbols from TypeScript source files using the TypeScript compiler API. Captures exports, classes, functions, types, interfaces, and their JSDoc documentation. Interface: `extract(filePath, source)` returning an array of `ExtractedSymbol`.

**DependencyGraph** — Builds the full dependency graph from module tree and extracted symbols. Resolves imports, detects cycles, and computes diffs between graph versions. Interface: `build(modules, symbols)` and `diff(oldGraph, newGraph)`.

**DiffEngine** — Converts git diffs into graph mutations. Shells out to git, parses diff output, and maps file adds/modifications/removals to graph node and edge changes. Interface: `processDiff(baseRef, headRef)` returning a `GraphDelta`.

**KnowledgeStore** — Persists the project graph as JSON. Handles loading, saving, merging with deltas, and validation. Interface: `load()`, `save(graph)`, `merge(graph, delta)`.

**LexiconCLI** — User-facing command-line tool with commands: `init`, `update`, `serve`, `build`, `diff`. Wires together all modules, handles error reporting and progress display.

**LexiconUI** — React application built with Vite. Renders the interactive graph, module drill-down, symbol details, search, and diff views. Consumes the JSON knowledge store.

### Data Model

The core data structure is the `ProjectGraph`, serialized as JSON:

```
ProjectGraph
├── meta: { repo, lastCommit, generatedAt }
├── modules: Array<ModuleNode>
│   ├── id, name, description, docPath
│   └── parentId (for nested modules)
├── symbols: Array<SymbolNode>
│   ├── id, name, kind (class|function|type|interface|const|enum)
│   ├── moduleId, filePath, lineNumber
│   ├── documentation (JSDoc), signature
│   └── exported: boolean
└── edges: Array<Edge>
    ├── from, to
    └── kind (contains|depends_on|extends|implements)
```

### Incremental Updates

The `DiffEngine` maps git file changes to graph mutations:

- Files added → new symbol/module nodes + dependency edges
- Files modified → updated symbol nodes (name, docs, signature changes)
- Files deleted → removed nodes and edges
- Import changes → updated dependency edges

This avoids full regeneration on every commit.

### Technical Stack

- **TypeScript** throughout (tool itself + UI)
- **TypeScript Compiler API** for symbol extraction (most accurate for TS projects)
- **React + Vite** for the explorer UI (builds to static HTML/JS/CSS)
- **react-force-graph** or **d3-force** for graph visualization
- **JSON files** as the knowledge store (git-friendly, static-site compatible, no DB)
- **commander** or **yargs** for CLI argument parsing

## Testing Decisions

### Testing Philosophy

Tests verify external behavior, not implementation details. Each module is tested through its public interface only. Dependencies are injected, not created internally.

### Modules to Test

All core modules are designed for testability:

- **CodebaseScanner** — Test with controlled directory fixtures. Verify module tree correctness.
- **SymbolExtractor** — Test with inline TypeScript source strings. Verify symbol kind, name, documentation extraction.
- **DependencyGraph** — Test with known module and symbol inputs. Verify correct edge creation and diff computation.
- **DiffEngine** — Test with real git diffs in a temporary git repo fixture. Verify correct graph mutations.
- **KnowledgeStore** — Test save/load/merge round-trips and merge conflict handling.
- **LexiconCLI** — Integration tests that run the CLI against fixture repos.
- **LexiconUI** — Component tests for key views (graph, module detail, search).

### Prior Art

The project uses Vitest with globals enabled. Tests follow the TypeScript strict mode conventions already in the codebase.

## Out of Scope

- Support for languages other than TypeScript/JavaScript in the initial release (but the architecture allows adding language-specific extractors later)
- Real-time collaboration or multi-user editing of documentation
- AI-generated documentation summaries (this is structure + JSDoc extraction, not LLM-based)
- Integration with non-GitHub version control (GitLab, Bitbucket) in the initial release
- Authentication, user management, or any backend server for the explorer
- Automated diagram generation (sequence diagrams, ERDs) from code analysis

## Further Notes

- The project will be dogfooded: as we build Lexicon, we run it on itself to generate its own documentation and catch issues early.
- The CLI and GitHub Action will generate the knowledge store, but the UI is a fully independent static site that reads the JSON — decoupling generation from presentation.
- Module detection follows conventions: directories with `index.ts`, `package.json` with a `main`/`exports`, or explicit config markers.
