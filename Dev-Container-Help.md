## FAQ: I get errors upon building my Dev Container

Even though the whole environment is dockerized, there can always occur some errors. Don't panic. You have to investigate what the error is and react accordingly. Whenever something is wrong with the Dev Container configuration itself, luckily, there will be a **recovery container** created for you. This is such that you can edit config files, fix them, and then rebuild the container.

Note that you as a team member will probably not have to edit these files. In case something is not working with the Dev Containers, ask for help. But please always include a log, otherwise we cannot help.

<sub>In the following, by "command" we refer to a command in the VSCode [Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette).</sub>

- In a Dev Container hosted locally
  - In VSCode, use the commands `Dev Containers: Show Container Log` and `Dev Containers: Reopen in Container`.
  - You might find [this full configuration loop](https://code.visualstudio.com/docs/devcontainers/create-dev-container#_full-configuration-edit-loop) insightful.
- In a Dev Container hosted on GitHub Codespaces
  - In VSCode, use the commands `Codespaces: View Creation log` and `Codespaces: Rebuild Container`.
  - You might find [this page about GitHub Codespaces logs](https://docs.github.com/en/codespaces/troubleshooting/github-codespaces-logs) helpful.

## FAQ: I don't see any MaMpf-related VSCode Tasks

We use an extension that lets us configure VSCode tasks with `just`. Sometimes, it doesn't automatically detect the available tasks in the workspace. To let it find them, use the command `Run Task`, then: `vscode-just: Run default recipe`. Afterwards, when you use the command `Run Task` again, it should show MaMpf-related tasks that we specified in `.vscode/tasks.json`.

## FAQ: I don't see anything when clicking on a port

TODO: explain viewing container logs, restarting containers etc. explain that initial view takes longer (no caching), e.g. on MaMpf main app

