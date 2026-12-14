---
title: "How to Use Claude Code for Web Development"
description: "A practical guide to using Claude Code on a web project: setup, CLAUDE.md, plan mode, permission settings, a full Astro example prompt, and the mistakes to avoid."
author: iSamuel 
date: 2026-12-14T07:12:00Z
cover: "/assets/posts/claude-code-web-development-cover.jpg"
alt: "Claude Code running in a terminal next to a website project"
tags:
  - web
  - ai
  - astro
---

## Preface 

Most people try an AI coding tool the same way: paste an error, get a fix, close the tab. Claude Code works differently, and if you use it like a chatbot you'll wonder what the fuss is about.

It reads your project, edits files directly, runs commands, and checks its own work. You stop copying snippets between windows and start handing over small jobs. Whether that saves you time depends almost entirely on how you hand them over.

This guide covers the workflow that makes sense for a typical website project, using Astro for the examples, plus the settings and habits that keep you out of trouble.

![Five-step Claude Code workflow: plan, approve, build, verify, commit](/assets/posts/claude-code-workflow.jpg)

## What Claude Code actually is

Claude Code is Anthropic's coding agent. You run it inside a project, describe what you want, and it works through the codebase: reading files, proposing changes, running your build and tests. It runs in the terminal, in editors like VS Code, in the desktop app, and in the cloud, where it works on a GitHub repository for you. The [official Claude Code documentation](https://code.claude.com/docs/en/overview) is the best place to confirm anything that changes, and it changes often.

## Access and cost

