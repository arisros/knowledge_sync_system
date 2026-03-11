# AI Knowledge Sync System — Execution Plan

> **Purpose**: A step-by-step guide for an AI agent to build a system that keeps AI assistants contextually aware of code changes across large monorepos and multi-repo environments — using AST parsing, commit hooks, structured `KNOWLEDGE.md`, and MCP serving.

---

## System Overview

```
Git Commit → CI Hook → AST Parser → LLM Summary → KNOWLEDGE.md → MCP Server → Claude / AI
 (any repo)   (trigger)  (changed files) (diff+context)  (per repo)    (query layer)  (always aware)
```

**Core Idea**: Every time code changes in a repo, a pipeline automatically extracts structural information via AST parsing, generates an LLM-powered summary of what changed, and updates a structured `KNOWLEDGE.md` file. An MCP server then lets AI assistants query this knowledge on demand.

| Metric | Value |
|---|---|
| Phases | 4 |
| Estimated Timeline | ~10 weeks |
| Core Layers | 3 (Parse → Summarize → Serve) |
| Repos Supported | Unlimited |

---

## Technology Decisions

| Component | Recommended | Notes |
|---|---|---|
| **AST Parser** | `tree-sitter` (multi-lang) | Supports JS, TS, Python, Go, etc. |
| **Knowledge Format** | Structured Markdown (`KNOWLEDGE.md`) | Human-readable + AI-injectable |
| **CI Hook** | GitHub Actions / GitLab CI | Per-repo, triggers on push |
| **LLM Summarizer** | Claude Haiku (fast + cheap) | Only process changed files |
| **Serving Layer** | MCP Server (custom) | Phase 4 — query on demand |
| **Vector Search** | pgvector / Chroma (optional) | Only if scale demands it |
| **Doc Enrichment** | Notion / Confluence API | Link TRD/PRD to modules |

---

## Project Structure

Create the following directory structure at the root of this project:

```
ai-knowledge-sync/
├── README.md
├── package.json                    # Node.js project config
├── tsconfig.json                   # TypeScript configuration
├── .github/
│   └── workflows/
│       └── knowledge-update.yml    # GitHub Actions CI hook
├── src/
│   ├── index.ts                    # CLI entry point
│   ├── config.ts                   # Configuration loader
│   ├── parser/
│   │   ├── index.ts                # Parser orchestrator
│   │   ├── tree-sitter-parser.ts   # tree-sitter wrapper
│   │   ├── javascript.ts           # JS/TS extraction rules
│   │   ├── python.ts               # Python extraction rules
│   │   └── types.ts                # Shared AST types
│   ├── git/
│   │   ├── diff-detector.ts        # Detect changed files from git diff
│   │   └── commit-info.ts          # Extract commit metadata
│   ├── knowledge/
│   │   ├── schema.ts               # KNOWLEDGE.md schema definition
│   │   ├── generator.ts            # Full KNOWLEDGE.md generator
│   │   ├── updater.ts              # Incremental updater (diff-based)
│   │   ├── versioning.ts           # Knowledge versioning & history
│   │   └── templates.ts            # Markdown templates
│   ├── llm/
│   │   ├── summarizer.ts           # LLM diff summarizer
│   │   ├── client.ts               # LLM API client (Anthropic)
│   │   └── prompts.ts              # Prompt templates
│   ├── multi-repo/
│   │   ├── manifest.ts             # repos.yaml parser
│   │   ├── aggregator.ts           # GLOBAL_KNOWLEDGE.md builder
│   │   ├── dependency-graph.ts     # Cross-repo dep graph
│   │   └── breaking-changes.ts     # Breaking change detector
│   ├── mcp/
│   │   ├── server.ts               # MCP server implementation
│   │   ├── handlers.ts             # Query handlers
│   │   ├── filters.ts              # Date/module/repo filters
│   │   └── connectors/
│   │       ├── notion.ts           # Notion connector
│   │       └── confluence.ts       # Confluence connector
│   └── utils/
│       ├── logger.ts               # Logging utility
│       └── file-system.ts          # File system helpers
├── templates/
│   ├── KNOWLEDGE.md.hbs            # Handlebars template for KNOWLEDGE.md
│   └── GLOBAL_KNOWLEDGE.md.hbs    # Template for cross-repo knowledge
├── tests/
│   ├── parser/
│   │   ├── javascript.test.ts
│   │   └── python.test.ts
│   ├── knowledge/
│   │   ├── generator.test.ts
│   │   └── updater.test.ts
│   ├── llm/
│   │   └── summarizer.test.ts
│   ├── multi-repo/
│   │   └── aggregator.test.ts
│   └── mcp/
│       └── server.test.ts
├── examples/
│   ├── sample-repo/                # Test fixture repo
│   ├── KNOWLEDGE.md.example        # Example output
│   └── repos.yaml.example          # Example manifest
└── docs/
    ├── KNOWLEDGE-SCHEMA.md         # Schema documentation
    ├── SETUP.md                    # Setup instructions
    └── MCP-API.md                  # MCP query API docs
```

