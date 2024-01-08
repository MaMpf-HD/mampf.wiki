## Linting 💫

We have different linters in place checking for style guideline violations (also in our CI/CD pipeline for every PR). Most of the linters are directly available and ready to use if you install the [**recommended extensions**](https://code.visualstudio.com/docs/editor/extension-marketplace#_recommended-extensions) in the VSCode marketplace (we've set up the recommendations specifically for MaMpf).

TODO: refer to justfile with many commands


### Setup Rubocop (Lint Ruby)
The backend of MaMpf is written in Ruby on Rails. Custom linting rules are defined in [`rubocop.yml`](https://github.com/MaMpf-HD/mampf/blob/main/.rubocop.yml).

#### Use Rubocop in VSCode
- Install the recommended `Ruby LSP` extension and you'll be ready to lint any `.rb` file.

Troubleshooting:
- Try to run the `Ruby LSP: Restart` command.
- See the output of the plugin in the `Output` pane (choose "Ruby LSP" in the dropdown).

### Setup ESLint (Lint JavaScript)
We use ESLint to lint `.js` and `.js.erb` files. In our CI/CD, we check for style guideline violations, so make sure to always submit already linted code. If you don't use VSCode, you can use the [command line](https://eslint.org/docs/latest/use/getting-started#quick-start), i.e. `yarn run eslint --fix ./your-file.js`, or the respective ESLint extension/plugin in other IDEs. We provide the respective config file in the project root (`.eslintrc.js`).

#### Use ESLint in VSCode
1. Install the ESLint extension on the marketplace (filter for the recommended extensions we set up).
2. Install the necessary node modules: `yarn install` (this includes the `eslint` npm package and some other related packages that are necessary).
3. Open any `.js` or `.js.erb` file, change something (e.g. remove a semicolon) and save the file. ESLint will automatically lint it. You can also use the `Format Document` command in the command palette.

Troubleshooting
- Try to run the `ESLint: Restart ESLint Server` command.
- See the output of the plugin in the `Output` pane (choose "ESLint" in the dropdown).



## Code structure
Some overviews over the (fairly big) MaMpf code base.

- Annotation tool & Thyme player (frontend): [Thyme overview](https://github.com/MaMpf-HD/mampf/files/13063932/thyme_uebersicht.pdf)
- Suggestions for Just:
   - Rails Sandbox
   - Reset the database to the prepopulated one



## Testing ✅
Currently only available on branch [pipeline/tests](https://github.com/MaMpf-HD/mampf/pull/581).

![testing in vscode](https://private-user-images.githubusercontent.com/37160523/290691880-abec8659-55b6-4dd0-b13c-5f7aef1796d5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ3NDI4MDMsIm5iZiI6MTcwNDc0MjUwMywicGF0aCI6Ii8zNzE2MDUyMy8yOTA2OTE4ODAtYWJlYzg2NTktNTViNi00ZGQwLWIxM2MtNWY3YWVmMTc5NmQ1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMDglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTA4VDE5MzUwM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWNmZjQ3MmRiMTY1NjJmMTg2MzMxMDU4ZDg5YTIyZTA2NjkyMjhhOGQ3ZDAxMTcxYWZmY2ViZDI1MTg4MDcyZWMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.ixe0YZyZQ1cMUsvT4JiFE9gpqfMZ-yPpuNt5L7sq7DI)

In **VSCode**, you can install the recommended extension "Ruby Test Explorer". Then go to tests and click on `Run all tests`. See the "Output" tab in VSCode for errors of the plugin. You can also go to a `_spec.rb` file and run tests from there individually.

Note that in the test explorer pane, you should prefer to use `Run all tests` instead of "Run tests" for the "models". This is because with "Run all tests" only one docker container will be created while for the latter, a new docker container is created for every new `_spec.rb` file. The creation of the docker container takes quite some time, so use `Run all tests` to get faster test results (really a lot faster, like ~15min vs. ~1min).

In other IDEs, use respective test extensions. From the shell you can invoke the tests using TODO (include `just` command).
