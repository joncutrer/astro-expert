# Astro Routing, Layouts, Content Collections & Data Fetching

## File-Based Routing

Every file in `src/pages/` becomes a route automatically:

```
src/pages/index.astro          → /
src/pages/about.astro          → /about
src/pages/blog/index.astro     → /blog/
src/pages/blog/first-post.md   → /blog/first-post
src/pages/contact.ts           → /contact (API endpoint)
```

Supported file types: `.astro`, `.md`, `.mdx`, `.html`, `.js`, `.ts`

## Dynamic Routes

### Static Mode: getStaticPaths() Required

```astro
---
// src/pages/blog/[slug].astro
import { getCollection } from 'astro:content';

export async function getStaticPaths() {
  const posts = await getCollection('blog');
  return posts.map(post => ({
    params: { slug: post.id },     // matches [slug]
    props: { post },               // available as Astro.props
  }));
}

const { post } = Astro.props;
const { slug } = Astro.params;   // also available
---
<h1>{post.data.title}</h1>
```

### Server Mode: Params from Request

```astro
---
// No getStaticPaths needed in server mode
export const prerender = false;
const { slug } = Astro.params;
const post = await fetchPost(slug);
if (!post) return Astro.redirect('/404');
---
```

### Catch-All Routes

```
src/pages/docs/[...slug].astro
```

Matches `/docs`, `/docs/a`, `/docs/a/b`, `/docs/a/b/c`
The `slug` param is `undefined` for `/docs`, `"a/b/c"` for the rest.

### Multiple Dynamic Segments

```
src/pages/[lang]/[category]/[slug].astro
```

Matches `/en/blog/my-post`. All three params available in `Astro.params`.

### Pagination

File must be `[page].astro` or `[...page].astro`:

```astro
---
// src/pages/blog/[page].astro
import { getCollection } from 'astro:content';

export async function getStaticPaths({ paginate }) {
  const posts = await getCollection('blog');
  const sorted = posts.sort((a, b) =>
    b.data.publishDate.valueOf() - a.data.publishDate.valueOf()
  );
  return paginate(sorted, { pageSize: 10 });
}

const { page } = Astro.props;
// page.data         → array of posts for current page
// page.currentPage  → page number (1-indexed)
// page.lastPage     → total pages
// page.url.prev     → URL of previous page (or undefined)
// page.url.next     → URL of next page (or undefined)
// page.total        → total items
---

{page.data.map(post => <article>...</article>)}

<nav>
  {page.url.prev && <a href={page.url.prev}>← Previous</a>}
  <span>Page {page.currentPage} of {page.lastPage}</span>
  {page.url.next && <a href={page.url.next}>Next →</a>}
</nav>
```

## Redirects

### Config-Level (Recommended)

```js
// astro.config.mjs
export default defineConfig({
  redirects: {
    '/old-url': '/new-url',
    '/old-blog/[slug]': '/blog/[slug]',
    '/old': { destination: '/new', status: 301 },
  }
});
```

### Programmatic (In Page/Middleware)

```astro
---
const session = Astro.cookies.get('session')?.value;
if (!session) return Astro.redirect('/login', 302);
---
```

## Layouts

### Basic Layout Pattern

```astro
---
// src/layouts/BaseLayout.astro
interface Props {
  title: string;
  description?: string;
}
const { title, description = '' } = Astro.props;
---
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>{title}</title>
    {description && <meta name="description" content={description} />}
    <link rel="icon" href="/favicon.svg" />
  </head>
  <body>
    <slot />
  </body>
</html>
```

### Nested Layouts

```astro
---
// src/layouts/BlogLayout.astro
import BaseLayout from './BaseLayout.astro';
interface Props { title: string; publishDate: Date; }
const { title, publishDate } = Astro.props;
---
<BaseLayout title={title}>
  <article>
    <h1>{title}</h1>
    <time datetime={publishDate.toISOString()}>
      {publishDate.toLocaleDateString('en-US', { dateStyle: 'long' })}
    </time>
    <slot />
  </article>
</BaseLayout>
```

### Markdown Layout

```md
---
layout: ../layouts/BlogLayout.astro
title: My Post Title
publishDate: 2026-01-15
---

Content goes here...
```

The layout receives `frontmatter`, `headings`, `url`, `file` as props. Use `frontmatter.title` etc. inside the layout.

## Content Collections

### Configuration (Astro 5)

```ts
// src/content.config.ts  ← note: root of src/, NOT src/content/config.ts
import { defineCollection, z, reference } from 'astro:content';
import { glob, file } from 'astro/loaders';

const blog = defineCollection({
  loader: glob({ pattern: '**/*.{md,mdx}', base: './src/content/blog' }),
  schema: z.object({
    title: z.string(),
    description: z.string().optional(),
    publishDate: z.date(),
    updatedDate: z.date().optional(),
    draft: z.boolean().default(false),
    author: reference('authors'),           // link to another collection
    tags: z.array(z.string()).default([]),
    cover: z.object({
      src: z.string(),
      alt: z.string(),
    }).optional(),
  }),
});

const authors = defineCollection({
  loader: file('./src/data/authors.json'),
  schema: z.object({
    name: z.string(),
    bio: z.string().optional(),
    avatar: z.string().optional(),
  }),
});

export const collections = { blog, authors };
```

### Schema Patterns with Zod