---

## Phase 1: Foundation — Single Repo Proof of Concept

**Timeline**: Week 1–2  
**Goal**: Build AST parser pipeline for one repo + one language. Generate a static `KNOWLEDGE.md`. Validate that an AI can answer codebase questions using it.

### Step 1.1 — Project Initialization

```bash
mkdir ai-knowledge-sync && cd ai-knowledge-sync
npm init -y
npm install typescript @types/node ts-node --save-dev
npm install tree-sitter tree-sitter-javascript tree-sitter-typescript tree-sitter-python
npm install commander chalk glob minimatch handlebars
npx tsc --init
```

Create `tsconfig.json` with:
- `"target": "ES2022"`
- `"module": "NodeNext"`
- `"outDir": "./dist"`
- `"rootDir": "./src"`
- `"strict": true`

### Step 1.2 — Design the KNOWLEDGE.md Schema

Create `docs/KNOWLEDGE-SCHEMA.md` defining the structure. The generated `KNOWLEDGE.md` per repo MUST contain these sections:

```markdown
# KNOWLEDGE.md — {repo-name}

> Auto-generated by AI Knowledge Sync. Do not edit manually.
> Last updated: {ISO timestamp}
> Commit: {short SHA}

## Module Map

| Module | Path | Description | Exports |
|--------|------|-------------|---------|
| auth   | src/auth/ | Authentication and sessions | `login()`, `logout()`, `refreshToken()` |
| ...    | ...  | ... | ... |

## Public API Surface

### Module: `auth`
- **`login(email: string, password: string): Promise<Session>`** — Authenticates user, returns session
- **`logout(sessionId: string): void`** — Invalidates session
- ...

## Dependency Graph (Internal)

```
auth → database, crypto
api → auth, validation
ui → api, state
```

## Recent Changes (Last 10 Commits)

| Date | SHA | Author | Summary |
|------|-----|--------|---------|
| 2024-01-15 | abc1234 | dev1 | Added rate limiting to auth module |
| ... | ... | ... | ... |

## Change Details

### abc1234 — Added rate limiting to auth module
- **Files Changed**: `src/auth/middleware.ts`, `src/auth/rate-limiter.ts`
- **Impact**: New `RateLimiter` class added. `authMiddleware` now applies rate limiting.
- **Breaking**: No

## TRD/PRD Links

| Document | URL | Related Modules |
|----------|-----|-----------------|
| Auth TRD | https://... | auth, session |
```

Implement the schema types in `src/knowledge/schema.ts`:

```typescript
export interface KnowledgeFile {
  repoName: string;
  lastUpdated: string;       // ISO timestamp
  commitSha: string;         // short SHA
  modules: ModuleEntry[];
  recentChanges: ChangeEntry[];
  changeDetails: ChangeDetail[];
  trdLinks: TrdLink[];
}

export interface ModuleEntry {
  name: string;
  path: string;
  description: string;
  exports: ExportedSymbol[];
  dependencies: string[];    // internal module dependencies
}

export interface ExportedSymbol {
  name: string;
  kind: 'function' | 'class' | 'interface' | 'type' | 'constant' | 'enum';
  signature: string;         // e.g. "(email: string, password: string): Promise<Session>"
  description: string;
}

export interface ChangeEntry {
  date: string;
  sha: string;
  author: string;
  summary: string;
}

export interface ChangeDetail {
  sha: string;
  summary: string;
  filesChanged: string[];
  impact: string;
  breaking: boolean;
}

export interface TrdLink {
  document: string;
  url: string;
  relatedModules: string[];
}
```

