# Astro Modern Features: View Transitions, Server Islands, DB, Actions, astro:env

## View Transitions

View Transitions turn your multi-page Astro site into a smooth client-side routed experience with animated page transitions, without sacrificing static HTML or SEO.

### Setup

Add `<ClientRouter />` to your layout's `<head>` (renamed from `<ViewTransitions />` in Astro 5):

```astro
---
// src/layouts/BaseLayout.astro
import { ClientRouter } from 'astro:transitions';
---
<html>
  <head>
    <ClientRouter />
  </head>
  <body>
    <slot />
  </body>
</html>
```

Now all `<a>` clicks trigger client-side navigation with animated transitions instead of full page loads.

### transition:animate — Page-Level Animations

```astro
<!-- Built-in animations -->
<main transition:animate="fade">      <!-- default -->
<header transition:animate="slide">
<aside transition:animate="none">     <!-- disable animation for this element -->

<!-- Custom animation -->
---
import { fade } from 'astro:transitions';
---
<div transition:animate={fade({ duration: '0.5s', easing: 'ease-in-out' })} />
```

Built-in: `fade`, `slide`, `none`

### transition:name — Shared Element Transitions (Morph)

Elements with the same `transition:name` morph from their old position to the new position during navigation. Useful for hero images, card-to-detail animations.

```astro
<!-- List page: Blog.astro -->
{posts.map(post => (
  <article>
    <img
      src={post.data.cover}
      alt={post.data.title}
      transition:name={`cover-${post.id}`}  <!-- unique per item -->
    />
    <h2 transition:name={`title-${post.id}`}>{post.data.title}</h2>
  </article>
))}

<!-- Detail page: [slug].astro — same names = morph animation -->
<img
  src={post.data.cover}
  alt={post.data.title}
  transition:name={`cover-${post.id}`}
/>
<h1 transition:name={`title-${post.id}`}>{post.data.title}</h1>
```

Rules:
- Names must be unique within a single page
- Both pages must have the element for the morph to work; otherwise it fades
- Use dynamic IDs to avoid collisions in loops

### transition:persist — Keep Elements Alive Across Navigation

Prevents the element from being replaced — keeps it alive (and keeps its state):

```astro
<!-- Audio player continues playing across page navigations -->
<audio controls src="/podcast.mp3" transition:persist />

<!-- React component keeps its state -->
<MusicPlayer client:load transition:persist />

<!-- Distinguish elements at different DOM positions using an ID -->
<aside transition:persist="sidebar-state" />
```

Use sparingly — it can cause stale state bugs. Best for media players, shopping carts, persistent UI panels.

### Lifecycle Events

```js
// Runs after every navigation (including initial page load)
document.addEventListener('astro:page-load', () => {
  // Re-initialize third-party scripts, analytics, etc.
  initAnalytics();
  hljs.highlightAll();
});

// Runs before the DOM is replaced with the new page
document.addEventListener('astro:before-swap', (event) => {
  // event.newDocument — the incoming document
  // event.preventDefault() — cancel the swap
});

// Runs before navigation starts
document.addEventListener('astro:before-preparation', (event) => {
  // event.from — current URL, event.to — destination URL
});
```

---

## Server Islands

Server Islands let you add deferred, independently-rendered server components to otherwise-static pages. The main page HTML (cacheable at CDN) loads instantly; islands load asynchronously.

### Why This Matters

Without Server Islands, adding personalized content (recommendations, cart count, user greeting) to a static page forces the whole page into SSR. With Server Islands, you keep 99% of the page static and CDN-cached, and only the small personalized piece renders on-demand.

### Setup

```astro
---
// The page itself can be static (even prerendered)
import PersonalizedWidget from '../components/PersonalizedWidget.astro';
import Skeleton from '../components/Skeleton.astro';
---

<!-- Static content — cached at CDN -->
<main>
  <h1>Product Catalog</h1>
  <ProductList products={products} />

  <!-- This island renders independently on the server -->
  <PersonalizedWidget server:defer userId={userId}>
    <!-- Shown while island loads -->
    <Skeleton slot="fallback" />
  </PersonalizedWidget>
</main>
```

### Server Island Component

