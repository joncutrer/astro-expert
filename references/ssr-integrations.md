# Astro SSR, Adapters & UI Framework Integrations

## Output Modes

### Static (Default)

All pages pre-rendered at build time. No server required — deploy to any CDN or object storage.

```js
// astro.config.mjs
export default defineConfig({
  output: 'static',  // default, can be omitted
});
```

To enable on-demand rendering for specific pages, add an adapter and use `export const prerender = false` in those pages.

### Server

All pages rendered on-demand. Requires an adapter. Good for heavily personalized or frequently-updated content.

```js
export default defineConfig({
  output: 'server',
  adapter: vercel(),
});
```

To statically pre-render specific pages in server mode: `export const prerender = true`.

### Mixing Static and Dynamic (Astro 5)

The old `hybrid` mode is gone. Now you just:
1. Pick a base mode (`static` or `server`)
2. Override individual pages with `export const prerender = true/false`

This works as long as an adapter is installed (even in `static` mode, adding an adapter unlocks `prerender = false`).

```astro
---
// This page is always server-rendered (even in output:'static' project)
export const prerender = false;

const user = Astro.locals.user;
const cartItems = await getCart(user.id);
---
```

## Adapters

Install via CLI — this also updates `astro.config.mjs` automatically:

```bash
npx astro add vercel
npx astro add netlify
npx astro add cloudflare
npx astro add node
```

### Vercel

```js
import vercel from '@astrojs/vercel';
export default defineConfig({
  output: 'server',
  adapter: vercel({
    webAnalytics: { enabled: true },
    imageService: true,      // use Vercel's image optimization
    edgeMiddleware: true,    // run middleware on edge
    functionPerRoute: false, // single function (default) or per-route
  }),
});
```

### Netlify

```js
import netlify from '@astrojs/netlify';
export default defineConfig({
  output: 'server',
  adapter: netlify({
    imageCDN: false,    // use Netlify image CDN
  }),
});
```

### Cloudflare

```js
import cloudflare from '@astrojs/cloudflare';
export default defineConfig({
  output: 'server',
  adapter: cloudflare({
    mode: 'directory',   // 'directory' for Pages | 'advanced' for Workers
    imageService: 'cloudflare',
  }),
});
```

Access Cloudflare bindings in pages:
```astro
---
const env = Astro.locals.runtime.env;
const kv = env.MY_KV_NAMESPACE;
const value = await kv.get('key');
---
```

### Node.js

```js
import node from '@astrojs/node';
export default defineConfig({
  output: 'server',
  adapter: node({ mode: 'standalone' }),  // or 'middleware'
});
```

Start the server: `node ./dist/server/entry.mjs`

## SSR-Only APIs

Available only in server-rendered pages (`prerender = false` or `output: 'server'`):

```astro
---
// Request information
const method = Astro.request.method;        // GET, POST, etc.
const headers = Astro.request.headers;
const body = await Astro.request.json();    // for POST requests

// Cookies
const token = Astro.cookies.get('auth')?.value;
Astro.cookies.set('session', sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: 'lax',
  maxAge: 60 * 60 * 24 * 7,   // 1 week
  path: '/',
});
Astro.cookies.delete('old-cookie');

// Redirect
return Astro.redirect('/login', 302);

// Client IP
const ip = Astro.clientAddress;

// Request-scoped data (from middleware)
const user = Astro.locals.user;
---
```

## UI Framework Integrations

### Installation

```bash
npx astro add react    # → @astrojs/react + react + react-dom
npx astro add vue      # → @astrojs/vue + vue
npx astro add svelte   # → @astrojs/svelte + svelte
npx astro add solid-js # → @astrojs/solid-js + solid-js
npx astro add preact   # → @astrojs/preact + preact
```

Config is updated automatically:
```js
import react from '@astrojs/react';
import vue from '@astrojs/vue';
export default defineConfig({
  integrations: [react(), vue()],
});
```

### Using Framework Components in .astro Files

