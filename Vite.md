We employ the great [**Vite Ruby**](https://vite-ruby.netlify.app/), which brings the frontend build tool [Vite](https://vite.dev/) to Ruby. <sub>Previously, we used the now sunsetted [webpacker](https://github.com/rails/webpacker) ([webpack](https://webpack.js.org/), without the *er* at the end, is still active though).</sub>

Inside the `vite.json` file, we can specify setups for different environments (but custom names are not allowed there). Unfortunately, `RAILS_ENV` has higher precedence than `NODE_ENV` in determining which environment is selected for Vite. To avoid unexpected situations, we check for `RAILS_ENV==NODE_ENV` (otherwise the container won't start).

### Vite inside in Dev Containers

- The MaMpf app is started inside the `app` container. Inside this container, a Vite Dev server runs on another port and serves assets on the fly.<br>`RAILS_ENV=development`.
- RSpec tests also run inside the development MaMpf `app` container and reuse the Vite Dev server for convenience. Even though we set `RAILS_ENV=test` here, we also set `VITE_RUBY_PORT` to that of the Vite Dev server.<sub>Reusing the Vite Dev server for serving assets for RSpec tests is just convenient and has no known downside (except that you have to start the MaMpf `app` container in order to correctly run through all tests). This saves us from yet another Dockerfile with Node.js installed that just runs Vite in it.</sub><br>`RAILS_ENV=test` (but Vite Dev server used via `VITE_RUBY_PORT`).
- e2e tests (Cypress, Playwright) need a whole MaMpf UI that we start inside a separate `app-test` container, which spins up its own Vite e2e Test server.<br>`RAILS_ENV=test`.


### Vite in CI/CD & Staging/Production

Inside CI/CD, in any staging environment (experimental, next) & in production, we don't use Vite at all during runtime [for more reliable testing](https://vite-ruby.netlify.app/guide/development.html#integration-tests-in-the-ci-%E2%9C%85). Instead, we pre-compile the static assets there (which of course makes use of Vite, but only once during "compile-time").

- RSpec tests are run inside the `app-test` container. No Vite server is running here, as we override the entrypoint of the `app-test` container to the empty string via `--entrypoint=""`.<br>`RAILS_ENV=test`.
- e2e integration tests (Cypress, Playwright) are also run inside the `app-test` container. The entrypoint is overwritten to contain `DISABLE_VITE_IN_CI=true`, but it still executes the usual `init-and-run.sh` file.<br>`RAILS_ENV=test`.