```astro
---
// PersonalizedWidget.astro
// This component is sent as props, not from the page's request
const { userId } = Astro.props;
const recommendations = await getRecommendationsForUser(userId);
---
<aside>
  <h3>Recommended for you</h3>
  {recommendations.map(item => <ProductCard product={item} />)}
</aside>
```

### How It Works

1. Page renders to static HTML with a placeholder + `<script>` tag
2. Browser loads the page instantly (no server wait)
3. Script fetches the island from a dedicated server endpoint
4. Island HTML replaces the fallback content
5. Multiple islands load in parallel

### Constraints

- Props must be JSON-serializable (no functions, no circular references)
- The component runs on the server — it can access cookies, DB, etc.
- Server Islands require a server adapter (they generate server endpoints)

---

## Astro DB

Managed SQLite database using Drizzle ORM. Works locally and deploys to Turso (cloud SQLite) in production.

### Setup

```bash
npx astro add db
```

Creates `db/config.ts` and `db/seed.ts`.

### Defining Tables

```ts
// db/config.ts
import { defineDb, defineTable, column, NOW } from 'astro:db';

const Comments = defineTable({
  columns: {
    id: column.number({ primaryKey: true }),
    postSlug: column.text(),
    author: column.text(),
    email: column.text(),
    body: column.text(),
    createdAt: column.date({ default: NOW }),
    approved: column.boolean({ default: false }),
  },
  indexes: [
    { on: ['postSlug'] },  // speed up queries by slug
  ],
});

const Users = defineTable({
  columns: {
    id: column.number({ primaryKey: true }),
    email: column.text({ unique: true }),
    name: column.text(),
    role: column.text({ default: 'user' }),
  },
});

export default defineDb({ tables: { Comments, Users } });
```

Column types: `text`, `number`, `boolean`, `date`, `json`

### Seeding

```ts
// db/seed.ts
import { db, Comments, Users } from 'astro:db';

export default async function seed() {
  await db.insert(Users).values([
    { id: 1, email: 'alice@example.com', name: 'Alice', role: 'admin' },
  ]);

  await db.insert(Comments).values([
    { postSlug: 'hello-world', author: 'Bob', email: 'bob@example.com',
      body: 'Great post!', approved: true },
  ]);
}
```

Run locally: `npx astro dev` — seed runs automatically.

### Querying

```astro
---
import { db, Comments, eq, like, and, desc, count } from 'astro:db';

// Select all from table
const comments = await db.select().from(Comments);

// Filter
const approvedComments = await db
  .select()
  .from(Comments)
  .where(and(
    eq(Comments.postSlug, 'my-post'),
    eq(Comments.approved, true)
  ))
  .orderBy(desc(Comments.createdAt))
  .limit(10);

// Join tables
const commentsWithUsers = await db
  .select({
    comment: Comments,
    user: Users,
  })
  .from(Comments)
  .innerJoin(Users, eq(Comments.userId, Users.id));

// Aggregate
const [{ value: total }] = await db
  .select({ value: count() })
  .from(Comments)
  .where(eq(Comments.postSlug, 'my-post'));
---
```

### Mutations (in Actions or API Routes)

```ts
// Insert
const [newComment] = await db
  .insert(Comments)
  .values({ postSlug, author, email, body })
  .returning();

// Update
await db
  .update(Comments)
  .set({ approved: true })
  .where(eq(Comments.id, commentId));

// Delete
await db
  .delete(Comments)
  .where(eq(Comments.id, commentId));

// Batch (atomic)
await db.batch([
  db.insert(Comments).values(comment),
  db.update(Posts).set({ commentCount: sql`commentCount + 1` })
    .where(eq(Posts.slug, comment.postSlug)),
]);
```

---

## Astro Actions

Type-safe server functions callable from client components or HTML forms. Handles validation, error propagation, and progressive enhancement automatically.

### Defining Actions