### Step 1.3 — Build the AST Parser

Create `src/parser/tree-sitter-parser.ts`:

1. **Initialize tree-sitter** with the appropriate language grammar based on file extension
2. **Parse source files** into AST trees
3. **Extract from each file**:
   - All `export` declarations (functions, classes, interfaces, types, constants)
   - Function signatures (name, parameters with types, return type)
   - Class declarations (name, methods, properties)
   - Import statements (to build dependency graph)
   - JSDoc/docstring comments (for descriptions)
4. **Group results by module** (directory = module by default)
5. **Return** an array of `ModuleEntry` objects

Language-specific extraction rules:

**JavaScript/TypeScript** (`src/parser/javascript.ts`):
- Detect `export function`, `export class`, `export const`, `export default`
- Parse `import { x } from './module'` for dependency mapping
- Extract JSDoc comments (`/** ... */`) as descriptions
- Handle re-exports (`export { x } from './other'`)

**Python** (`src/parser/python.ts`):
- Detect top-level `def`, `class`, and assignments
- Respect `__all__` for explicit export lists
- Parse `import` and `from ... import` for dependencies
- Extract docstrings (triple-quoted strings) as descriptions
- Handle `@dataclass`, `@property` decorators

### Step 1.4 — Build the KNOWLEDGE.md Generator

Create `src/knowledge/generator.ts`:

1. Accept a repo root path as input
2. Discover all source files (respect `.gitignore`)
3. Run AST parser on all files
4. Group extracted symbols by module (directory)
5. Build internal dependency graph from imports
6. Generate `KNOWLEDGE.md` using Handlebars template
7. Write to repo root (or configurable output path)

### Step 1.5 — Build the CLI Entry Point

Create `src/index.ts` using `commander`:

```
ai-knowledge generate <repo-path>     # Full generation of KNOWLEDGE.md
ai-knowledge update <repo-path>       # Incremental update (Phase 2)
ai-knowledge serve                    # Start MCP server (Phase 4)
ai-knowledge aggregate                # Multi-repo aggregation (Phase 3)
```

For Phase 1, implement only the `generate` command.

### Step 1.6 — Test with Claude Context Injection

1. Run `ai-knowledge generate ./` on a real repo
2. Copy the generated `KNOWLEDGE.md` content
3. Paste into a Claude conversation as context
4. Ask questions like:
   - "What does the auth module export?"
   - "Which modules depend on the database module?"
   - "What changed in the last 5 commits?"
5. Evaluate if Claude answers accurately
6. Iterate on schema/template if answers are poor

### Step 1.7 — Write Tests

- `tests/parser/javascript.test.ts` — test AST extraction on fixture files
- `tests/parser/python.test.ts` — test Python extraction
- `tests/knowledge/generator.test.ts` — test full generation pipeline
- Create `examples/sample-repo/` with realistic fixture files

---

## Phase 2: Automation — Commit-triggered Updates

**Timeline**: Week 3–5  
**Goal**: Hook into CI/CD. On each push, detect changes, re-parse only changed modules, and incrementally update `KNOWLEDGE.md`.

### Step 2.1 — Git Diff Detector

Create `src/git/diff-detector.ts`:

1. Run `git diff --name-only HEAD~1 HEAD` (or between any two refs)
2. Filter to source files only (exclude tests, configs, assets)
3. Map changed files to their parent modules
4. Return list of affected modules

```typescript
export interface DiffResult {
  changedFiles: string[];
  affectedModules: string[];
  commitSha: string;
  commitMessage: string;
  author: string;
  date: string;
}

export async function detectChanges(repoPath: string, baseRef?: string): Promise<DiffResult>
```

### Step 2.2 — Incremental AST Re-parse

Create `src/knowledge/updater.ts`:

1. Read existing `KNOWLEDGE.md` (parse it back to `KnowledgeFile` structure)
2. Receive list of affected modules from diff detector
3. Re-parse ONLY those modules via AST parser
4. Merge updated module data into existing knowledge structure
5. Keep non-affected modules unchanged
6. Regenerate `KNOWLEDGE.md` with updated data

```typescript
export async function incrementalUpdate(
  repoPath: string,
  existingKnowledge: KnowledgeFile,
  changedModules: string[]
): Promise<KnowledgeFile>
```

