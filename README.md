<div align="center">
    <img src="public/favicon.png" height="90px" width="auto"  alt="Repo logo"/>
    <h1>
        <a href="https://fernandoarteaga.dev" target="_blank">fernandoarteaga.dev</a>
    </h1>
</div>

It is a personal website where I can share my projects, experiences and knowledge.

This project was developed using [Astro](https://astro.build/) and hosted on [Cloudflare Pages](https://pages.cloudflare.com/).

![Astro](https://img.shields.io/badge/astro-%232C2052.svg?style=for-the-badge&logo=astro&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=Cloudflare&logoColor=white)

## Requirements

- [NodeJS](https://nodejs.org/en/download/) >= v24 (exact version in [.node-version](.node-version))
- [pnpm](https://pnpm.io/installation) >= v10 (npm is blocked by the `engines` config)

## Development

Install the dependencies:

```bash
pnpm install
```

Start the development server:

```bash
pnpm run dev
```

Type-check the project (`.ts`, `.astro` and the blog content schema):

```bash
pnpm run check
```

## Building

Create the static build in `dist/`:

```bash
pnpm run build
```

Preview the build with `pnpm run preview`.

## Deployment

The website is hosted on [Cloudflare Pages](https://developers.cloudflare.com/pages/framework-guides/deploy-an-astro-site/).
When a new commit is pushed to the `main` branch, the website is automatically deployed.

## Icons

The icons used in this project were taken from [iconify](https://icon-sets.iconify.design/).

We're using the [Remix Icon](https://icon-sets.iconify.design/ri/) set.

## Resume

The [resume](./resume.json) follows the [jsonresume](https://jsonresume.org/) schema. It is the data source for the `/resume` and `/projects` pages.

## Documentation

Architecture, conventions and runbooks live in the project wiki: start at [wiki/index.md](wiki/index.md).

## Versioning strategy

The project uses [Semantic Versioning](https://semver.org/) in the `package.json` version field.
There is no CHANGELOG and no release tags; every push to `main` is a release.
