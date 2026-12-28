# yarn build:server always fails (#47)

The root script calls a `build` script that the server package does not have.

- Take over `build` (a wrangler dry run, which deploys nothing) and `type-check` from the template repository.
- Build the web part first, because wrangler reads `web/dist`.
- Run both server scripts in CI.
