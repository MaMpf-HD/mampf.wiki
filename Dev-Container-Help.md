<sub>As usual, by "command" we refer to a command in the VSCode [Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette).</sub>

This is a "frequently asked questions"-style list for many different scenarios. Before reporting an error to the MaMpf core developer team:
- Search for your error in this FAQ list.
- Search for your error on the Internet.
- Try to restart VSCode (via the `Reload Window` command).
- If the error persists, try to rebuild the Dev Container.
- If nothing helped, reach out for help. Please provide a logfile or at least the specific error message you encounter, otherwise we cannot assist you.


## FAQ: I get errors upon building my Dev Container

Even though the whole environment is dockerized, there can always occur some errors. Don't panic. You have to investigate what the error is and react accordingly. Whenever something is wrong with the Dev Container configuration itself, luckily, there will be a **recovery container** created for you. This is such that you can edit config files, fix them, and then rebuild the container.

Note that you as a team member will probably not have to edit these files. In case something is not working with the Dev Containers, ask for help. But please always include a log, otherwise we cannot help.

- In a Dev Container hosted locally
  - In VSCode, use the commands `Dev Containers: Show Container Log` and `Dev Containers: Reopen in Container`.
  - You might find [this full configuration loop](https://code.visualstudio.com/docs/devcontainers/create-dev-container#_full-configuration-edit-loop) insightful.
- In a Dev Container hosted on GitHub Codespaces
  - In VSCode, use the commands `Codespaces: View Creation log` and `Codespaces: Rebuild Container`.
  - You might find [this page about GitHub Codespaces logs](https://docs.github.com/en/codespaces/troubleshooting/github-codespaces-logs) helpful.


## FAQ: I get permission denied errors

Usually, permissions for the files of the MaMpf repo should be correctly set. If not, try to run the following command in the Dev Container, which will make the `mampf` user the owner of all workspace files.

```sh
cd /workspaces/mampf/
sudo chown -R mampf ./
```


## FAQ: After starting the codespace, the `postCreateCommand` runs, but at the end it looks like it hangs

<img width="3156" src="https://github.com/user-attachments/assets/d89e61e9-43ba-4709-9012-d6104620d8b7" />

Sometimes after having rebuilt a container, this happens to me. It's probably some VSCode Dev Container issue that you shouldn't worry about too much. It seems like the script is still run until completion in the background, just the last part is not correctly logged to this pane. Use the command `View Creation Log` to see the full log. You should find this emoji somewhere at the end: 👋.

Note that you can always rerun the boot script again, it is idempotent: `.devcontainer/boot.sh`. Furthermore, if your shell looks something like this, the script probably ran through fine:

<img width="400" src="https://github.com/user-attachments/assets/685966f2-6242-429f-8e2a-cd7b310f90bd" />


## FAQ: I don't see anything when clicking on a port

For some ports you have to start something in order to see something in the browser. This should be marked in the port label, e.g. `MaMpf App (needs manual start)`. In this case, use the `Run Task` command to start the respective app.

<img width="1419" src="https://github.com/user-attachments/assets/94f48b2e-fc33-4b77-ae2f-8e09552f7f05" />


## FAQ: I get `PG::UndefinedTable` errors (`relation "media" does not exist`)

You get this error:

```sh
ActiveRecord::StatementInvalid: PG::UndefinedTable: ERROR:  relation "media" does not exist
LINE 10:  WHERE a.attrelid = '"media"'::regclass
```

if you haven't seeded the MaMpf database before starting the app. To do so, just run the "Seed MaMpf Database" Task.


## FAQ: When I try to start the MaMpf app, I get a "socket already in use" error for a port like 3000 or 3145

This is probably due to a left-over stale MaMpf instance you have running somewhere in the background. During startup, we try to kill processes that occupy our ports, but sometimes this doesn't work.

To fix this, go to the VSCode Ports pane. There, you will see the running processes. In my case, I still had a running puma process on port 3000 since I didn't stop the task properly before deconnecting from the workspace.

To fix this, run a `ps aux | grep puma` to find the puma process. Note down its process id (pid) and kill it with `kill <pid>`. If it still shows up in the `ps aux` list, force-kill the process via `kill -9 <pid>`.

You might also find this command helpful: `lsof -i :3036`, where in this example we check which process is blocking port `3036`.


## FAQ: bundler waiting for another process to let go of lock

When you get this error upon starting the MaMpf app, look into the logs of the `app-test` container. It is probably booting up and therefore locks the `Gemfile.lock` while installing the dependencies. Just wait a handful of seconds and try again.


## FAQ: I see a "Welcome to OpenResty" screen on localhost

Look into the nginx container logs. Restart the nginx container and it should work.


## FAQ: Ruby LSP cannot start, stack level too deep

If you see this error inside the Ruby LSP extension pane

```sh
(mampf) /usr/local/lib/ruby/3.4.0/pathname.rb:51:in 'Pathname#chop_basename': stack level too deep (SystemStackError)
```

it's probably related to [this issue](https://github.com/Shopify/ruby-lsp/issues/3730). Simply execute `rm -rf .ruby-lsp/` and restart the Ruby LSP server and it should work fine.


## FAQ: I can't connect to the VNC (to see the Playwright browser), the connection was refused

Sometimes the port is not correctly forwarded by VSCode, even though the port is shown as forwarded in the ports pane. Try to fix this by opening the ports pane in VSCode (use the command: `Ports: Focus on Ports View`). Then remove the port responsible for VNC, i.e. `5933` (at the time of writing). Right after that, add it back in manually. Your VNC should now be able to connect to `localhost:5933`.


## FAQ: I don't see any Playwright tests in the test explorer

Just click on the `Refresh Tests` button and it should work.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e28ef0a6-ba0d-40a4-a127-dc64c9d2895e" />


## FAQ: Playwright tests suddenly don't work anymore

You may also see weird messages from Vite, e.g. that a `chunk.js` could not be correctly resolved. To find out what is happening, look into the logs of the `app-test` container. Restart this container and it should hopefully work again.

## FAQ: Low diskspace on GitHub Codespaces

Clean up with `docker system prune -a -f --volumes`. In my case, this gave me back almost 20GB (!). See also [here](https://stackoverflow.com/questions/30604846/docker-complains-about-no-space-left-on-device-how-to-clean-up#comment123188930_45366763).

## FAQ: Docker client version is too new

I get this error when I try to execute any docker command in GitHub Codespaces right now, e.g. `docker ps`:

```
Error response from daemon: client version 1.52 is too new. Maximum supported API version is 1.43
```

To be able to make it work in the terminal, just do `export DOCKER_API_VERSION=1.43`. I don't know where this error really comes from. Due to this, no containers are shown in VSCode with the same error. But at least the terminal works for now. If you have a better fix, let us know.

## FAQ: WSL is taking up too much space

See [this comment](https://github.com/microsoft/WSL/issues/4699#issuecomment-627133168) to compact an overly large `ext4.vhdx` file. You can probably easily find the path to this file via [TreeSize](https://www.jam-software.com/treesize). For me, it's here:

```
C:\Users\username\AppData\Local\Packages\CanonicalGroupLimited.UbuntuonWindows_somehash\LocalState\ext4.vhdx`
```