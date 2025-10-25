_This wiki page assumes that you have a working Dev Container as discussed in the setup guide._

<sub>As usual, by "command" we refer to a command in the VSCode [Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette).</sub>

## Starting the MaMpf app

The Dev Container is started inside the main container where the MaMpf Rails app itself can run (and not to a database container as an example). So you just need to run a command that spins up the Rails server.
- If you've built the container for the first time, you need to add some dummy data to the database (which we call "pre-seeding"): simply run `just seed` in the terminal. Or even easier, use the VSCode command `Run Task` to do so.
- Afterwards, start the MaMpf app by running `just up` in the terminal. Or easier: press `Ctrl+Shift+B` to run the default build task; all it's doing is running `just up` without you having to type it :)

Finally, go to the ports pane by using the `Toggle Ports` command. The ports are labeled and should be self-explanatory. Click on the world icon to open the local address. Access every port and find out what it does.

✨ Congratulations, you are now ready to change MaMpf code, see how it affects the app locally, and then commit the changes and push it to a new branch.
