# Agent Skills

A collection of [Cursor Agent Skills](https://cursor.com/docs/agent/skills) for WordPress development and general agent workflows. Each skill lives in its own directory with a `SKILL.md` file that guides the agent on when and how to use it.

## Skills

### General

| Skill | Description |
|-------|-------------|
| [write-a-skill](./write-a-skill/) | Guides creation of new agent skills with proper structure, progressive disclosure, and bundled resources. |
| [context7-mcp](./context7-mcp/) | Fetches up-to-date library and framework documentation via the Context7 MCP server instead of relying on training data. Use for setup questions, API references, and code involving libraries like React, Next.js, Prisma, and similar. |

### WordPress — Routing & Triage

| Skill | Description |
|-------|-------------|
| [wordpress-router](./wordpress-router/) | Entry point for WordPress tasks. Classifies the repo (plugin, theme, block theme, core checkout, etc.) and routes to the appropriate domain skill. |
| [wp-project-triage](./wp-project-triage/) | Runs a deterministic inspection of a WordPress repository and produces a structured JSON report covering project kind, tooling, tests, and version hints. |

### WordPress — Development

| Skill | Description |
|-------|-------------|
| [wp-plugin-development](./wp-plugin-development/) | Plugin architecture, hooks, activation/deactivation, admin UI, Settings API, data storage, cron, security, and release packaging. |
| [wp-block-development](./wp-block-development/) | Gutenberg blocks: `block.json`, registration, attributes, dynamic rendering, deprecations, and build tooling with `@wordpress/scripts` / `@wordpress/create-block`. |
| [wp-block-themes](./wp-block-themes/) | Block themes: `theme.json`, templates, template parts, patterns, style variations, and Site Editor troubleshooting. |
| [wp-rest-api](./wp-rest-api/) | REST API endpoints: `register_rest_route`, controllers, schema validation, permissions, response shaping, and meta field exposure. |
| [wp-interactivity-api](./wp-interactivity-api/) | Interactivity API: `data-wp-*` directives, `@wordpress/interactivity` stores, block `viewScriptModule` integration, and hydration behavior. |
| [wp-abilities-api](./wp-abilities-api/) | Abilities API: registering abilities and categories, REST exposure, permissions, and client integration via `@wordpress/abilities`. |
| [wpds](./wpds/) | WordPress Design System (WPDS): components, design tokens, patterns, and UI best practices via the WPDS MCP server. |

### WordPress — Tooling & Operations

| Skill | Description |
|-------|-------------|
| [wp-wpcli-and-ops](./wp-wpcli-and-ops/) | WP-CLI operations: search-replace, database export/import, plugin/theme management, cron, cache, multisite, and automation. |
| [wp-phpstan](./wp-phpstan/) | PHPStan static analysis: configuration, baselines, WordPress-specific typing, and handling third-party plugin classes. |
| [wp-performance](./wp-performance/) | Performance investigation and improvement: profiling, query optimization, autoloaded options, object caching, cron, and HTTP API calls. |
| [wp-playground](./wp-playground/) | WordPress Playground workflows: disposable WP instances via `@wp-playground/cli`, auto-mounting plugins/themes, version switching, and debugging. |
| [blueprint](./blueprint/) | Creating, editing, and reviewing WordPress Playground blueprint JSON files for declarative demo and test environments. |

## Usage

Add skills to your Cursor project or user skills directory. The agent reads each skill's `SKILL.md` frontmatter to decide when to activate it automatically based on your request.

Most WordPress skills target **WordPress 6.9+** (PHP 7.2.24+) and assume filesystem access with bash and Node.js. Some workflows also require WP-CLI or specific MCP servers (Context7, WPDS).
