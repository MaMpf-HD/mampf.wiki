Currently only available on branch [pipeline/tests](https://github.com/MaMpf-HD/mampf/pull/581).

![testing in vscode](https://private-user-images.githubusercontent.com/37160523/290691880-abec8659-55b6-4dd0-b13c-5f7aef1796d5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ3NDI4MDMsIm5iZiI6MTcwNDc0MjUwMywicGF0aCI6Ii8zNzE2MDUyMy8yOTA2OTE4ODAtYWJlYzg2NTktNTViNi00ZGQwLWIxM2MtNWY3YWVmMTc5NmQ1LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMDglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTA4VDE5MzUwM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWNmZjQ3MmRiMTY1NjJmMTg2MzMxMDU4ZDg5YTIyZTA2NjkyMjhhOGQ3ZDAxMTcxYWZmY2ViZDI1MTg4MDcyZWMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.ixe0YZyZQ1cMUsvT4JiFE9gpqfMZ-yPpuNt5L7sq7DI)

In **VSCode**, you can install the recommended extension "Ruby Test Explorer". You must also have a recent version of python installed (at least Python3.8). Then go to tests and click on `Run all tests`. See the "Output" tab in VSCode for errors of the plugin. You can also go to a `_spec.rb` file and run tests from there individually.

Note that in the test explorer pane, you should prefer to use `Run all tests` instead of "Run tests" for the "models". This is because with "Run all tests" only one docker container will be created while for the latter, a new docker container is created for every new `_spec.rb` file. The creation of the docker container takes quite some time, so use `Run all tests` to get faster test results (really a lot faster, like ~15min vs. ~1min).

In other IDEs, use respective test extensions. From the shell you can invoke the tests using TODO (include `just` command).


## Troubleshooting
- In VSCode, open the `Output` pane and choose `Ruby Test Explorer Log` to see the output of the extension. This is the place where you might find error messages, e.g. if no tests are shown in the test explorer.
- One possible hickup might be a lost connection to the database. In this case, simply restart the `db` docker container in the `test` environment and it should work again.


## Code coverage

We use Codecov to track our code coverage. See the dashboard [here](https://app.codecov.io/gh/MaMpf-HD/mampf).


## Conventions

- [RSpec style guidelines](https://rspec.rubystyle.guide/#naming) (especially for naming)