# TrendNest Media Website

Source code for the [TrendNest Media](https://www.trendnestmedia.com/) marketing site and blog: a statically exported Next.js frontend deployed to AWS with CDK and GitHub Actions.

**Live site:** <https://www.trendnestmedia.com/>

![TrendNest Media homepage](<img width="1130" height="821" alt="image" src="https://github.com/user-attachments/assets/368ac0ab-cb3c-47de-aac0-350e885693fc" />)

## Features

- Next.js 15 (App Router) frontend written in TypeScript, styled with Tailwind CSS 4
- Statically exported site, rebuilt and redeployed automatically when a new blog post is published
- Slug-based blog URLs and a contact page
- Blog data served by AWS Lambda and stored in DynamoDB
- Automatic sitemap generation with `next-sitemap`
- Form-to-post pipeline: a Google Apps Script form submission triggers a GitHub Actions rebuild, so new posts go live without a manual deploy

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS 4 |
| Backend | AWS Lambda, DynamoDB |
| Infrastructure | AWS CDK (TypeScript) |
| CI/CD | GitHub Actions |
| Tooling | pnpm workspaces, ESLint, Turbopack |

## How Publishing Works

```
Google Form → Google Apps Script
                    │  repository_dispatch (new-blog-post)
                    ▼
            GitHub Actions workflow
        build Next.js static export
                    │
                    ▼
     cdk deploy MarketingFrontendStack
                    │
                    ▼
             Live site on AWS
```

The workflow in `.github/workflows/deploy-frontend.yml` runs on:

- pushes to `main` that change `apps/web/`, the frontend CDK stack, or the workflow file
- a `new-blog-post` `repository_dispatch` event sent by Google Apps Script
- a manual trigger from the Actions tab

## Repository Structure

```
.
├── apps/
│   └── web/              # Next.js frontend
├── infra/                # AWS CDK app (TypeScript)
│   └── lib/              # CDK stacks, e.g. frontend-stack.ts
├── scripts/              # Helper scripts
├── .github/workflows/    # CI/CD pipelines
├── package.json
├── pnpm-workspace.yaml
└── pnpm-lock.yaml
```

## Getting Started

### Prerequisites

- Node.js 20 or later (CI uses Node 22)
- [pnpm](https://pnpm.io/) 10
- An AWS account with configured credentials (only needed to deploy)

### Run locally

```bash
git clone https://github.com/yuliamuzhchinin/marketing-site-aws.git
cd marketing-site-aws
pnpm install
pnpm --filter web dev
```

The site runs at <http://localhost:3000>.

### Scripts (in `apps/web`)

| Command | Description |
|---|---|
| `pnpm dev` | Start the dev server (Turbopack) |
| `pnpm build` | Production build; generates the sitemap afterwards |
| `pnpm start` | Serve the production build |
| `pnpm lint` | Run ESLint |

### Environment variables

Create `apps/web/.env.local`:

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_URL` | Base URL of the blog API the frontend reads from at build time |

Never commit `.env` files or credentials.

## Deployment

Deployment is automated by GitHub Actions, which needs these repository secrets:

| Secret | Purpose |
|---|---|
| `NEXT_PUBLIC_API_URL` | API URL baked into the build |
| `AWS_ACCESS_KEY_ID` | AWS deploy credentials |
| `AWS_SECRET_ACCESS_KEY` | AWS deploy credentials |

To deploy the frontend manually (region `us-west-1`):

```bash
cd infra
npm install
npx cdk diff MarketingFrontendStack
npx cdk deploy MarketingFrontendStack
```

## License

Copyright © 2026 TrendNest Media. All rights reserved.

This code is published for viewing purposes only. No permission is granted to copy, modify, or redistribute it without written permission.
