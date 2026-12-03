---
title: "Vercel vs Netlify vs Cloudflare Pages: Which Free Tier Is Best?"
description: "A straight comparison of the Vercel Hobby, Netlify Free and Cloudflare Pages free plans: bandwidth, build limits, commercial use rules and what happens when you hit the cap."
date: 2026-12-03T08:09:00Z
author: "iSamuel"
tags:
  - hosting
  - astro
  - dev
cover: "/assets/posts/vercel-vs-netlify-vs-cloudflare-pages-cover.jpg"
alt: "Vercel, Netlify and Cloudflare Pages logos side by side"
---

## Preface 

Every static site starts the same way: you push to GitHub, connect a host, and it goes live for free. The trouble shows up three months later, when the blog has real readers and one of those free plans quietly turns out to have a catch.

I have looked at the current limits for all three hosts, and the differences matter more than the marketing pages suggest. Pricing for these platforms keeps changing, so treat the numbers below as a snapshot from December 2026 and double check the official pricing pages before you commit a project.

![Deployment dashboard showing a live site on a free hosting plan](/assets/posts/free-hosting-deploy-dashboard.jpg)

## The short version

If your site earns money, or might, Vercel's free plan is the one to rule out first. If you want no bandwidth worries at all, Cloudflare Pages is hard to beat. Netlify sits in the middle: friendly tooling, but a credit system that you have to watch.

## Free tier limits side by side

| | Vercel Hobby | Netlify Free | Cloudflare Pages Free |
|---|---|---|---|
| Price | $0 | $0 | $0 |
| Bandwidth | 100 GB Fast Data Transfer per month | Counted in credits (about 20 credits per GB) | Unlimited for static assets |
| Builds | Limited by plan resources | 15 credits per production deploy, previews free | 500 builds per month, 20-minute timeout |
| Monthly allowance | Fixed usage caps | 300 credits, hard limit | No credit system |
| Concurrent builds | 1 | 1 | 1 (counted across the whole account) |
| Commercial use | Not allowed | Allowed within limits | Allowed |
| Team seats | Solo | 1 team member; unlimited Git Contributors on public repositories | Unlimited |
| Per-file size | Platform limits apply | Platform limits apply | 25 MiB |

## Vercel Hobby: great experience, one big rule

Vercel gives you fast deploys, excellent preview URLs and the smoothest Next.js support anywhere. The Hobby plan includes 100 GB of Fast Data Transfer a month, which is plenty for a small project.

The catch is in the terms. Hobby is restricted to non-commercial, personal use, and Vercel says commercial usage needs a Pro or Enterprise plan. That is not only about registered businesses or client work. Anything built to bring in money, a blog with ads or affiliate links included, is safest treated as commercial. If you are unsure where your project falls, Vercel tells you to ask its support team. If you cross the usage limits, you wait for the 30-day window to reset before that feature works again.

Good fit: portfolios, learning projects, open source demos, and anything that will never make a cent.

## Netlify Free: easy, but watch the credits

Netlify moved to credit-based billing, and the free plan gets 300 credits a month with a hard limit.

Once the balance hits zero, the site is not slowed down, it goes offline: visitors see a "Site not available" page until the cycle resets.

Here is how the credits get spent:

| Usage | Credit cost |
|---|---|
| Production deploy | 15 credits each |
| Preview and branch deploys | Free |
| Bandwidth | 20 credits per GB |
| Web requests (pages, assets, redirects) | 2 credits per 10,000 requests |
| Compute (serverless functions) | 10 credits per GB-hour |
| Form submissions | Free |

> **Note:** These credit rates apply to Netlify's newer credit-based plans. Accounts created before September 4, 2025 may still use legacy pricing, so check your account's billing settings before estimating costs.

Do the maths and 300 credits goes quicker than it looks. Requests are the sneaky part: every page view and every CSS, JS and image file counts, and on top of that comes bandwidth. A site that deploys often and gets steady traffic can burn through the allowance faster than you expect. Forms being free, and a clean dashboard, are still good reasons to like it. Just keep an eye on the usage page.

Good fit: small sites with modest traffic, form-heavy projects, and people who value the dashboard.

## Cloudflare Pages: the one with no meter running

This is where the free tier gets generous. Bandwidth for static assets is unlimited, seats are unlimited, and commercial use is not blocked. You get 500 builds a month, 100 custom domains per project and up to 20,000 files per site.

One thing to read carefully: unlimited means static assets. If you add Pages Functions, those requests count toward Workers quotas, so dynamic features are not free of limits.

