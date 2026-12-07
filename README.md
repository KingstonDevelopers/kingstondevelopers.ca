### Developing

This project uses `@11ty/eleventy` to create a statically generated site and
`pnpm` as its package manager. It is deployed to Cloudflare Workers as static
assets; pushes to `main` deploy automatically.

Run `pnpm install`, then use `pnpm build` to generate a production ready build,
or `pnpm dev` to run a local web server that also watches for updates to files.

Nunjucks files (`*.njk`) files are essentially jinja templating. If you're 
using phpstorm you can add `*.njk` to the Twig file type to get some decent 
syntax highlighting.

Uncompressed originals of optimized images are kept in `assets/originals/`,
outside `src/`, so they aren't deployed.
