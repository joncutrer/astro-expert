# Astro Core Reference

## .astro Component Syntax

### Component Script (Frontmatter)

The frontmatter block runs at build time (SSG) or on each request (SSR). It does NOT run in the browser.

```astro
---
// All imports, logic, and data fetching goes here
import OtherComponent from './OtherComponent.astro';
import { Image } from 'astro:assets';
import myImage from '../assets/photo.jpg';

// Top-level await works natively
const response = await fetch('https://api.example.com/data');
const data = await response.json();

// TypeScript interface for props
interface Props {
  title: string;
  description?: string;
  tags?: string[];
}

// Destructure with defaults
const { title, description = 'Default description', tags = [] } = Astro.props;

// Access request info (SSR only)
const url = Astro.url;
const params = Astro.params;
---
```

### Template Expressions

```astro
<!-- Variables -->
<h1>{title}</h1>

<!-- Conditional rendering -->
{condition && <p>Shows when true</p>}
{condition ? <p>True</p> : <p>False</p>}

<!-- Loops - returns array of elements -->
<ul>
  {items.map(item => <li key={item.id}>{item.name}</li>)}
</ul>

<!-- Fragments (grouping without wrapper) -->
<>
  <dt>Term</dt>
  <dd>Definition</dd>
</>

<!-- Raw HTML injection (sanitize first!) -->
<div set:html={trustedHtmlContent} />

<!-- Class and style with expressions -->
<div class={`card ${isActive ? 'active' : ''}`}>
<p style={{ color: 'red', fontSize: '1rem' }}>
```

### Special Template Syntax

```astro
<!-- Self-closing tags work for any HTML element -->
<div />

<!-- Comments: HTML comments appear in output; JS comments don't -->
<!-- This appears in page source -->
{/* This does NOT appear in page source */}

<!-- Whitespace is preserved between tags in templates -->
```

## Props System

### Defining and Using Props

```astro
---
interface Props {
  required: string;
  optional?: number;
  withDefault?: boolean;
  children?: any;        // if using slots
}

const {
  required,
  optional,
  withDefault = true,
} = Astro.props;
---
```

### Spread Props

```astro
---
const { class: className, ...attrs } = Astro.props;
---
<div class={className} {...attrs} />
```

### Dynamic Tag Names

```astro
---
const Tag = Astro.props.as ?? 'div';
---
<Tag class="container">...</Tag>
```

## Slots

### Default Slot

```astro
<!-- Card.astro -->
<div class="card">
  <slot />
</div>

<!-- Usage -->
<Card>
  <p>This goes into the slot</p>
</Card>
```

### Named Slots

```astro
<!-- Layout.astro -->
<html>
  <head><slot name="head" /></head>
  <body>
    <header><slot name="header" /></header>
    <main><slot /></main>
    <footer><slot name="footer" /></footer>
  </body>
</html>

<!-- Usage -->
<Layout>
  <meta slot="head" name="description" content="..." />
  <h1 slot="header">Site Title</h1>
  <p>Main content (default slot)</p>
  <p slot="footer">Footer text</p>
</Layout>
```

### Fallback Slot Content

```astro
<slot>
  <p>This shows when no content is passed to the slot</p>
</slot>
```

### Checking for Slot Content

```astro
---
const hasHeader = Astro.slots.has('header');
const headerHtml = await Astro.slots.render('header');
---
{hasHeader && <header>{headerHtml}</header>}
```

## Styling

### Scoped Styles (Default)

Styles in `<style>` are scoped to the component. Astro adds a unique attribute and transforms selectors.

```astro
<div class="card">
  <h2>Title</h2>
  <p>Content</p>
</div>

<style>
  /* Only affects .card in THIS component */
  .card {
    border: 1px solid #ccc;
    padding: 1rem;
    border-radius: 4px;
  }
  h2 { margin: 0; }
</style>
```

### Global Styles

```astro
<style is:global>
  /* Applies everywhere */
  :root {
    --color-primary: #3b82f6;
    --font-body: system-ui;
  }
  body { margin: 0; font-family: var(--font-body); }
</style>
```

Or mix:
```astro
<style>
  .scoped { color: blue; }
  :global(.also-global) { color: red; }
</style>
```

### Importing CSS Files

```astro
---
import '../styles/global.css';
import '../styles/typography.css';
---
```

CSS imported in a layout applies to all pages using that layout. CSS imported in a page only applies to that page (but isn't scoped — it still goes global).

### CSS Preprocessors

Install the preprocessor, then use `lang` attribute:

```astro
<style lang="scss">
  $primary: #333;
  .card {
    &:hover { background: lighten($primary, 50%); }
  }
</style>
```

Supports: `scss`, `less`, `styl` (Stylus).

### Tailwind CSS (v4)

After `npx astro add tailwind`:

```css
/* src/styles/global.css */
@import "tailwindcss";
/* Custom theme tokens go here */
@theme {
  --color-brand: oklch(0.6 0.2 250);
}
```

Import in your root layout:
```astro
---
import '../styles/global.css';
---
```

Use utilities directly in templates:
```astro
<button class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
  Click me
</button>
```

## Image Optimization

### `<Image />` — Single Optimized Image

```astro
---
import { Image } from 'astro:assets';
import hero from '../assets/hero.jpg';    // local image
---

<Image
  src={hero}
  alt="Descriptive alt text"             <!-- required -->
  width={800}                             <!-- optional for local images -->
  height={600}                            <!-- optional for local images -->
  format="webp"                          <!-- webp | avif | png | jpeg -->
  quality={80}                           <!-- 1-100 -->
  loading="lazy"                         <!-- default: eager for above fold -->
/>
```

For remote images, specify `width` and `height` and authorize the domain in config:
```js
// astro.config.mjs
image: {
  domains: ['images.example.com'],
  remotePatterns: [{ hostname: '**.cloudinary.com' }],
}
```

### `<Picture />` — Multiple Formats + Breakpoints

```astro
---
import { Picture } from 'astro:assets';
import photo from '../assets/photo.jpg';
---

<Picture
  src={photo}
  alt="Photo"
  formats={['avif', 'webp']}
  fallbackFormat="jpeg"
  widths={[400, 800, 1200]}
  sizes="(max-width: 768px) 100vw, 800px"
/>
```

### Images in `public/` Folder

Files in `public/` are copied as-is — no optimization. Reference with root-relative paths:
```astro
<img src="/images/logo.svg" alt="Logo" width="100" height="50" />
```

Use `public/` for files that must keep exact filenames/paths (favicons, `robots.txt`, social images).

## Scripts

### Client-Side Scripts

```astro
<!-- Runs in the browser, once per page -->
<script>
  document.querySelector('#btn').addEventListener('click', () => {
    alert('clicked');
  });
</script>

<!-- Module script — can import npm packages -->
<script>
  import confetti from 'canvas-confetti';
  document.querySelector('#celebrate').addEventListener('click', confetti);
</script>
```

Unlike framework components, `<script>` tags in `.astro` files are bundled by Vite and can use npm imports.

### Passing Data to Scripts

Use `define:vars` to pass server-side data to client scripts:
```astro
---
const message = "Hello from server";
const count = 42;
---
<script define:vars={{ message, count }}>
  console.log(message, count);  // works in browser
</script>
```

Only JSON-serializable values work with `define:vars`.

### Inline Scripts (No Bundling)

```astro
<script is:inline>
  // Not processed by Vite — use for third-party scripts
  // or things that must run before page interactive
  window.gtag = function() {};
</script>
```
