---
title: "How to Deploy an Astro Website to Cloudflare Pages"
description: "Deploy an Astro site to Cloudflare Pages step by step: build settings, Git and Wrangler methods, custom domains, environment variables, free-plan limits, and fixes for common errors."
date: 2026-11-22T08:36:00Z
author: "iSamuel"
tags:
  - astro
  - cloudflare
  - deployment
  - hosting
cover: "/assets/posts/deploy-astro-cloudflare-pages-cover.jpg"
alt: "Astro project connected to Cloudflare Pages deployment dashboard"
---

## Overview 

Most Astro tutorials stop at `npm run build`. You get a `dist` folder, and then you're on your own. Deployment is where a lot of beginners stall, and it's usually not because it's hard. It's because every guide assumes you have a laptop, a terminal, and a lot of patience.

Cloudflare Pages removes most of that friction. Connect a Git repository once, and every push rebuilds and publishes your site. No server to manage, no FTP, no manual uploads. This guide walks through the full process for a static Astro site, including the settings people usually get wrong.

> **Heads up:** Cloudflare now promotes Workers with static assets for new projects, and its newest Astro guide points there. Pages is still supported and documented, and the Git-connected flow below is the simplest route for a static blog. If you'd rather start on the newer path, read [Cloudflare's Workers guide for Astro](https://developers.cloudflare.com/workers/framework-guides/astro/) instead.

## What you need before starting

- An Astro project that builds without errors
- A GitHub (or GitLab) account with the project pushed to a repository
- A free Cloudflare account

If you're still setting up the project itself, start with [Getting Started with Astro](https://www.isamueldev.blog/blog/getting-started-with-astro/) and come back once your first build passes.

## Static or SSR: decide first

This choice changes what you configure, so settle it early.

| | Static (default) | SSR |
|---|---|---|
| Output | Plain HTML, CSS, JS in `dist` | Pages rendered on demand |
| Adapter needed | No | `@astrojs/cloudflare` |
| Best for | Blogs, docs, portfolios, landing pages | Logins, dashboards, personalized content |
| Runs on | Static file hosting | Pages Functions |

A blog doesn't need SSR. Astro pre-renders every page at build time by default, and Cloudflare simply serves those files. Only add the adapter when you genuinely need server-side logic.

## Deploy with Git (recommended)

This is the method I'd use for any content site, because every `git push` becomes a deployment.

1. Push your project to GitHub.
2. In the Cloudflare dashboard, open **Workers & Pages** and create a new Pages project.
3. Choose **Connect to Git** and authorize Cloudflare to read your repository.
4. Select the repo and begin setup.
5. Enter the build settings below.
6. Click **Save and Deploy**.

| Setting | Value |
|---|---|
| Framework preset | Astro |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Root directory | Leave blank unless your project sits in a subfolder |

The first build takes a minute or two while Cloudflare installs dependencies. When it finishes you'll get a `*.pages.dev` address. Open it on your phone and click around before doing anything else.

### Pin your Node version

Cloudflare's current v3 Pages build image defaults to Node.js 22.23.4. That satisfies current Astro releases, but Astro's Node support policy allows it to raise the minimum supported version in future updates. A default that works today can quietly stop working after an Astro upgrade, or after Cloudflare updates its image. Check the requirements of the Astro version you have installed, and pin a compatible version.

Go to **Settings → Environment variables** in your Pages project and add:

```
NODE_VERSION = 22.23.4
```

Or commit a `.nvmrc` file containing the same version to the repo root. Either way, the point is that your build stops depending on a default you don't control.

## Deploy with Wrangler (no Git)

If you'd rather upload a build directly, use Wrangler through `npx`, so there's nothing to install globally:

```bash
npx wrangler login
npm run build
npx wrangler pages deploy dist --project-name=my-astro-site
```

`--project-name` tells Wrangler which Pages project receives the upload. If the project doesn't exist yet, Wrangler offers to create it on the first run. You can also create it ahead of time:

```bash
npx wrangler pages project create my-astro-site
```

Pick a name you'll recognize, since it becomes your `my-astro-site.pages.dev` address. This route works, but you lose automatic deployments on every push. For a blog you update often, Git wins.

## Environment variables and secrets

Cloudflare treats variables for building your site and variables for running code as two separate things, and a static Astro blog mostly needs the first kind.

| Type | Where it applies | Where you set it |
|---|---|---|
| Build-time variables | While Cloudflare runs `npm run build` | **Settings → Environment variables** |
| Runtime variables and secrets | Inside Pages Functions, when a request arrives | The runtime variables and secrets section of your project's Settings (Cloudflare's dashboard labels have shifted, so look for "Variables and Secrets") |