### Step 2.3 — LLM Diff Summarizer

Create `src/llm/summarizer.ts`:

1. Accept a git diff (raw patch) and the context of changed files
2. Send to Claude Haiku with a prompt like:

```
You are a code change summarizer. Given the following git diff, produce a concise summary:

1. What changed (in plain English)
2. Which modules/functions were affected
3. Is this a breaking change? (yes/no + reason)
4. Impact on existing consumers

Diff:
{diff content}

File context (AST-extracted exports before change):
{previous exports}
```

3. Parse the LLM response into a `ChangeDetail` object
4. Add to the `recentChanges` and `changeDetails` sections

Create `src/llm/client.ts`:
- Wrap the Anthropic SDK
- Support configurable model (default: `claude-3-haiku`)
- Handle rate limiting and retries
- Accept API key from environment variable `ANTHROPIC_API_KEY`

Create `src/llm/prompts.ts`:
- Store all prompt templates as constants
- Include: change summarizer, module describer, breaking change detector

### Step 2.4 — CI/CD Hook Integration

Create `.github/workflows/knowledge-update.yml`:

```yaml
name: Update KNOWLEDGE.md

on:
  push:
    branches: [main, develop]
    paths-ignore:
      - 'KNOWLEDGE.md'
      - '*.md'
      - '.github/**'

jobs:
  update-knowledge:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 2        # Need previous commit for diff

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install ai-knowledge-sync
        run: npm install -g ai-knowledge-sync   # or use npx

      - name: Update KNOWLEDGE.md
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: ai-knowledge update ./

      - name: Commit updated KNOWLEDGE.md
        run: |
          git config user.name "AI Knowledge Bot"
          git config user.email "ai-knowledge@bot"
          git add KNOWLEDGE.md
          git diff --staged --quiet || git commit -m "chore: update KNOWLEDGE.md [skip ci]"
          git push
```

### Step 2.5 — KNOWLEDGE.md Versioning

Create `src/knowledge/versioning.ts`:

1. Before each update, save a copy of previous `KNOWLEDGE.md` as `KNOWLEDGE.md.bak` (or use git history)
2. Add a `## Version History` section at the bottom of `KNOWLEDGE.md`:
   ```
   | Version | Date | Commit | Changes |
   |---------|------|--------|---------|
   | v12 | 2024-01-15 | abc1234 | Updated auth module exports |
   ```
3. Support rollback: `ai-knowledge rollback <version>`

### Step 2.6 — Changelog Generation

As part of the update pipeline, automatically append to a `CHANGELOG-KNOWLEDGE.md`:

```markdown
## [2024-01-15] abc1234
- **auth**: Added `rateLimit()` export, updated `authMiddleware` signature
- **api**: No changes
- **Impact**: Non-breaking
```

### Step 2.7 — Write Tests

- `tests/knowledge/updater.test.ts` — test incremental updates
- `tests/llm/summarizer.test.ts` — test LLM integration (with mocked LLM responses)
- Test that unchanged modules remain intact after update
- Test merge conflict resolution when concurrent updates happen

---

## Phase 3: Scale — Multi-Repo + Cross-Repo Index

**Timeline**: Week 6–8  
**Goal**: Support N repos. Build a `GLOBAL_KNOWLEDGE.md` aggregating cross-repo API contracts and dependencies.

### Step 3.1 — repos.yaml Manifest

Create `src/multi-repo/manifest.ts`:

Define and parse the `repos.yaml` format:

```yaml
# repos.yaml
version: 1
organization: "my-org"

repos:
  - name: "backend-api"
    url: "https://github.com/my-org/backend-api"
    path: "./repos/backend-api"       # local clone path
    language: "typescript"
    branch: "main"
    modules_root: "src/"

  - name: "frontend-app"
    url: "https://github.com/my-org/frontend-app"
    path: "./repos/frontend-app"
    language: "typescript"
    branch: "main"
    modules_root: "src/"

  - name: "ml-service"
    url: "https://github.com/my-org/ml-service"
    path: "./repos/ml-service"
    language: "python"
    branch: "main"
    modules_root: "src/"

cross_repo_interfaces:
  - name: "API Contract"
    provider: "backend-api"
    consumers: ["frontend-app"]
    contract_path: "src/api/routes.ts"

  - name: "ML Prediction Service"
    provider: "ml-service"
    consumers: ["backend-api"]
    contract_path: "src/api/predict.py"
```