```ts
// src/actions/index.ts
import { defineAction, ActionError } from 'astro:actions';
import { z } from 'astro:content';
import { db, Comments } from 'astro:db';

export const server = {
  // JSON action (default) — for client-side calls
  getComments: defineAction({
    input: z.object({ postSlug: z.string() }),
    handler: async ({ postSlug }) => {
      return db.select().from(Comments)
        .where(eq(Comments.postSlug, postSlug))
        .orderBy(desc(Comments.createdAt));
    },
  }),

  // Form action — for HTML form submissions (progressive enhancement)
  addComment: defineAction({
    accept: 'form',
    input: z.object({
      postSlug: z.string(),
      author: z.string().min(2, 'Name must be at least 2 characters'),
      email: z.string().email('Invalid email'),
      body: z.string().min(10).max(1000),
    }),
    handler: async (input, context) => {
      // context.locals available for auth
      if (!context.locals.user && input.email !== context.cookies.get('email')?.value) {
        throw new ActionError({
          code: 'UNAUTHORIZED',
          message: 'You must be logged in.',
        });
      }
      const [comment] = await db.insert(Comments).values(input).returning();
      return comment;
    },
  }),
};
```

Available error codes: `BAD_REQUEST`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `INTERNAL_SERVER_ERROR`, `UNSUPPORTED_MEDIA_TYPE`, `UNPROCESSABLE_CONTENT`, `TOO_MANY_REQUESTS`

### Calling Actions from Client (React/Vue/Svelte)

```jsx
// React component
import { actions, isInputError } from 'astro:actions';

function CommentForm({ postSlug }) {
  async function handleSubmit(e) {
    e.preventDefault();
    const formData = new FormData(e.target);

    const { data, error } = await actions.addComment(formData);

    if (error?.code === 'UNAUTHORIZED') {
      alert('Please log in to comment');
      return;
    }

    if (isInputError(error)) {
      // Validation errors per field
      console.log(error.fields.body);  // ['Too short']
      return;
    }

    // data is the returned comment
    console.log('Comment added:', data);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="postSlug" value={postSlug} type="hidden" />
      <input name="author" placeholder="Your name" required />
      <textarea name="body" placeholder="Your comment" required />
      <button type="submit">Post Comment</button>
    </form>
  );
}
```

### Form Actions with Progressive Enhancement

Works without JavaScript using HTML's native form submission:

```astro
---
import { actions } from 'astro:actions';

// Check for action result after redirect
const result = Astro.getActionResult(actions.addComment);
---

{result?.error && <p class="error">{result.error.message}</p>}
{result?.data && <p class="success">Comment added!</p>}

<!-- action attribute points to the action handler -->
<form method="POST" action={actions.addComment}>
  <input name="postSlug" value={Astro.params.slug} type="hidden" />
  <input name="author" placeholder="Your name" required />
  <input name="email" type="email" placeholder="Email" required />
  <textarea name="body" required></textarea>
  <button type="submit">Post Comment</button>
</form>
```

---

## astro:env — Type-Safe Environment Variables

Astro 5 introduces schema-validated env vars that fail loudly at startup if required vars are missing.

### Configuration

```ts
// astro.config.mjs
import { defineConfig, envField } from 'astro/config';

export default defineConfig({
  env: {
    schema: {
      // PUBLIC: accessible in browser + server bundles
      PUBLIC_SITE_URL: envField.string({
        context: 'client',
        access: 'public',
      }),
      PUBLIC_ANALYTICS_ID: envField.string({
        context: 'client',
        access: 'public',
        optional: true,
      }),

      // SERVER: available server-side only (not in browser bundle)
      DATABASE_URL: envField.string({
        context: 'server',
        access: 'public',
      }),

      // SECRET: never included in any bundle, validated at startup
      STRIPE_SECRET_KEY: envField.string({
        context: 'server',
        access: 'secret',
      }),
      OPENAI_API_KEY: envField.string({
        context: 'server',
        access: 'secret',
      }),

      // With defaults and type coercion
      PORT: envField.number({
        context: 'server',
        access: 'public',
        default: 3000,
      }),
      ENABLE_BETA: envField.boolean({
        context: 'client',
        access: 'public',
        default: false,
      }),
    }
  }
});
```

### Using astro:env

```ts
// In client-accessible files:
import { PUBLIC_SITE_URL, PUBLIC_ANALYTICS_ID } from 'astro:env/client';

// In server-only files (API routes, middleware, actions):
import { DATABASE_URL, STRIPE_SECRET_KEY } from 'astro:env/server';

// TypeScript knows the types automatically (string, number, boolean)
const url: string = DATABASE_URL;
const port: number = PORT;
```

The traditional `import.meta.env.PUBLIC_*` still works but `astro:env` is preferred in Astro 5 for its type safety and early failure.
