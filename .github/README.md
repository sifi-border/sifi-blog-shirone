# sifi-blog

[![Cloudflare Pages](https://img.shields.io/github/check-runs/sifi-border/sifi-blog-shirone/main?nameFilter=Cloudflare%20Pages&label=Cloudflare%20Pages&logo=cloudflare&logoColor=F38020&labelColor=1D1D1D)](https://blog.sifi-border.net/)

The theme and build of [blog.sifi-border.net](https://blog.sifi-border.net/), based on [Shirone](https://github.com/LyraVoid/Shirone). The upstream README is kept in [README.md](../README.md).

Posts and all settings live in the private repo `sifi-border/sifi-blog-content`. This repo only holds Shirone plus the changes listed below.

## Setup

Requires Node.js 26.13+ (see `.nvmrc`) and pnpm 11. Clone both repos side by side:

```bash
git clone git@github.com:sifi-border/sifi-blog-content.git ../sifi-blog-content
echo 'CONTENT_DIR=../sifi-blog-content' > .env
pnpm install
```

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Dev server at `http://localhost:4321` |
| `pnpm content:watch` | Second terminal: copy edits in the content repo as you save |
| `pnpm new-post <dirname>` | Create a draft in the content repo |
| `pnpm build` | Production build |

Always edit posts and settings in the content repo. `src/content/` here is a copy, and the next sync overwrites it.

On a hosting platform, set `CONTENT_REPO_URL` to `https://x-access-token:<TOKEN>@github.com/sifi-border/sifi-blog-content.git` instead of `CONTENT_DIR`.

## Changes from Shirone

- Posts with a future `published` date stay hidden until that day (`src/utils/content-utils.ts`)
- Bluesky reactions under posts with a `bsky` URL (`src/components/organisms/comment/Bluesky*`)
- Japanese font stack (`src/styles/font-faces.css`)
- Colors of the previous blog until a visitor picks another palette style (`src/styles/fuwari-colors.css`, `data-scheme-picked`)
- Lower banner (`src/constants/constants.ts`, `src/layouts/Layout.astro`)
- Wider chess boards on phones (`src/styles/markdown/generic.styl`)
- Demo content, upstream CI and Dependabot are removed. Dependency updates come with Shirone

## Updating Shirone

```bash
git remote add upstream https://github.com/LyraVoid/Shirone.git  # once
git switch -c update-shirone
git fetch upstream
git merge upstream/main
```

If a file that was removed here conflicts, remove it again with `git rm`. Open a PR and merge it with a merge commit, not a squash, or the next update will conflict again.