### Step 3.2 — Global Aggregator

Create `src/multi-repo/aggregator.ts`:

1. Read `repos.yaml` manifest
2. For each repo, read its `KNOWLEDGE.md` (parse to `KnowledgeFile`)
3. Build a `GLOBAL_KNOWLEDGE.md` containing:

```markdown
# GLOBAL_KNOWLEDGE.md

> Aggregated from 3 repos. Last updated: {timestamp}

## Repo Index

| Repo | Language | Modules | Last Commit | Freshness |
|------|----------|---------|-------------|-----------|
| backend-api | TypeScript | 12 | abc1234 | 2 hours ago |
| frontend-app | TypeScript | 8 | def5678 | 1 hour ago |
| ml-service | Python | 5 | ghi9012 | 30 min ago |

## Cross-Repo API Contracts

### backend-api → frontend-app
- `GET /api/users` — Returns `User[]`
- `POST /api/auth/login` — Accepts `{email, password}`, Returns `Session`

### ml-service → backend-api
- `POST /predict` — Accepts `PredictionRequest`, Returns `PredictionResult`

## Cross-Repo Dependency Graph

```
frontend-app → backend-api (HTTP API)
backend-api → ml-service (gRPC/HTTP)
backend-api → shared-types (npm package)
```

## Recent Changes Across All Repos

| Date | Repo | SHA | Summary |
|------|------|-----|---------|
| ... | ... | ... | ... |
```

### Step 3.3 — Interface Contract Tracker

Create `src/multi-repo/dependency-graph.ts`:

1. From each repo's `KNOWLEDGE.md`, extract exported interfaces/types that are consumed by other repos
2. Match exports to imports across repos using the `cross_repo_interfaces` config
3. Build a directed dependency graph
4. Output as adjacency list and mermaid diagram

### Step 3.4 — Breaking Change Detection

Create `src/multi-repo/breaking-changes.ts`:

1. When a module's exports change (signature change, removal, type change):
   - Check if any other repo's `KNOWLEDGE.md` references that export
   - If yes → flag as potential breaking change
2. Generate a breaking change report:

```markdown
## ⚠️ Breaking Change Detected

**Repo**: backend-api  
**Module**: auth  
**Change**: `login()` signature changed — added required `mfaCode` parameter  
**Affected Consumers**:
- frontend-app (imports `login` in `src/services/auth.ts`)

**Suggested Action**: Update frontend-app `auth.ts` to pass `mfaCode`
```

### Step 3.5 — Metadata Tagging

Every entry in `KNOWLEDGE.md` and `GLOBAL_KNOWLEDGE.md` must have:
- `repo`: which repo this data belongs to
- `module`: which module within that repo
- `updated_at`: ISO timestamp of last update
- `commit_sha`: the commit that triggered this update
- `freshness_hours`: computed age (warn if > 24h)

### Step 3.6 — Write Tests

- `tests/multi-repo/aggregator.test.ts` — test global aggregation
- Test manifest parsing with various configurations
- Test breaking change detection scenarios
- Test cross-repo dependency graph construction

---

## Phase 4: Intelligence — MCP Server + Live Query

**Timeline**: Week 9–10  
**Goal**: Build an MCP server that lets Claude query knowledge on-demand instead of static context injection.

### Step 4.1 — MCP Server Scaffold

Create `src/mcp/server.ts`:

1. Use the MCP TypeScript SDK (`@modelcontextprotocol/sdk`)
2. Implement the server with stdio transport
3. Register tools and resources

```bash
npm install @modelcontextprotocol/sdk
```

```typescript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const server = new Server({
  name: 'ai-knowledge-sync',
  version: '1.0.0',
}, {
  capabilities: {
    tools: {},
    resources: {},
  }
});
```

### Step 4.2 — Query API Design

Implement these MCP tools in `src/mcp/handlers.ts`:

#### Tool: `get_module_info`
```json
{
  "name": "get_module_info",
  "description": "Get detailed information about a specific module in a repo",
  "input_schema": {
    "type": "object",
    "properties": {
      "repo": { "type": "string", "description": "Repository name" },
      "module": { "type": "string", "description": "Module name" }
    },
    "required": ["repo", "module"]
  }
}
```
**Returns**: Module description, exports with signatures, dependencies, recent changes.

