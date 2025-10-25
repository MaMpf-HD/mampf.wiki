> [!warning]
> This page is outdated, please refer to the new [Setup](Setup) and [Development](Development) guides.

## Installing MaMpf on your server or locally

The following two guides are likely to be outdated. Instead, start with the section below if you're a new team member.

- See the **installation guide** [here](https://github.com/MaMpf-HD/mampf/blob/main/INSTALL.md). _(Maybe outsource to the wiki?)_
- See the **testing guide** [here](https://github.com/MaMpf-HD/mampf/blob/main/TESTING.md). _(This one has not been checked for some time and might be outdated)._

## Setting up your workspace (as a dev team member)

**Prerequisites**:

Yes, there are quite a few tools that you need. But once you've installed them, updates are only necessary once in a while, so it's just a pain in the beginning. Read each bullet point to the end, then follow the commands. Proceed with every bullet point. This way you don't miss any important information.

When new tools are installed and commands are "not found", you'll probably have to just re-open your terminal such that new configurations are loaded. If you encounter issues like build errors, there's probably some underlying `...-dev` Linux package missing. Via a quick search on the Internet, you will probably find out which one to install.

- [ ] Have [git](https://git-scm.com/) installed.
- [ ] Install a working Ruby environment. We recommend [rbenv](https://github.com/rbenv/rbenv). With that ruby environment, you can then install a Ruby version as described in [their Readme](https://github.com/rbenv/rbenv?tab=readme-ov-file#installing-ruby-versions). Make sure to install the same version as is specified at the top of our [Gemfile](https://github.com/MaMpf-HD/mampf/blob/main/Gemfile).
- [ ] Install [Bundler](https://bundler.io/) as Ruby package manager (these "packages"/libraries are called gems in Ruby). E.g. do `gem install bundler`.
- [ ] Install [Node.js](https://nodejs.org/en) (one of its latest versions (LTS)). [nvm](https://github.com/nvm-sh/nvm) is a popular way to manage your Node.js versions. Install it as described [here](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating) and don't forget to actually install Node.js afterwards as described [here](https://github.com/nvm-sh/nvm?tab=readme-ov-file#usage). Alternatively, just go to [here](https://nodejs.org/fr/download/package-manager), select linux and nvm, and it will show you the instructions. You need Node.js locally for JavaScript linting (among others). Also install [Yarn](https://classic.yarnpkg.com/lang/en/docs/install/) as Node.js package manager.
- [ ] Install a recent [Python](https://python.org/downloads) version (`>=3.8`). This is only needed such that the VSCode Test explorer can execute a custom Python script to initiate unit tests inside the Docker Desktop environment.
- [ ] Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) as our containerization tool. This is crucial for developing as you don't want to have to setup the database, the mail server, mampf itself etc. manually all the time.

**Then MaMpf-specific**:
- [ ] Clone the MaMpf Git repo locally. Make sure to also include the `pdfcomprezzor` submodule by using `git clone --recurse-submodules`. If you've already cloned the repo without the `--recurse-submodules` flag, run `git submodule update --init --recursive`.<br>If you're working on Windows, we highly recommend to use [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) (with Ubuntu 24 LTS). Make sure to run `wsl --update` in Powershell. For Windows users, you may also like the [Windows Terminal](https://learn.microsoft.com/de-de/windows/terminal/install).
- [ ] Optional: Install the [recommended workspace extensions](https://code.visualstudio.com/docs/editor/extension-marketplace#_workspace-recommended-extensions) in VSCode. We highly recommend [VSCode](https://code.visualstudio.com/) as editor. Many settings and convenience features are already pre-populated for you to ease onboarding and working with VSCode and multiple team members use it.
- [ ] Install the Node.js packages with yarn: `yarn install`
- [ ] Install Ruby gems: `bundle install`. Some gems might install using native extension. If you encounter an error during the installation of `pg`, you probably need to install `sudo apt install libpq-dev` first.
- [ ] There are many commands that you use frequently. We make them easily accessible via the [`just`](https://github.com/casey/just) command line runner. To install it, see the [section below](#installation-of-just-command-line-runner).

**To finally start MaMpf locally**:
- [ ] Make sure you've started Docker Desktop.
- [ ] Run `just docker up-reseed -d` to construct the database and fill it with some data (e.g. with users, lectures, home assignments etc.) from [here](https://github.com/MaMpf-HD/mampf-init-data).
- [ ] If later on, you want to start the Docker containers again, use `just docker up-logs` (or `just docker up -d` if you don't want to see the logs). Inside Docker Desktop, you can also click on the containers to see the log.
- [ ] After having preseeded the database and started the containers, access [`http://localhost:3000/`](http://localhost:3000/). You should see the MaMpf login screen 🎉 The first time, it takes a while before all HTML files are completely rendered by Ruby on Rails. Also note that you might get an error screen showing "Migrations pending". These are database migrations. Just click on the button in the browser to perform the migrations.

**To continue:**
Get to know more about how we structure code, how to lint Ruby, JavaScript etc. files and how we work by checking out the other Wiki pages. Don't hesitate to ask a team member if you're stuck; it happens to all of us.



## Installation of `just` (command-line runner)

[`just`](https://github.com/casey/just) is an amazing command line runner that we employ to document frequently-used commands and make them available at your fingertips. To install `just`, follow these steps:

Do **not** install `just` via `apt` or another package manager as the version there might be outdated; and we may make use of features that require the most up-to-date version.

- [ ] Make sure you have a LTS-version of [Node.js](https://nodejs.org/) installed.
- [ ] Go the directory where you cloned the mampf repository and where the `package.json` is located.
- [ ] Run `yarn just-install` (the commands that will run can be seen in the `package.json` file).
- [ ] Reload your current shell (e.g. close and open it again). Type `just --version` and it should give the version of `just`.
- [ ] Finally, use `just` by executing `just` in your shell and you will see available commands with comments explaining what they do.

If you want to update `just` later on, run `yarn just-update`.



## After a Ruby version update

A PR might update the Ruby version. For your local setup to still work, you have to make sure that your local Ruby version matches that of the `Gemfile`.

```shell
# Update rbenv to the latest version, e.g. via the rbenv-installer
# https://github.com/rbenv/rbenv-installer?tab=readme-ov-file#rbenv-installer
curl -fsSL https://github.com/rbenv/rbenv-installer/raw/HEAD/bin/rbenv-installer | bash

# List available install options. This list should contain 3.3.8
rbenv install -l

# Install Ruby 3.3.8 locally. This will take some time.
rbenv install 3.3.8

# Use the new version. If you only want to use this version for the folder
# where you've cloned MaMpf, use `rbenv local` instead.
rbenv global 3.3.8

# Install deps from lockfile (as usual after such a PR)
bundle install

```
