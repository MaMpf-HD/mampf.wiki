## Installing MaMpf on your server or locally
- See the **installation guide** [here](https://github.com/MaMpf-HD/mampf/blob/main/INSTALL.md). _(Maybe outsource to the wiki?)_
- See the **testing guide** [here](https://github.com/MaMpf-HD/mampf/blob/main/TESTING.md). _(This one has not been checked for some time and might be outdated)._

## Setting up your workspace (as a dev team member)

**Prerequisites**:
- [ ] Have [git](https://git-scm.com/) installed.
- [ ] Install a working Ruby environment. We recommend [rbenv](https://github.com/rbenv/rbenv). With that ruby environment, you can then install a Ruby version as described in [their Readme](https://github.com/rbenv/rbenv?tab=readme-ov-file#installing-ruby-versions).
- [ ] Install [Bundler](https://bundler.io/) as Ruby package manager (these "packages"/libraries are called gems in Ruby).
- [ ] Install [Node.js](https://nodejs.org/en) in one of its latest versions (LTS). You need this locally for JavaScript linting (among others). Also install [Yarn](https://classic.yarnpkg.com/lang/en/docs/install/) as Node.js package manager.
- [ ] Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) as our containerization tool. This is crucial for developing as you don't want to have to setup the database, the mail server, mampf itself etc. manually all the time.

**Then MaMpf-specific**:
- [ ] Clone the MaMpf Git repo locally. If you're working on Windows, we highly recommend to use [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) (with Ubuntu 24 LTS). Make sure to run `wsl --update` in Powershell. For Windows users, you may also like the [Windows Terminal](https://learn.microsoft.com/de-de/windows/terminal/install)
- [ ] Optional: Install the [recommended workspace extensions](https://code.visualstudio.com/docs/editor/extension-marketplace#_workspace-recommended-extensions) in VSCode. We highly recommend [VSCode](https://code.visualstudio.com/) as editor. Many settings and convenience features are already pre-populated for you to ease onboarding and working with VSCode and multiple team members use it.
- [ ] Install the Node.js packages with yarn: `yarn install`
- [ ] Install Ruby gems: `bundle install`
- [ ] There are many commands that you use frequently. We make them easily accessible via the [`just`](https://github.com/casey/just) command line runner. To install it, run `yarn just-install` in the directory where you installed mampf and where the `package.json` is located. Do _not_ install `just` via `apt` as the version there might be outdated. After having installed it, reload your current shell. Type `just --version` and it should not fail. Then type `just` and you will see available commands with comments explaining what they do. If you want to update `just` later on, run `yarn just-update`.

**To finally start MaMpf locally**:
- [ ] Make sure you've started Docker Desktop.
- [ ] Run `just docker up -d`
- [ ] Wait a bit, then access `http://localhost:3000/`. You should see the MaMpf login screen 🎉
- [ ] In order to login, you need actual users in the database. We have some initial data available with users, and lectures, homework assignments etc. Preseed the database via `just docker up-reseed -d`.

**To continue:**
Get to know more about how we structure code, how to lint Ruby, JavaScript etc. files and how we work by checking out the other Wiki pages. Don't hesitate to ask a team member if you're stuck; it happens to all of us.