#### Tool: `get_recent_changes`
```json
{
  "name": "get_recent_changes",
  "description": "Get recent code changes, optionally filtered by repo, module, or date range",
  "input_schema": {
    "type": "object",
    "properties": {
      "repo": { "type": "string" },
      "module": { "type": "string" },
      "since": { "type": "string", "description": "ISO date string" },
      "until": { "type": "string", "description": "ISO date string" },
      "limit": { "type": "number", "default": 10 }
    }
  }
}
```

#### Tool: `check_breaking_changes`
```json
{
  "name": "check_breaking_changes",
  "description": "Check if recent changes in a repo could break consumers",
  "input_schema": {
    "type": "object",
    "properties": {
      "repo": { "type": "string", "description": "Repository to check" }
    },
    "required": ["repo"]
  }
}
```

#### Tool: `search_knowledge`
```json
{
  "name": "search_knowledge",
  "description": "Search across all knowledge for a function, type, or concept",
  "input_schema": {
    "type": "object",
    "properties": {
      "query": { "type": "string", "description": "Search term" },
      "repo": { "type": "string", "description": "Optional: limit to specific repo" }
    },
    "required": ["query"]
  }
}
```

#### Tool: `get_dependency_graph`
```json
{
  "name": "get_dependency_graph",
  "description": "Get internal or cross-repo dependency graph",
  "input_schema": {
    "type": "object",
    "properties": {
      "repo": { "type": "string" },
      "scope": { "type": "string", "enum": ["internal", "cross-repo", "all"] }
    }
  }
}
```

#### Resource: `knowledge://{repo}/KNOWLEDGE.md`
Expose each repo's full `KNOWLEDGE.md` as an MCP resource.

#### Resource: `knowledge://global/GLOBAL_KNOWLEDGE.md`
Expose the aggregated global knowledge.

### Step 4.3 — Repo Federation

Create `src/mcp/filters.ts`:

1. Load all repos from `repos.yaml`
2. Index all `KNOWLEDGE.md` files in memory on startup
3. Implement filtering:
   - By repo name
   - By module name (across repos)
   - By date range (filter `recentChanges`)
   - By change type (breaking, non-breaking)
4. Support glob patterns for module matching

### Step 4.4 — Notion/Confluence Connector (Optional)

Create `src/mcp/connectors/notion.ts`:

1. Use Notion API to fetch linked TRD/PRD pages
2. Extract page title, summary, and last modified date
3. Include in `KNOWLEDGE.md` under `## TRD/PRD Links` section
4. Register as MCP tool: `get_related_docs`

Create `src/mcp/connectors/confluence.ts`:
- Similar implementation using Confluence REST API

### Step 4.5 — Semantic Search (Optional Enhancement)

If scale demands it, add vector-based semantic search:

1. Install `chromadb` or set up `pgvector`
2. On each `KNOWLEDGE.md` update, embed module descriptions and change summaries
3. Add MCP tool `semantic_search_knowledge` that accepts natural language queries
4. Return ranked results with relevance scores

### Step 4.6 — MCP Server Configuration

Create a config file for consumers:

```json
// claude_desktop_config.json addition
{
  "mcpServers": {
    "ai-knowledge-sync": {
      "command": "node",
      "args": ["path/to/ai-knowledge-sync/dist/index.js", "serve"],
      "env": {
        "REPOS_MANIFEST": "/path/to/repos.yaml",
        "ANTHROPIC_API_KEY": "sk-..."
      }
    }
  }
}
```

### Step 4.7 — Write Tests

- `tests/mcp/server.test.ts` — test all MCP tool handlers
- Test query filtering (by repo, module, date range)
- Test resource serving
- Test error handling (missing repo, stale data)

---

## Risks & Mitigations