Claude Code isn't free. You can use it through a paid Claude subscription or through Anthropic API billing, and those are separate arrangements: API usage is billed by consumption, while subscription use is covered by your plan's limits. Prices and limits move, so I won't quote numbers here. Check [Anthropic's billing guide for Claude Code](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) for subscription access, and [Anthropic's API pricing](https://platform.claude.com/docs/en/about-claude/pricing) if you plan to pay per use, before choosing.

## Getting set up

On a computer, install it using the method in the official docs, open a terminal in your project folder, and run `claude`. The first launch asks you to sign in.

Then run `/init` before anything else. It scans the project and generates a `CLAUDE.md` file, which is where much of the value comes from.

### Using it from a phone or browser

This trips up beginners, so it's worth being precise. Installing the Claude mobile app does not, by itself, give you a development environment on your phone. There are three different things:

| Option | What it is | Good for |
| --- | --- | --- |
| Regular Claude chat on mobile | Normal conversation with Claude in the app | Explaining code, drafting snippets, debugging ideas |
| Claude Code's Code tab on mobile | Cloud Claude Code sessions started and followed from the Claude app | Real changes to a GitHub project from your phone |
| Claude Code on the web | The same cloud sessions in a browser at `claude.ai/code` | Working on a repo without any local setup |

The last two both run in the cloud against a GitHub repository, which makes them the realistic route if you don't have a laptop. Read [Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web) for how repo access and sessions work, since the details evolve.

## CLAUDE.md is the part people skip

Claude Code starts every session knowing nothing about your project's habits. `CLAUDE.md` fixes that. It's a plain Markdown file in your repo root that gets loaded at the start of each session.

Keep it short and specific. Useful lines look like this: the site is Astro, posts live in `src/content/blog`, images go in `public/assets`, use the existing Tailwind classes, run `npm run build` before calling anything done. A vague line like "write clean code" does nothing. A concrete rule like "don't add new dependencies without asking" saves you an argument.

![Example CLAUDE.md file for an Astro project with short, specific rules](/assets/posts/claude-code-claude-md-example.jpg)

One honest caveat: `CLAUDE.md` is guidance, not enforcement. Claude reads it and usually follows it, but nothing guarantees every instruction is obeyed every time. That's one more reason to review changes.

## Plan first, then build

Ask for a plan before any edits. Plan mode (cycle to it with Shift+Tab in the terminal) lets Claude read and think without changing files. You see its approach, catch a bad assumption, and only then say go. For anything bigger than a one-file fix, this is cheaper than undoing a wrong turn after twenty edits.

## Permissions and keeping secrets safe

Claude Code doesn't ask permission for everything in every situation. How often it stops to ask depends on the permission mode and the rules you've configured.

| Mode | Behaviour |
| --- | --- |
| Manual | Asks before file edits and shell commands |
| Accept edits | Automatically approves file edits and common filesystem commands; other commands can still require approval |
| Plan | Read-only exploration and planning |
| Auto | Uses background safety checks to approve or block actions |
| Bypass permissions | Disables most permission checks; use only in isolated environments |

Which modes you see, including Auto, depends on your version, account and configuration. Mode names and options change between versions, so confirm them in the docs. The practical rules don't change:

- Stay in a stricter mode until you trust how it behaves on your project.
- Keep `.env` files and API keys out of its reach. Use the permission settings to deny reading them, and never paste secrets into a prompt.
- Commit your work before a big session so you can always roll back.

## What to use it for

| Task | How well it fits | Notes |
| --- | --- | --- |
| Adding a component or page | Excellent | Point it at an existing component as the style reference |
| Fixing a build error | Excellent | Paste the full error, not a summary |
| Refactoring repeated code | Very good | Ask for a plan first so it doesn't over-reach |
| Writing tests | Very good | Say which cases matter to you |
| SEO and accessibility audits | Good | Review suggestions, don't accept them blindly |
| Visual design decisions | Mixed | It can't see your taste, so give it references |
| Anything touching secrets or production data | Be careful | Keep credentials out of the session |

## Prompts that work, and ones that don't

| Weak prompt | Stronger prompt |
| --- | --- |
| "Make my blog better" | "Add a reading-time estimate under each post title in `PostCard.astro`, matching the existing meta text style" |
| "Fix the bug" | "The build fails with this error: [paste]. It started after I changed `astro.config.mjs`. Find the cause before editing anything" |
| "Add search" | "Add client-side search to the blog index. Don't add a paid service. Show me the plan first" |

The stronger versions name the file or area, say what done looks like, and set a limit.

## Example workflow: adding a table of contents to an Astro blog

Here's the whole loop on a realistic task, so you can see how the pieces fit.

**1. Start in plan mode and give a specific prompt:**

```text
Add an automatic table of contents to blog posts in this Astro project.
Requirements:
- Generate it from h2 and h3 headings in the post
- Render it above the post body in the post layout
- Reuse the existing styles, no new dependencies
- Don't touch any post content files
Explain your plan and list the files you expect to change. Don't edit anything yet.
```

**2. Read the plan.** Check that it targets your post layout, not a random component, and that it isn't adding a package you didn't ask for. If something's off, correct it now.

**3. Approve and let it build.** Switch out of plan mode and tell it to proceed.

**4. Verify.** Ask it to run `npm run build`, then open the site and check a long post yourself.

**5. Review the diff and commit** if you're happy.

If you want to compare against the manual approach, my guide on [adding a table of contents to Astro blog posts](https://www.isamueldev.blog/blog/add-table-of-contents-to-astro-blog-posts/) walks through the steps by hand. The same goes for [adding search to an Astro website](https://www.isamueldev.blog/blog/add-search-functionality-to-astro-website/), which makes another good second task.

## Review everything it does

Claude Code can be confidently wrong, and a change that builds can still break behaviour. Read the diff, run the site, and commit in small steps so a bad change is one revert away. Use `/clear` between unrelated tasks so old context doesn't bleed in, and `/compact` when a long session gets heavy.

## Deploying what you build

Once a feature works, push it to a branch and let your host build a preview before it touches production. Hosts like Vercel and Netlify create preview deployments for branches automatically, so you can test the change on a real URL first. If you haven't chosen a host, this comparison of [Vercel, Netlify and Cloudflare Pages free tiers](https://www.isamueldev.blog/blog/vercel-vs-netlify-vs-cloudflare-pages-free-tier/) covers the limits that matter for a small site.

## Mistakes to avoid

- **Giant requests.** "Rebuild my whole site" produces a mess. Ask for one thing at a time.
- **No build check.** If you never tell it to run the build, you may get code that doesn't compile.
- **Skimming the plan.** That's how you end up with a rewritten file you didn't want.
- **An empty CLAUDE.md.** You'll repeat yourself every session.

## FAQ

### Is Claude Code free?

No. It needs a paid Claude subscription or API billing, and the two are billed differently. Check Anthropic's official pricing and billing pages for current details.

### Do I need to know how to code?

You'll get far more from it if you can read what it writes. Beginners can use it, but you're responsible for what ships, so review every change.

### Can I use Claude Code on my phone?

Yes, but not through regular chat. The Claude app's Code tab and the browser version at `claude.ai/code` both run Claude Code sessions in the cloud against a GitHub repository. Ordinary mobile chat is a different thing and doesn't edit your project.

### Will it work on my existing project?

Yes. Run `/init` so it learns your structure and conventions, then start with a small task to see how it handles your code.

### Is it safe to give it access to my files?

It depends on your permission mode and settings. Some actions can run without a prompt for each one. Use stricter modes while you learn it, deny access to `.env` files and keys, and keep your work committed.

### How is it different from a regular chatbot?

A chatbot answers in a window and you apply the result. Claude Code works inside your project, edits files and runs your commands itself.

## Where to start

Pick one small, annoying task you've been avoiding. Run `/init`, write five honest lines in `CLAUDE.md`, ask for a plan, and read every change. If that goes well, give it something bigger next time.