```astro
---
import ReactCounter from '../components/ReactCounter.jsx';
import VueSearchBox from '../components/VueSearchBox.vue';
import SvelteModal from '../components/SvelteModal.svelte';
---

<!-- Server-rendered HTML only — no JS sent to browser -->
<ReactCounter initialCount={5} />

<!-- Hydrated immediately when page loads -->
<ReactCounter initialCount={5} client:load />

<!-- Hydrated when browser is idle (requestIdleCallback) -->
<VueSearchBox placeholder="Search..." client:idle />

<!-- Hydrated when element enters viewport (IntersectionObserver) -->
<SvelteModal client:visible />

<!-- Only hydrates when media query matches -->
<ReactCounter client:media="(min-width: 768px)" />

<!-- Never server-rendered (useful for window/localStorage usage) -->
<ReactCounter client:only="react" />
```

### Passing Props to Framework Components

Props work like normal component props. Complex objects, arrays, and functions are all fine for `client:*` components.

```astro
---
const data = { items: [1, 2, 3], label: 'Count' };
---
<ReactCounter
  initialCount={42}
  data={data}
  label="Counter"
  onIncrement={(val) => console.log('incremented to', val)}
  client:load
/>
```

### Passing Slots to Framework Components

Framework components can receive Astro-rendered content as children via the default slot:

```astro
<ReactDrawer client:load>
  <!-- This Astro content is rendered server-side and passed as children -->
  <h2>Drawer Title</h2>
  <p>Drawer content</p>
</ReactDrawer>
```

React component sees `children` prop. Vue components need a `<slot />`. Svelte components use `<slot />`.

Named slots are supported too:
```astro
<ReactLayout client:load>
  <h1 slot="header">Title</h1>
  <p>Body content</p>
</ReactLayout>
```

### Framework Component Files

React components use `.jsx` or `.tsx`:
```jsx
// src/components/Counter.jsx
import { useState } from 'react';

export default function Counter({ initialCount = 0, label = 'Count' }) {
  const [count, setCount] = useState(initialCount);
  return (
    <div>
      <p>{label}: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>+</button>
    </div>
  );
}
```

Vue components use `.vue`:
```vue
<!-- src/components/Counter.vue -->
<script setup>
import { ref } from 'vue';
const props = defineProps({ initialCount: { type: Number, default: 0 } });
const count = ref(props.initialCount);
</script>
<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="count++">+</button>
  </div>
</template>
```

Svelte components use `.svelte`:
```svelte
<!-- src/components/Counter.svelte -->
<script>
  export let initialCount = 0;
  let count = initialCount;
</script>
<p>Count: {count}</p>
<button on:click={() => count++}>+</button>
```

### Mixing Multiple Frameworks

Multiple frameworks on one page work because each island is isolated. However:
- Framework components **cannot** import `.astro` components (but the reverse works)
- For multiple JSX frameworks (React + Preact + Solid), configure `include`/`exclude` to avoid conflicts

```js
// Multiple JSX frameworks
import react from '@astrojs/react';
import preact from '@astrojs/preact';
export default defineConfig({
  integrations: [
    react({ include: ['**/react/*'] }),
    preact({ include: ['**/preact/*'] }),
  ],
});
```

### Sharing State Between Islands

Islands are isolated, so they don't share React/Vue state. For cross-island state:

**Nano Stores** (official recommendation — framework-agnostic):
```bash
npm install nanostores @nanostores/react  # or @nanostores/vue, @nanostores/solid
```

```ts
// src/stores/cart.ts
import { atom, computed } from 'nanostores';

export const cartItems = atom<CartItem[]>([]);
export const cartCount = computed(cartItems, items => items.length);
export function addItem(item: CartItem) {
  cartItems.set([...cartItems.get(), item]);
}
```

```jsx
// React island
import { useStore } from '@nanostores/react';
import { cartCount } from '../stores/cart';
export default function CartBadge() {
  const count = useStore(cartCount);
  return <span>{count}</span>;
}
```

**Signals** (Solid/Preact built-in, works cross-island via module scope):
```ts
import { signal } from '@preact/signals';
export const count = signal(0);
```

**Custom Events** (lightweight, native browser API):
```js
// Dispatch from one island
document.dispatchEvent(new CustomEvent('cart:updated', { detail: { count: 5 } }));

// Listen in another island
document.addEventListener('cart:updated', (e) => {
  setCount(e.detail.count);
});
```
