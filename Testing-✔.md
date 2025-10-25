> [!warning]
> This page is outdated, please refer to the new [Developing](Developing) guide.

## **🌟 Unit tests**

![testing in vscode](https://github.com/MaMpf-HD/mampf/assets/37160523/e292d022-9a96-4130-94d6-c03be72fa4fe)

In **VSCode**, you can install the recommended extension "Ruby Test Explorer". You must also have a recent version of python installed (at least Python3.8). Then go to tests and click on `Run all tests`. See the "Output" tab in VSCode for errors of the plugin. You can also go to a `_spec.rb` file and run tests from there individually.

Note that in the test explorer pane, you should prefer to use `Run all tests` instead of "Run tests" for the "models". This is because with "Run all tests" only one docker container will be created while for the latter, a new docker container is created for every new `_spec.rb` file. The creation of the docker container takes quite some time, so use `Run all tests` to get faster test results (really a lot faster, like ~15min vs. ~1min).

In other IDEs, use respective test extensions. From the shell you can invoke the tests using `just test rspec`.

### Guidelines / tips

- [RSpec style guidelines](https://rspec.rubystyle.guide/#naming) (especially for naming)

### Troubleshooting
- In VSCode, open the `Output` pane and choose `Ruby Test Explorer Log` to see the output of the extension. This is the place where you might find error messages, e.g. if no tests are shown in the test explorer.
- One possible hickup might be a lost connection to the database. In this case, simply restart the `db` docker container in the `test` environment and it should work again.


### Code coverage

We use Codecov to track our code coverage. See the dashboard [here](https://app.codecov.io/gh/MaMpf-HD/mampf).


---


## **🌟 Cypress frontend tests**

![cypress frontend tests](https://github.com/MaMpf-HD/mampf/assets/37160523/facbe344-74fd-443f-b742-29c1a981113b)

We use Cypress as frontend Javascript testing framework. The cypress tests can be found in the `spec/cypress/e2e/` folder. They will also run in our pipeline via GitHub Actions. To run them locally, use the following command:

```sh
just test cypress
```

> [!tip]
> This command will start up the test containers. At every start, the MaMpf test container will download all necessary dependencies (`bundle install && yarn install`). If you already have them, fine, the commands will notice that. But for the very first time, installing these dependencies might take a while. The cypress container will wait at max 2 minutes for the MaMpf container to come online, after that it errors out. That's why you can run `just test install-dependencies` once to make sure that all test dependencies are available.


Wait a few seconds for the Cypress test runner UI to show up (we're waiting for the MaMpf container to come online). Whenever you close this window, the Docker containers will automatically stop.

If you're using WSL, make sure to have an up-to-date version `wsl --update` (the latest version includes an X11 server by means of [WSLg](https://github.com/microsoft/wslg)). After running the above command, a window should open up with the Cypress test runner UI. This window is GUI-forwarded from the Linux WSL system to your Windows system.

Note that cypress shares the test database with the Rails unit tests. This shouldn't be a problem as they both clean the whole database before they execute anything. But this means, we shouldn't run cypress and unit tests at the same time.

### Guidelines / tips

- A must! Learn about the Cypress fundamentals [**in this interactive guide by Cypress**](https://learn.cypress.io/cypress-fundamentals).
- [Cypress starting guide](https://docs.cypress.io/guides/core-concepts/introduction-to-cypress)
- [Cypress best practices](https://docs.cypress.io/guides/references/best-practices)
- [Cypress assertions list](https://docs.cypress.io/guides/references/assertions) (for reference)
- Please also read [this section about retriability](https://docs.cypress.io/guides/core-concepts/retry-ability#Only-queries-are-retried) to learn that you should _not_ chain of actions, e.g. `click()`. This is especially important to avoid writing flaky tests.
- How can I wait for my XHR requests to be complete? See [the last paragraph in this section](https://docs.cypress.io/faq/questions/using-cypress-faq#How-do-I-wait-for-my-application-to-load). I.e. use `intercept()` in combination with `wait()`.
- Use `it.only()` if you only want that test to be run. You might also want to use `it.skip()`. Also works with `describe.only()` or `describe.skip()`.
- [Custom commands](https://docs.cypress.io/api/cypress-api/custom-commands): Make sure to look into the [`spec/cypress/support/commands.js`](https://github.com/MaMpf-HD/mampf/blob/main/spec/cypress/support/commands.js) file where we have added many useful commands to use in your Cypress tests, e.g. `cy.getBySelector("your-selector")`, instead of having to write `cy.get("[data-cy='your-selector']")` all the time.