For a static Astro site, build-time is what matters. Astro reads your variables during the build and bakes the results into the HTML and JavaScript it outputs. After deployment there's no Astro server running that could read a secret later. Runtime variables only come into play if you add SSR or Pages Functions.

That has a practical consequence for secrets:

- **A build variable is not automatically private.** If your code uses a value in something that ships to the browser, that value ends up in the public files. In Astro, variables prefixed with `PUBLIC_` are intentionally exposed to client code. Never put a private API key behind a `PUBLIC_` name.
- **Private keys belong on a server.** If a key must stay secret, use it in server-side code (SSR or a Pages Function) with a runtime secret, not in your static pages.
- **Production and Preview are separate.** Variables set for Production don't automatically exist in preview builds, so set both if your build needs the value in each.
- **Secrets are hidden after saving.** Cloudflare treats a secret as an environment variable whose value you can't view again once defined. Use that for anything sensitive.
- **Never commit secrets to GitHub.** Even in a private repo, keys in code end up in history, forks, and screenshots. Keep a `.env` file locally, add it to `.gitignore`, and set the real values in Cloudflare.

Cloudflare also injects some build variables for you, such as `CF_PAGES_BRANCH` and `CF_PAGES_URL`, which are handy when you want different behavior on production and preview builds.

## Add a custom domain

Your `*.pages.dev` address is fine for testing, not for a brand. Always start inside the dashboard: open your project, go to **Custom domains**, and choose **Set up a domain**. Manually creating a CNAME first, without attaching the domain here, leaves your site failing with a 522 error.

What happens next depends on the type of domain:

| Domain type | Example | What Cloudflare requires |
|---|---|---|
| Apex (root) | `example.com` | The domain must be a Cloudflare zone, with your registrar pointing to Cloudflare's nameservers |
| Subdomain | `www.example.com` | A CNAME record pointing to `<your-project>.pages.dev` works even with an external DNS provider |

If your DNS lives somewhere else and you want the bare domain, you'll need to move nameservers to Cloudflare. If you only want `www`, a CNAME at your current provider is enough.

Pick one canonical version, `www` or the bare domain, and redirect the other, or search engines see two sites. Then make sure the `site` value in `astro.config.mjs` matches your final URL, since sitemaps and canonical tags depend on it:

```js
export default defineConfig({
  site: "https://yourdomain.com",
});
```

## Preview deployments are the hidden feature

Every branch and pull request gets its own preview URL. Test a redesign on a branch, share the link, and merge only when you're happy. It pairs well with visual changes like the ones in [Dark Mode Web Design](https://www.isamueldev.blog/blog/dark-mode-web-design/), since you can check both themes on a real URL before they reach production.

On duplicate content: Cloudflare Pages adds an `X-Robots-Tag: noindex` header to preview deployments by default, so previews shouldn't compete with your real pages in search. You can verify it yourself:

```bash
curl -I https://your-preview-url.pages.dev
```

Look for `x-robots-tag: noindex` in the response. Preview URLs are public by default, though. If you want only your team to see them, turn on a Cloudflare Access policy under **Settings → General**.

## Free-plan limits worth knowing

Checked against Cloudflare's documentation on November 22, 2026. Limits can change, so confirm on the [official limits page](https://developers.cloudflare.com/pages/platform/limits/) before you plan around them.

| Limit | Free plan |
|---|---|
| Builds per month | 500 |
| Concurrent builds | 1 |
| Build timeout | 20 minutes |
| Files per site | 20,000 |
| Maximum single file size | 25 MiB |
| Custom domains per project | 100 |

The 500 builds are counted per month, and concurrent builds are counted per account, not per project. If you run several Pages projects on one free account, they share a single build slot, so a second project may wait in the queue while the first builds.

For a blog, the monthly build count is the one to watch. Every push triggers a build, so a flurry of small commits adds up. Batch edits where you can.

## Common errors and what actually fixes them

