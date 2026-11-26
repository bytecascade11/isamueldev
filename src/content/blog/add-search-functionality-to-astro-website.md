---
author: iSamuel
date: 2026-11-26T22:13:00Z
title: "How to Add Search Functionality to an Astro Website"
slug: add-search-functionality-to-astro-website
description: "Add fast, free, serverless search to your Astro website with Pagefind. Setup from a phone or a computer, indexing rules, a real post-layout example, and common fixes."
tags:
  - astro
  - search
  - pagefind
cover: "/assets/posts/astro-search-header.jpg"
alt: "Astro search tutorial header showing a search box with blog post results"
---

## Table of Contents 

## Overview 

A blog with fifty posts is easy to browse. A blog with three hundred is a maze. Readers who can't find what they came for don't scroll through your archive; they leave. Search is the cheapest fix for that, and on Astro you can add it without a server, a database, or a monthly bill.

This guide uses **Pagefind**. After comparing it with the usual alternatives, it's the one I'd recommend to almost anyone running a static Astro site. Everything below can be done from a phone through GitHub's web editor, so no local setup is required.

## Why Pagefind fits Astro so well

Astro builds your pages into plain HTML. Pagefind runs *after* that build, reads the finished HTML files, and generates a compact search index in a `/pagefind/` folder. Visitors download only the small index chunks they need for a given query, not the whole thing.

In practice that means no API keys, no usage limits, no extra hosting, and search that works on any static host.

## Picking the right approach

| Option | Cost | Setup effort | Best for | Watch out for |
|---|---|---|---|---|
| Pagefind | Free | Low | Blogs, docs, theme sites | Index only exists after a build, so dev mode shows nothing |
| Fuse.js | Free | Medium | Small sites, title and tag search | You build and load the index yourself; lazy-load it on large sites |
| Algolia DocSearch | Free for eligible documentation sites, paid plans otherwise | High | Large documentation projects | Application and approval process, external service dependency |

If your site has fewer than roughly 30 pages and you only want to match titles, Fuse.js is fine. Past that, Pagefind is simpler to maintain and searches full body text out of the box.

## Step 1: Run Pagefind after the Astro build

Edit the build script in `package.json`:

```json
{
  "scripts": {
    "build": "astro build && npx pagefind --site dist"
  }
}
```

Astro writes to `dist` by default. If you changed `outDir`, point `--site` at that folder instead. A wrong folder is the most common reason search returns nothing.

**Why `npx` instead of installing it?** If you're editing from a phone, you can only change `package.json` in GitHub's editor, not the lockfile. Adding a new dependency by hand leaves `package-lock.json` out of sync, and hosts that run `npm ci` will fail the deploy. Calling Pagefind through `npx` avoids the problem entirely, because nothing new needs to be recorded in the lockfile.

The trade-off: `npx` downloads whatever Pagefind version is current when the build runs, and your host needs access to the npm registry at that moment. That's fine for most blogs, but it isn't reproducible.

If you work on a computer and want a pinned version, run this instead:

```bash
npm install -D pagefind@1.6.0
```

That updates both `package.json` and the lockfile correctly, and you can then use the plain `pagefind --site dist` command in the build script. (1.6.0 was the latest release when this was written; check the Pagefind releases page for a newer one.)

## Step 2: Tell Pagefind what to index

Pagefind indexes the searchable content of each page and automatically skips structural elements like navigation and footers. You'll still want precise control, so mark the content you actually want in results:

```astro
<article data-pagefind-body>
  <h1>{post.data.title}</h1>
  <slot />
</article>
```

Once `data-pagefind-body` appears on *any* page, every page without it is left out of the index. That applies across the whole site, so make sure your post layout, and any other page types you want searchable, carry the attribute. Use `data-pagefind-ignore` on elements inside the article, like ad slots or "related posts" blocks, that shouldn't appear in results.

### A realistic example: your existing post layout

Most Astro blog themes have a layout file that wraps every post, often something like `PostDetails.astro`. That's the only file you need to touch for blog content:

```astro
---
const { post } = Astro.props;
const { title, description, ogImage } = post.data;
---

<article data-pagefind-body>
  <h1 data-pagefind-meta="title">{title}</h1>

  {ogImage && (
    <img
      src={ogImage}
      alt={title}
      data-pagefind-meta="image[src], image_alt[alt]"
    />
  )}

  <div class="prose">
    <slot />
  </div>

  <aside data-pagefind-ignore>
    <!-- share buttons, related posts, ad slots -->
  </aside>
</article>
```

