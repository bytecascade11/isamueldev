---
title: "How to Add a Table of Contents to Astro Blog Posts"
description: "Build a table of contents for Astro blog posts using the built-in headings array or remark-toc. Includes a working component, mobile styling, and fixes for common problems."
author: iSamuel
date: 2026-11-29T22:20:00Z
cover: "/assets/posts/astro-table-of-contents-cover.jpg"
alt: "Astro blog post with a table of contents box above the article"
tags: ["astro"]
---

## Overview 

A long post without a table of contents makes people scroll blind. They land on your tutorial, can't tell if the answer is in step two or step nine, and leave. A short list of links at the top fixes that, and it also gives search engines a clean outline of the page.

The good news: Astro already does most of the work. Every heading in a Markdown file gets an `id` automatically, and Astro hands you a list of those headings when you render a post. You only need to display them.

This guide covers two ways to do it, which one to pick, and the small details (scroll offset, mobile layout, nested headings) that usually get skipped.

![Table of contents shown above a blog post on desktop](/assets/posts/placeholder-toc-preview.jpg)

## Pick a method first

| | Headings array + component | remark-toc plugin |
|---|---|---|
| Where the TOC appears | Anywhere in your layout (top, sidebar, sticky) | Inside the post, wherever you write the marker heading |
| Styling control | Full. It's your own component | Limited. You style a plain `<ul>` |
| Extra packages | None | `remark-toc` |
| Edit each post? | No, works for every post | Yes, add a "Table of contents" heading to each one |
| Best for | Themes and blogs with a shared post layout | Quick setups and plain Markdown sites |

If your posts share one layout file, go with the component. It's cleaner, and you never touch individual posts again.

## Method 1: Build a component from the headings array

### Step 1: Get headings from `render()`

In your post page (for example `src/pages/blog/[slug].astro`), render the entry and pull out `headings` next to `Content`:

```astro
---
import { render } from "astro:content";

const { post } = Astro.props;
const { Content, headings } = await render(post);
---
```

Here `post` has to be the actual content collection entry. In a dynamic route, that means passing it through `getStaticPaths()` as a prop, the same way you already pass the title and date.

On Astro 4 or older, the same data comes from `post.render()` instead of the imported `render` function. Each item in `headings` looks like `{ depth: 2, slug: "pick-a-method-first", text: "Pick a method first" }`.

### Step 2: Create the component

Make `src/components/TableOfContents.astro`:

```astro
---
import type { MarkdownHeading } from "astro";

interface Props {
  headings: MarkdownHeading[];
}

const { headings } = Astro.props;
const items = headings.filter((h) => h.depth >= 2 && h.depth <= 3);
---

{items.length > 2 && (
  <nav aria-label="Table of contents" class="toc">
    <details open>
      <summary>On this page</summary>
      <ul>
        {items.map((h) => (
          <li class={`depth-${h.depth}`}>
            <a href={`#${h.slug}`}>{h.text}</a>
          </li>
        ))}
      </ul>
    </details>
  </nav>
)}
```

Two choices in there are deliberate. Filtering to depth 2 and 3 skips your `h1` (the title) and anything deeper that would clutter the list. And the `items.length > 2` check hides the box on short posts, where a TOC just looks silly.

Using `<details>` also gives you a collapsible block with no JavaScript, which matters on phones where a long TOC can push the intro off the screen.

### Step 3: Place it in your layout

```astro
<TableOfContents headings={headings} />
<Content />
```

For a post like this one, the component renders plain HTML. This is an illustrative excerpt, not the full list:

```html
<nav aria-label="Table of contents" class="toc">
  <details open>
    <summary>On this page</summary>
    <ul>
      <li class="depth-2"><a href="#pick-a-method-first">Pick a method first</a></li>
      <li class="depth-2"><a href="#method-1-build-a-component-from-the-headings-array">Method 1: Build a component from the headings array</a></li>
      <li class="depth-3"><a href="#step-1-get-headings-from-render">Step 1: Get headings from render()</a></li>
    </ul>
  </details>
</nav>
```

Nothing fancy: a list of anchor links, each pointing at the `id` Astro already put on the matching heading.

![Collapsed and expanded table of contents on a mobile screen](/assets/posts/placeholder-toc-mobile.jpg)

## Method 2: Use remark-toc

If you'd rather not build anything, install the plugin:

```bash
npm install remark-toc
```

Register it in `astro.config.mjs`:

```js
import { defineConfig } from "astro/config";
import remarkToc from "remark-toc";

