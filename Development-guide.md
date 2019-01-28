# Index

* [Setting up a development environment](#setting-up-a-development-environment)
    * [Required software](#required-software)
    * [Initial virtual machine setup](#initial-virtual-machine-setup)
    * [Running local tests](#running-local-tests)
* [Developing and pushing code](#developing-and-pushing-code)
    * [Updating Docker environment](#updating-docker-environment)
    * [Adding tests](#adding-tests)
        * [Test requirements](#test-requirements)
    * [Adding HTML content](#adding-html-content)
    * [Creating and pushing commits](#creating-and-pushing-commits)
    * [Creating pull requests](#creating-pull-requests)
    * [Merging pull requests](#merging-pull-requests)

# Setting up a development environment

You should have a local virtual machine to run tests in before pushing to GitHub and running tests in Travis CI. Ubuntu 18.04 Server is recommended for its ease of use, but any Linux operating system will work well. You may find it easier to do development on your host operating system and copy the files to the virtual machine when you want to run tests.

## Required software

- Docker
- Docker Compose
- Python 3
- Python 3 pip
- Python 3 pytest

## Initial virtual machine setup

1. Follow the [official Ubuntu Server installation guide](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-server#0)
1. Install required dependencies: `sudo apt update && sudo apt install docker-ce docker-compose python3  python3-pip python3-pytest`
1. Change the virtual machine network mode to bridged if desired (this will make it easier to SSH and copy files from your host operating system)
1. Shut down the virtual machine and take a snapshot for easily restoring to a clean state in the future

## Running local tests

1. Copy git repository to virtual machine if not already present. On linux, you can run the following command from the project directory: `rsync -avh . <user>@<ip_address>:<directory> --delete` (this will add and remove files on the virtual machine to exactly match your host machine's project directory).
1. On the virtual machine, enter the directory you copied the files to: `cd <directory>`
1. Start the project with Docker Compose: `docker-compose up -d` (this will run a daemon, if you want to see logs/errors, use `docker-compose up`)
1. Install the pytest testing dependencies: `pip3 install -r tests/requirements.txt`
1. Run the pytest tests: `pytest-3` (you should see all green text if they all passed)
1. Stop the project with Docker Compose `docker-compose down` (if you're not running as a daemon, use CTRL+C to stop Docker Compose)

At the end of your development session, or any time you're experiencing unexpected behavior, you may wish to restore to a clean snapshot of your virtual machine.

# Developing and pushing code

You can use any development setup you like to work as long as you adhere to the existing formatting of the project and its files. In the project's current stage, we are only working with static content, so you don't have to worry about setting up a development environment for a specific language.

## Updating Docker environment

Changes should be made to `docker-compose.yml`.

## Adding tests

Add new files to `tests/`. All test files must start with `test_` and end with `.py`. Any functions to be run as a test must start with `test_`. It's possible to have multiple tests within one file.

For more information, see the [pytest getting started guide](https://docs.pytest.org/en/latest/getting-started.html).

### Test requirements

Tests should cover all sections of code and functionality.

## Adding HTML content

All HTML content exists in `public/`. All HTML content is static and will be served directly by the web server using the structure it appears in within `public/`. In the future, when the website contains dynamic content in addition to static content, HTML files may be distributed between this folder and another `source/` folder. Currently, this is not a concern.

## Creating and pushing commits

1. Ensure Git is installed on your machine and set up correctly with your username and email. For help, see the [GitHub git setup guide](https://help.github.com/articles/set-up-git/).
1. Ensure you are on a branch for the user story you're working on. If you need to create a new branch, use: `git checkout -b <branch-name>`. Branch names should be all lowercase with dashes (`-`) separating words.
1. Add relevant modified files to your commit: `git add <file_1> <file_2> <file_n>` or `git add .` (all files in the current directory)
1. Create a commit with an appropriate message: `git commit -m <message>`. The message should use professional language and explain the changes in a concise manner (try not to use more than one sentence).
1. Push your commit to GitHub: `git push -u origin <branch-name>`. Make sure you use the same `<branch-name>` as the one you created earlier. If you add more commits in the future, you can simply do `git push`.
1. Navigate to the project's main GitHub page. You should see a banner from GitHub allowing you to create a pull request. See the next section for details on creating a pull request.

## Creating pull requests

1. Create an appropriate title and description for your pull request. The description should contain the user story (issue) that is being closed so that GitHub can automatically update the status. For example, you can say `Closes #1` to link the pull request to issue #1.
1. On the sidebar to the right, add the label `addition` if this is something new, or `bug` if this is a fix for something already in the code. Do not add a project or milestone, as progress is kept using user stories only.
1. If desired, you can add a specific person, or specific people, as reviewers.

## Merging pull requests

1. Once your pull request has been reviewed by at least one person, and all tests have passed on Travis CI, you must use GitHub's web interface to merge it. Use the shiny button to do so.
1. GitHub will present you with the option to delete the branch after merging. Do that.
1. On your local machine, switch back to the `master` branch: `git checkout master`
1. Update your `master` branch with the new changes GitHub merged: `git pull`
1. Delete your old development branch: `git branch -D <branch-name>` (this is the same `<branch-name>` as earlier and the same one GitHub just deleted on its side)