| Risk | Level | Mitigation |
|------|-------|------------|
| **Context window overflow** | 🔴 HIGH | Use MCP for on-demand fetching instead of full injection. Keep per-module summaries short. |
| **Knowledge staleness in fast-moving repos** | 🔴 HIGH | Add a freshness timestamp to each module entry. Warn AI when data is older than configurable threshold. |
| **Multi-language AST complexity** | 🟡 MEDIUM | Start with your dominant language only. Use tree-sitter for multi-lang once validated. |
| **Cross-repo dependency drift** | 🟡 MEDIUM | Build a central manifest and trigger downstream knowledge updates on interface changes. |
| **LLM summarization cost** | 🟢 LOW | Use Haiku for summaries. Only process changed files/modules. Debounce rapid commits into batches. |
| **Developer adoption** | 🟢 LOW | Make KNOWLEDGE.md fully auto-generated, read-only, and visually useful (rendered in GitHub). |

---

## Configuration Reference

Create `src/config.ts` to load from `ai-knowledge.config.yaml` or environment variables:

```yaml
# ai-knowledge.config.yaml
repo:
  root: "."
  modules_root: "src/"
  language: "typescript"           # primary language
  ignore_patterns:
    - "node_modules/**"
    - "dist/**"
    - "**/*.test.ts"
    - "**/*.spec.ts"

output:
  knowledge_path: "./KNOWLEDGE.md"
  changelog_path: "./CHANGELOG-KNOWLEDGE.md"

llm:
  provider: "anthropic"
  model: "claude-3-haiku-20240307"
  max_tokens: 1024

freshness:
  warn_after_hours: 24
  stale_after_hours: 72

multi_repo:
  manifest: "./repos.yaml"
  global_output: "./GLOBAL_KNOWLEDGE.md"
```

---

## Quick-Start Execution Order

> [!IMPORTANT]
> Follow this order strictly. Do NOT skip ahead. Each step's output validates the next.

1. **Initialize project** — set up `package.json`, TypeScript, install dependencies
2. **Design `KNOWLEDGE.md` schema** — define `docs/KNOWLEDGE-SCHEMA.md` and `src/knowledge/schema.ts`
3. **Build AST parser** — start with JS/TS only, parse one real repo
4. **Build generator** — produce `KNOWLEDGE.md` from parsed data
5. **Build CLI** — `ai-knowledge generate <path>` works end-to-end
6. **Test with AI** — paste generated `KNOWLEDGE.md` into Claude, validate usefulness
7. **Iterate schema** — refine based on AI test results
8. **Build git diff detector** — detect changed files between commits
9. **Build incremental updater** — update only changed modules
10. **Build LLM summarizer** — summarize diffs using Claude Haiku
11. **Wire CI/CD** — GitHub Actions auto-updates `KNOWLEDGE.md` on push
12. **Build multi-repo manifest** — `repos.yaml` support
13. **Build global aggregator** — `GLOBAL_KNOWLEDGE.md` from multiple repos
14. **Build breaking change detector** — cross-repo impact analysis
15. **Build MCP server** — all query tools and resource serving
16. **Add Notion/Confluence connectors** — optional doc enrichment
17. **Add semantic search** — optional vector search enhancement

---

## Validation Checklist

After completing each phase, verify:

### Phase 1 ✅
- [ ] `ai-knowledge generate ./` produces valid `KNOWLEDGE.md`
- [ ] All modules in the repo are represented
- [ ] Exports include correct signatures
- [ ] Dependency graph is accurate
- [ ] AI can correctly answer questions using the generated file

### Phase 2 ✅
- [ ] Changed files are correctly detected from git diff
- [ ] Only affected modules are re-parsed
- [ ] `KNOWLEDGE.md` updates preserve unchanged modules
- [ ] LLM summaries are accurate and concise
- [ ] CI pipeline runs without errors
- [ ] Auto-committed `KNOWLEDGE.md` updates appear in git history

### Phase 3 ✅
- [ ] `repos.yaml` correctly defines all repos
- [ ] `GLOBAL_KNOWLEDGE.md` aggregates all repos
- [ ] Cross-repo dependencies are correctly mapped
- [ ] Breaking changes are detected and reported
- [ ] Freshness timestamps are accurate

### Phase 4 ✅
- [ ] MCP server starts and responds to all tools
- [ ] Queries filter correctly by repo, module, date range
- [ ] Resources serve full `KNOWLEDGE.md` files
- [ ] Claude can use MCP tools to answer questions dynamically
- [ ] Connectors pull data from external sources (if configured)

---

*Generated from [ai-knowledge-plan.html](file:///Users/mac-098183/work/research/ai-knowledge-plan.html) — Plan v0.1*