| Problem | Likely cause | Fix |
|---|---|---|
| Build fails on install | Node version mismatch | Set `NODE_VERSION` or add `.nvmrc` |
| 404 on every page | Wrong output directory | Use `dist`, not `build` or `public` |
| Styles missing in production | Tailwind not scanning your files | Check content paths, see [Tailwind CSS Tips](https://www.isamueldev.blog/blog/tailwind-css-tips/) |
| Works locally, breaks live | Case-sensitive filenames | Match file name casing exactly in imports |
| Custom domain shows 522 | CNAME added before attaching the domain in Pages | Add the domain in the Pages dashboard first |
| Old content still showing | Browser or CDN cache | Hard refresh, then purge cache in Cloudflare |
| Build succeeds, file missing | File over 25 MiB | Host large files elsewhere, such as R2 |

Linux-based build servers are case-sensitive, so `Header.astro` and `header.astro` are different files there even if your phone or Windows machine treats them the same. It's the single most common "works locally" bug.

## Roll back a bad deployment

Open the project's **Deployments** tab, find the last good build, and roll back to it. No rebuild needed.

One limit to know: Cloudflare doesn't keep every deployment forever. Deployments older than 30 days are deleted unless they're among your 100 most recent or the current production deployment, and a deleted deployment can't be restored. If you need a safety net, don't count on a months-old build still being there.

## Deploying without a laptop

You don't need a local environment at all. GitHub's web editor lets you edit files, commit, and trigger a Cloudflare build from a phone browser. If your workflow is mobile-first, pair this setup with a Git-based CMS, as described in [Write Astro Blog Posts from Your Phone with Pages CMS](https://www.isamueldev.blog/blog/write-astro-blog-posts-from-phone-pages-cms/). Write, commit, and watch the deploy finish, all from one device.

A ready-made theme speeds this up further. [How to Use the iSamuelDev Astro Theme](https://www.isamueldev.blog/blog/how-to-use-isamueldev-astro-theme/) shows how to configure one before you deploy it.

## Final checklist before going live

- Build passes on a clean install
- `site` is set to your real domain
- Sitemap and `robots.txt` load correctly
- Custom domain shows a valid HTTPS certificate
- Environment variables are set for Production, and Preview if needed
- No secrets committed to the repository
- Analytics or ad scripts fire only on the production domain

## FAQ

### Is Cloudflare Pages free for an Astro blog?

Yes, the free plan covers most personal and small content sites. The main constraints are 500 builds per month, one build at a time, and 20,000 files per site. See the limits table above.

### Do I need the Cloudflare adapter for a static Astro site?

No. Static output needs no adapter. You only need `@astrojs/cloudflare` when you render pages on demand.

### What are the correct build settings for Astro?

Framework preset Astro, build command `npm run build`, output directory `dist`.

### Why does my build work locally but fail on Cloudflare?

Usually it's a Node version mismatch or case-sensitive file names. Check your Astro version's Node requirement and pin `NODE_VERSION` first, then check import paths.

### Can I use my root domain, or only `www`?

Both, with a condition. A root (apex) domain requires your DNS to be on Cloudflare. A `www` subdomain can use a CNAME at any DNS provider.

### Can I deploy from my phone?

Yes. Edit in GitHub's web editor or a Git-based CMS, commit, and Cloudflare builds automatically.

### Should I use Pages or Workers for new projects?

Cloudflare currently steers new projects toward Workers, but Pages remains supported and works well for a static Astro site. Check Cloudflare's docs for the latest recommendation.

### Will preview deployments hurt my SEO?

Not by default. Cloudflare adds a `noindex` header to preview deployments. You can confirm it with a `curl -I` request.

### How far back can I roll?

Only to deployments Cloudflare still keeps: your 100 most recent, the current production build, and anything newer than 30 days.

## Official references

- [Cloudflare Pages: Astro guide](https://developers.cloudflare.com/pages/framework-guides/deploy-an-astro-site/)
- [Astro: Deploy to Cloudflare](https://docs.astro.build/en/guides/deploy/cloudflare/)
- [Build configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/)
- [Build image and Node versions](https://developers.cloudflare.com/pages/configuration/build-image/)
- [Custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/)
- [Preview deployments](https://developers.cloudflare.com/pages/configuration/preview-deployments/)
- [Limits](https://developers.cloudflare.com/pages/platform/limits/)

## Wrapping up

Deploying Astro to Cloudflare Pages comes down to three build settings and one Git connection. After that, publishing is just committing. Get the output directory right, attach your domain in the dashboard before touching DNS, keep secrets out of your repo, and you've avoided most of the problems people post about.
