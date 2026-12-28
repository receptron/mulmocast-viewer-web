# yarn build:server always fails (#47)

The root script calls a `build` script that the server package does not have.

- Take over `build` (a wrangler dry run, which deploys nothing) and `type-check` from the template repository.
- Build the web part first, because wrangler reads `web/dist`.
- Let the root `type-check` cover both parts, as in the template, and run both server scripts in CI.
- Remove the other commands from the docs that do not exist (`deploy-prod`, `config:dev`, `config:prod`). There is one worker and one config file.
