# astro-expert

A HappyCapy skill for expert guidance on building websites and applications with the [Astro](https://astro.build) web framework (v5 and v6).

## What this skill covers

- Astro component syntax (`.astro` files, frontmatter, props, slots, scoped styles)
- File-based routing, dynamic routes, layouts
- Content Collections (Content Layer API, `glob()` / `file()` loaders)
- SSR vs SSG, on-demand rendering, adapters (Vercel, Netlify, Cloudflare, Node)
- Islands Architecture and client directives (`client:load`, `client:idle`, `client:visible`, etc.)
- UI framework integrations (React, Vue, Svelte, Solid)
- Cross-island state with nanostores
- View Transitions / `<ClientRouter />`
- Server Islands (`server:defer`)
- Astro DB, Astro Actions, `astro:env`
- **Astro v6**: Live Content Collections, Built-in Fonts API, Zod 4 migration, breaking changes

## Installation

Copy the skill directory to your Claude Code skills folder:

```bash
cp -r astro-expert ~/.claude/skills/
```

Or install from the packaged `.skill` file if available.

## Structure

```
astro-expert/
├── SKILL.md                    # Main skill — loaded on every invocation
├── evals/
│   └── evals.json              # Eval test cases for benchmarking
└── references/
    ├── core.md                 # .astro syntax, images, scripts
    ├── routing-data.md         # Routing, Content Collections, API endpoints
    ├── ssr-integrations.md     # SSR, adapters, UI frameworks, nanostores
    ├── modern-features.md      # View Transitions, Server Islands, Astro DB, Actions
    └── v6.md                   # Astro v6 breaking changes and new features
```

## Evals

The `evals/evals.json` file contains 5 test cases used to benchmark skill performance:

1. Content Collections blog (build-time, Astro 5 API)
2. React Islands shopping cart with nanostores
3. SSR product page with Vercel adapter
4. Zod 4 schema migration (v5 → v6)
5. Live Content Collections for a product catalog (v6)

Benchmark results (iteration 2):

| Configuration | Score |
|---|---|
| With skill | 100% |
| Without skill | 17% |
| Delta | **+83%** |

The v6-specific evals are highly discriminating — the base model scores 0/7 on Live Collections (API unknown to the model) vs 7/7 with the skill.

## Documentation source

Reference content was grounded in the official Astro LLM-optimized documentation index:
- `https://docs.astro.build/llms.txt`
- `https://docs.astro.build/llms-small.txt`

## License

MIT
