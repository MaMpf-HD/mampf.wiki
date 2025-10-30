We employ the great [**Vite Ruby**](https://vite-ruby.netlify.app/), which brings the frontend build tool [Vite](https://vite.dev/) to Ruby. <sub>Previously, we used the now sunsetted [webpacker](https://github.com/rails/webpacker) ([webpack](https://webpack.js.org/), without the *er* at the end, is still active though).</sub>

## Vite inside Docker Containers

> [!warning]
> This site is currently under construction.

We use it as follows:

- MaMpf App Development Container. In this container, we also run local RSpec unit tests via `RUBY_ENV=test` and talking to the `test` database in the db container. But these tests just execute `rspec` and don't actually need the MaMpf UI. We just let them run in this container, such that integration with Ruby LSP works.
- MaMpf App Test Container.
  - Cypress needs to interact with the whole MaMpf app, including its UI. But here we want to interact with an empty database, which is why we run this app in a separate container that also uses the `test` db from the db container.
  - Started automatically in the Dev Container setup with `RAILS_ENV=test` 
  - Vite Test Server starts inside this container automatically. It serves assets from a special folder, but *not* precompiled assets.
  - Reused in CI/CD?