The `data-pagefind-meta` attributes control what shows up in the result card, so readers see the clean post title instead of "My Blog | Post Title". The image line captures both the source and the alt text, because once you define image metadata yourself, Pagefind no longer fills in `image_alt` for you. Every new post you publish inherits all of this automatically.

Theme layouts differ in component names and props, so treat this as a pattern and adapt it to the layout your theme already uses.

## Step 3: Create the search page

Create `src/pages/search.astro`:

```astro
---
import Layout from "@/layouts/Layout.astro";
---

<Layout title="Search">
  <link href="/pagefind/pagefind-ui.css" rel="stylesheet" />
  <div id="search"></div>

  <script is:inline src="/pagefind/pagefind-ui.js"></script>
  <script is:inline>
    window.addEventListener("DOMContentLoaded", () => {
      new PagefindUI({
        element: "#search",
        showSubResults: true,
        showImages: false,
      });
    });
  </script>
</Layout>
```

Adjust the layout import to match your project. Pagefind 1.5 also introduced a newer Component UI built from `<pagefind-*>` web components. The Default UI used above remains available and supported, so you don't need to migrate. If you'd like the newer components later, follow the current documentation at pagefind.app.

## Step 4: Match your design

The default UI exposes CSS variables, so you can theme it without fighting the stylesheet:

```css
:root {
  --pagefind-ui-primary: #6d28d9;
  --pagefind-ui-text: #1f2937;
  --pagefind-ui-background: #ffffff;
  --pagefind-ui-border-radius: 10px;
  --pagefind-ui-font: inherit;
}
```

For dark mode, redefine the same variables under your dark class or media query.

## Why search shows nothing in dev mode

The index only exists after a production build. Running `astro dev` gives an empty or broken search box, and that's expected. Run `npm run build` followed by `npm run preview` to test it, or push to your host and test the live URL.

## Deployment notes

Any host that runs `npm run build` will produce the index. If you're still choosing where to publish, the walkthrough on [deploying an Astro website to Cloudflare Pages](https://www.isamueldev.blog/blog/deploy-astro-website-cloudflare-pages/) covers the build settings, and the guide to [connecting a custom domain to Vercel](https://www.isamueldev.blog/blog/connect-custom-domain-to-vercel/) handles the DNS side once you're live.

Starting a fresh site? The [iSamuelDev Astro theme setup guide](https://www.isamueldev.blog/blog/how-to-use-isamueldev-astro-theme/) gets you a working blog layout you can drop the search page into. And if you manage content from a phone, [writing Astro posts with Pages CMS](https://www.isamueldev.blog/blog/write-astro-blog-posts-from-phone-pages-cms/) pairs well with this setup, since every new post is indexed on the next build.

**Advanced note:** Pagefind uses WebAssembly and runs searches in a Web Worker. If you've configured a strict Content Security Policy, check your browser console for blocked Web Worker or WebAssembly resources. You may need to adjust `worker-src` or other directives depending on your setup. Most beginner sites never hit this.

## Common mistakes

| Symptom | Likely cause | Fix |
|---|---|---|
| Search box loads but never returns results | Wrong `--site` folder | Match it to your real output directory |
| Results show odd titles or extra text | No `data-pagefind-meta` or `data-pagefind-body` | Wrap the post content and set the title meta |
| 404 on `pagefind-ui.js` | Build script didn't run Pagefind | Confirm your host's build command is `npm run build` |
| Deploy fails after adding Pagefind | `package.json` edited without updating the lockfile | Use the `npx` command from Step 1 |
| New posts missing from results | Stale deployment | Redeploy; the index is rebuilt on every build |

## FAQ

### Does Pagefind work with Astro's static output only?

It works best with static output because it reads finished HTML files. For SSR pages, only the pre-rendered routes are indexed.

### Will search slow down my site?

No. The search script and index chunks load on demand, only when someone opens the search page or types a query.

### Can I search more than blog posts?

Yes. Any page with `data-pagefind-body` gets indexed, so product pages, tool pages, and documentation all work. Use `data-pagefind-filter` to let readers narrow results by category or tag.

### Does it support languages other than English?

Pagefind uses the `lang` attribute on your `<html>` tag to apply language-specific handling where supported. Set it correctly in your layout.

### Is a search page better than a search modal?

A dedicated `/search/` page is simpler and friendlier to beginners. A modal feels slicker but needs extra JavaScript for focus handling and keyboard shortcuts. Start with the page; upgrade later if your readers ask.

## Wrapping up

Four small changes: run Pagefind after the build, mark your content, add a search page, style it. The payoff is a site where readers can actually find what you've written, and every future post becomes searchable the moment you publish it.