export default defineConfig({
  markdown: {
    remarkPlugins: [[remarkToc, { heading: "table of contents", maxDepth: 3 }]],
  },
});
```

Then, in any post, add a heading with that exact text where you want the list to appear:

```md
## Table of contents
```

The plugin fills in the links under it at build time. Simple, but you have to remember the heading in every post, and styling it means targeting generic list elements.

## Make the links behave

A working TOC that jumps to the wrong spot feels broken. Two lines of CSS handle most of it:

```css
html {
  scroll-behavior: smooth;
}

h2,
h3 {
  scroll-margin-top: 5rem;
}
```

`scroll-margin-top` is the one people miss. If your header is sticky, it covers the heading you just jumped to. Set the value slightly larger than your header height and the heading lands in view. For indented sub-items, a small rule like `.toc .depth-3 { padding-left: 1rem; }` is enough.

## Common problems and fixes

| Problem | Likely cause | Fix |
|---|---|---|
| TOC is empty | Post has no `##` headings, or you passed the wrong variable | Log `headings` in the page frontmatter and check it isn't `undefined` |
| Links do nothing | The rendered heading IDs don't match the TOC slugs, or custom HTML changed the IDs | Inspect the rendered heading IDs in your browser and compare them with `h.slug` |
| Heading hidden under the header | No scroll offset | Add `scroll-margin-top` to headings |
| Duplicate headings jump to the wrong place | Two headings share the same text | Astro suffixes the second slug with `-1`. Use `h.slug` from the array, never build it yourself |
| TOC missing for CMS content | Content arrives as API data or pre-rendered HTML, not Markdown files | Parse the headings yourself, or render the Markdown through Astro first |

If your CMS stores posts as Markdown files in your repository, Astro processes their headings normally. A setup like [writing Astro posts from your phone with Pages CMS](https://www.isamueldev.blog/blog/write-astro-blog-posts-from-phone-pages-cms/) works this way, so the headings array behaves exactly as shown above. If your CMS delivers content through an API or as pre-rendered HTML, you will need a different approach to extract the headings.

## Deploy and check it live

After you commit, let your host rebuild and open a post with at least three headings. Tap every link on a real phone, not just a desktop browser. If you deploy on Cloudflare, this [Cloudflare Pages deployment guide](https://www.isamueldev.blog/blog/deploy-astro-website-cloudflare-pages/) covers the build settings, and if your site sits on Vercel with its own domain, see how to [connect a custom domain to Vercel](https://www.isamueldev.blog/blog/connect-custom-domain-to-vercel/) so your anchor links resolve on the final URL.

A TOC also pairs nicely with on-site search. Readers who skim the outline can jump to a section, and readers who know what they want can [add search to your Astro website](https://www.isamueldev.blog/blog/add-search-functionality-to-astro-website/) and skip the scrolling entirely.

## FAQ

### Does a table of contents help SEO?

It helps indirectly. Descriptive headings and working anchor links make the structure of your page clearer to Google and may contribute to jump-to-section links in search results, but Google decides whether to show them. A TOC won't rescue thin content, though.

### Do I need rehype-slug in Astro?

Usually no. Astro adds `id` attributes to Markdown headings by default, which is why `headings` already includes slugs. You don't need `rehype-slug` for this setup. If links stop working, inspect the rendered heading IDs and compare them with the slugs in your TOC.

### Can I show the TOC in a sticky sidebar?

Yes. The component doesn't care where it sits. Put it in a sidebar column and give it `position: sticky; top: 5rem;` on desktop. On mobile, keep it at the top inside the `<details>` block.

### Does this work with MDX?

Yes. MDX files expose the same `headings` array when rendered through content collections. Headings produced inside custom components won't be included, since Astro only reads the Markdown ones.

### Which heading levels should I include?

H2 and H3 cover almost every blog post. Going to H4 makes the list long and hard to scan, especially on a small screen.

### Why does my TOC show on some posts and not others?

If you used the `items.length > 2` check from this guide, short posts with fewer than three headings are skipped on purpose. Lower the number if you want it everywhere.

## Wrapping up

For most Astro blogs, the headings array plus a small component is the right call. You write it once, every post gets a TOC, and you control the design. Use `remark-toc` when you want something working in two minutes on a plain Markdown setup. Whichever you pick, test the scroll offset on a phone before you call it done.