The limits you will actually notice are smaller ones. Only one build runs at a time across your whole account, not per project, and a build times out after 20 minutes. Any single file is capped at 25 MiB, so host big videos or downloads somewhere else, such as R2.

I walked through the full setup in [how to deploy an Astro website on Cloudflare Pages](https://isamueldev.blog/blog/deploy-astro-website-cloudflare-pages/), and it takes less time than reading this paragraph twice.

![Cloudflare Pages build log with a successful Astro deployment](/assets/posts/cloudflare-pages-astro-build-log.jpg)

Good fit: blogs with ads, content sites, affiliate projects, and anything where a traffic spike should not eat into a bandwidth allowance.

## Which one should you pick?

| Your situation | Best choice |
|---|---|
| Blog or site with ads or affiliate links | Cloudflare Pages |
| Strictly personal project or portfolio | Vercel Hobby |
| Small site that needs forms and a polished dashboard | Netlify Free |
| Expecting traffic spikes | Cloudflare Pages |
| Building with Next.js | Vercel Hobby (non-commercial) or a paid plan |
| Working from a phone with no local setup | Any of them, since all three deploy straight from GitHub |

That last row is real. You do not need a laptop to ship. A GitHub repo, the web editor and a connected host are enough, and I put together a whole [free developer stack for running two websites](https://isamueldev.blog/blog/free-developer-stack-two-websites/) on exactly that idea.

## What about Astro?

For a static Astro site, which is how most blogs run, all three hosts work with no adapter. Astro builds plain HTML, and the host serves it.

Things change once you want server-side rendering. Each platform has its own Astro adapter: `@astrojs/vercel`, `@astrojs/netlify` and `@astrojs/cloudflare`. On Cloudflare, the current guidance for server-rendered Astro points to Workers rather than Pages, and recent versions of the adapter dropped Pages support, so check the Astro and Cloudflare docs for your Astro version before you start. If your site is static, none of this affects you.

## The host is only half the story

Choosing where to deploy does not give your site its features. Static sites need search and navigation too, and both are free to add. If you are on Astro, see how to [add search functionality to your Astro website](https://isamueldev.blog/blog/add-search-functionality-to-astro-website/) and how to [add a table of contents to your blog posts](https://isamueldev.blog/blog/add-table-of-contents-to-astro-blog-posts/). Both work the same whichever host you pick, so moving later costs you nothing.

## Official sources

Plans change often, so check the pages these numbers came from:

- [Vercel Hobby plan](https://vercel.com/docs/plans/hobby) and [Vercel fair use guidelines](https://vercel.com/docs/limits/fair-use-guidelines)
- [Netlify: how credits work](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/) and [Netlify pricing](https://www.netlify.com/pricing/)
- [Cloudflare Pages limits](https://developers.cloudflare.com/pages/platform/limits/) and [Cloudflare Pages pricing](https://pages.cloudflare.com)

I run my Astro sites without a local development setup. I edit files in GitHub, push the change, and let the host build and publish it. That workflow suits static hosting well, because the deploy happens on the platform's servers and my phone only has to handle the edit.

## My verdict

For most people building a content site, Cloudflare Pages is the safest free choice because unlimited static bandwidth removes the biggest worry. It does not remove the other limits: one build at a time, the 25 MiB file cap and the Functions quotas still apply. Vercel stays excellent for personal work. Netlify is fine, as long as you treat the credit counter like a fuel gauge.

Pick one, ship it, and move later if you outgrow it. Because all three deploy from Git, switching is an afternoon of work, not a rebuild.

## FAQ

### Can I use Vercel's free plan for a monetized blog?

Not according to its terms. The Hobby plan is for non-commercial, personal use. If your site runs ads, sells anything or serves a client, you need a paid plan or a different host.

### What happens when I run out of Netlify credits?

On the free plan the limit is hard, so your projects go offline and visitors see a "Site not available" page until the credits reset at the next billing cycle. Paid plans can enable auto recharge to avoid that.

### Does Cloudflare Pages really have unlimited bandwidth?

For static assets, yes, on the free plan. Pages Functions are different, because those requests count against Workers quotas.

### Is it hard to move from one host to another?

No. A static site that builds from a Git repo can be connected to a new host in minutes. The part that takes time is updating DNS and redirect rules, so plan for that.

### Which free host is fastest?

All three serve static files from a global network, and for most small sites the difference is not noticeable. Image sizes, fonts and scripts will affect speed far more than your hosting choice.

### Do I need a local development setup to use these?

No. Each one connects to GitHub and builds on its own servers, so you can edit in the browser and let the host deploy.