```ts
// Common schema patterns
z.string()
z.string().min(10).max(100)
z.string().url()
z.number().min(0).max(100)
z.boolean()
z.date()
z.array(z.string())
z.enum(['draft', 'published', 'archived'])
z.union([z.string(), z.number()])
z.object({ src: z.string(), alt: z.string() })
z.record(z.string())      // object with string keys + values

// Astro-specific
reference('collection-name')   // typed cross-collection reference

// Transform
z.string().transform(str => new Date(str))
```

### Querying Collections

```astro
---
import { getCollection, getEntry, getEntries } from 'astro:content';

// All entries
const allPosts = await getCollection('blog');

// With filter (runs at build time)
const publishedPosts = await getCollection('blog', ({ data }) => !data.draft);

// Sorted
const sorted = publishedPosts.sort(
  (a, b) => b.data.publishDate.valueOf() - a.data.publishDate.valueOf()
);

// Single entry by id
const post = await getEntry('blog', 'my-post-slug');
// or by reference value
const author = await getEntry(post.data.author);

// Multiple entries by reference
const relatedPosts = await getEntries(post.data.related);
---
```

### Rendering Content

```astro
---
const post = await getEntry('blog', slug);
if (!post) return Astro.redirect('/404');

// render() returns the compiled content as a component + headings
const { Content, headings } = await post.render();
---

<h1>{post.data.title}</h1>

<!-- Render headings for TOC -->
<nav>
  {headings.map(h => (
    <a href={`#${h.slug}`} style={`margin-left: ${(h.depth - 2) * 16}px`}>
      {h.text}
    </a>
  ))}
</nav>

<!-- Render body content -->
<Content />
```

### Custom Loaders (Astro 5)

Fetch content from any external source:

```ts
const products = defineCollection({
  loader: async () => {
    const res = await fetch('https://api.store.com/products');
    const items = await res.json();
    // Each entry must have an `id` field (string)
    return items.map(item => ({
      id: item.slug,
      ...item,
    }));
  },
  schema: z.object({
    name: z.string(),
    price: z.number(),
    category: z.string(),
  }),
});
```

Use this to connect Contentful, Sanity, Notion, or any CMS without a dedicated integration.

## Data Fetching

### Frontmatter Fetch (Runs Server-Side)

```astro
---
// Runs at build time (SSG) or request time (SSR)
const apiRes = await fetch('https://api.example.com/data');

// Always handle errors
if (!apiRes.ok) {
  throw new Error(`API error: ${apiRes.status}`);
}

const data = await apiRes.json();

// Parallel fetches
const [users, settings] = await Promise.all([
  fetch('/api/users').then(r => r.json()),
  fetch('/api/settings').then(r => r.json()),
]);
---
```

### Local API in SSR

When calling your own API endpoints from SSR pages, use `Astro.url` to build absolute URLs:

```astro
---
export const prerender = false;
const url = new URL('/api/posts', Astro.url);
const posts = await fetch(url).then(r => r.json());
---
```

Or skip HTTP altogether and import the data function directly:
```astro
---
import { getPosts } from '../lib/posts';
const posts = await getPosts();
---
```

### Data Caching Patterns

In SSR mode, use `stale-while-revalidate` headers for CDN caching:

```astro
---
export const prerender = false;
// ...
---
<html>...</html>

<script is:inline define:vars={{ data }}>
// Cache the response at CDN level
</script>

<!-- Set cache headers in API routes or middleware -->
```

From an API route:
```ts
export const GET: APIRoute = async () => {
  const data = await fetchExpensiveData();
  return new Response(JSON.stringify(data), {
    headers: {
      'Content-Type': 'application/json',
      'Cache-Control': 'public, max-age=3600, stale-while-revalidate=86400',
    },
  });
};
```

## API Endpoints

```ts
// src/pages/api/posts.ts
import type { APIRoute } from 'astro';

export const GET: APIRoute = async ({ url, request, cookies, locals }) => {
  const limit = parseInt(url.searchParams.get('limit') ?? '10');

  // Access auth from middleware
  const user = locals.user;

  const data = await fetchPosts(limit, user?.id);

  return new Response(JSON.stringify(data), {
    status: 200,
    headers: { 'Content-Type': 'application/json' },
  });
};

export const POST: APIRoute = async ({ request }) => {
  const body = await request.json();
  // Or for form data:
  // const formData = await request.formData();

  const result = await createPost(body);
  return new Response(JSON.stringify(result), { status: 201 });
};

// Disable prerendering for dynamic routes
export const prerender = false;
```

## Middleware

```ts
// src/middleware.ts
import { defineMiddleware, sequence } from 'astro:middleware';

export const onRequest = defineMiddleware(async (context, next) => {
  // Runs before every request
  const { request, cookies, locals, url, redirect, rewrite } = context;

  // Set data on locals — accessible in pages as Astro.locals
  const token = cookies.get('auth')?.value;
  if (token) {
    locals.user = await verifyToken(token);
  }

  // Protect routes
  if (url.pathname.startsWith('/dashboard') && !locals.user) {
    return redirect('/login');
  }

  // Continue to the page/route handler
  return next();
});
```

TypeScript types for locals:
```ts
// src/env.d.ts
declare namespace App {
  interface Locals {
    user?: { id: string; name: string; role: 'admin' | 'user' };
  }
}
```
