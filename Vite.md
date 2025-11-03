> [!warning]
> This site is currently under construction.

We employ the great [**Vite Ruby**](https://vite-ruby.netlify.app/), which brings the frontend build tool [Vite](https://vite.dev/) to Ruby. <sub>Previously, we used the now sunsetted [webpacker](https://github.com/rails/webpacker) ([webpack](https://webpack.js.org/), without the *er* at the end, is still active though).</sub>

### Vite inside in Dev Containers

- The MaMpf app is started inside the `app` container. Inside this container, a Vite Dev server runs on another port and serves assets on the fly.<br>`RAILS_ENV=development NODE_ENV=development`.
- RSpec tests also run inside the development MaMpf `app` container, where the Vite Dev server is running on another port. <sub>Reusing the Vite Dev server for serving assets for RSpec tests is just convenient and has no known downside (except that you have to start the MaMpf `app` container in order to correctly run through all tests). This saves us from yet another Dockerfile with Node.js installed that just runs Vite in it.</sub><br>`RAILS_ENV=test NODE_ENV=development`.
- e2e tests (Cypress, Playwright) need a whole MaMpf UI that we start inside a separate `app-test` container, which spins up its own Vite e2e Test server. It will serve assets from another temporary Vite folder.<br>`RAILS_ENV=test NODE_ENV=test`.


### Vite in CI/CD & Staging/Production

Inside CI/CD, in any staging environment (experimental, next) & in production, we don't use Vite at all during runtime [for more reliable testing](https://vite-ruby.netlify.app/guide/development.html#integration-tests-in-the-ci-%E2%9C%85). Instead, we pre-compile the static assets there (which of course makes use of Vite, but only once during "compile-time").

- RSpec tests are run inside the `app-test` container. No Vite server is running here, as we override the entrypoint of the `app-test` container to the empty string via `--entrypoint=""`.<br>`RAILS_ENV=test` (`NODE_ENV` does not matter here).
- e2e integration tests (Cypress, Playwright) are also run inside the `app-test` container. The entrypoint is overwritten to contain `DISABLE_VITE_IN_CI=true`, but it still executes the usual `init-and-run.sh` file.<br>`RAILS_ENV=test` (`NODE_ENV` does not matter here).
