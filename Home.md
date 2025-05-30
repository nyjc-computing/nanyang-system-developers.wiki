Welcome to the nanyang-system-developers wiki!

This page differs from the [main page](https://nyjc-computing.github.io/nanyang-system-developers/) in that:

- the main page contains training material you will need while working on NYSD projects, while ...
- this wiki contains information you need to set up your working environment, understand our work processes, ...

# Getting Started

## Setting up your work environment

Chances are, most of you will be doing your work on your PLD or laptop. Your environment setup matters because:

- you might need multiple dependencies, sometimes with conflicting versions. Some projects may need you to install `psycopg2` or `pymongo`, others may require different versions of those, or a different set of dependencies. You don't necessarily want to install all of those directly into your system and clutter things up.
- you might need to work with different versions of Python. At NYSD, we standardise on Python 3.11. If you are a Computing student, you might have installed Python 3.7 (a no longer supported version). If you are working on your own projects, or other projects, you might be using the newest version, Python 3.14 and above. How do you make sure you are running each script with the correct version?

These are not new problems; developers have already developed solutions to these issues. For dependency management, we use dependency files and [virtual environments](https://nyjc-computing.github.io/nanyang-system-developers/electives/virtual-environments.html). For managing Python versions and other non-Python packages, we use [dev containers](https://nyjc-computing.github.io/nanyang-system-developers/electives/containers-deployments.html). Read the training materials to understand how they work; this guide is solely focused on how to set things up.

### PLD/low-end laptop

If your laptop doesn't have high specs and not very much storage, you might want to use Github Codespaces. These are cloud-hosted devcontainers, running on Github's servers, which you can connect to through VSCode or your web browser. The code and packages are hosted by Codespaces and do not take up space on your laptop.

#### Create/connect to a codespace through a web browser

You can see a list of your running codespaces at https://github.com/codespaces (found in the left hamburger menu icon).

**Note:** You get 120 Codespace-hours per month if you are a Github Education-verified user. Note that unused codespaces and the storage they take up add towards this quota. See your [Billing > Usage](https://github.com/settings/billing/usage) page for details of how your Codespaces are being billed. (Github gives you a discount as a verified user so you are not billed; nonetheless check that your budget is set to 0 to ensure they do not bill you.)

In the repository page (e.g. https://github.com/nyjc-computing/campus), click on the green icon **Code > Codespaces** dropdown, where you will see a button to create a new codespace, or connect to an existing one. If you already have one running, connecting to it will let you resume where you last left off. Try not to leave work hanging so you are able to delete codespaces when necessary; note that codespaces are also auto-deleted after a period of disuse.

#### Create/connect to a codespace through VSCode

In VSCode, the main entrypoint for container access is through the blue button in the bottom left (looks like "><"). You will first need to install the following extensions:

- GitHub Codespaces (publisher: github.com)

When you click the bottom left button (called the Remote Window button), there are two options under Codespaces:

- Connect to Codespace...
- Create New Codespace...

VSCode will prompt you to sign in to GitHub to let it access your codespaces. You can now use this option to connect to existing codespaces or create new ones.

When you are done with the codespace, remember to close the connect using **File > Close Remote Connection** so it doesn't keep running.

### Desktop/high-end laptop

You can still use Codespaces on a higher-end system if you choose. If you find that you are reaching/exceeding the quota for Codespaces, you have one more option: running the dev container directly on your laptop instead of in Codespaces.

### Install requirements: Docker Desktop and WSL2

To do so, you will need to install [Docker Desktop](https://www.docker.com/). On Windows, this will also [install WSL2](https://www.freecodecamp.org/news/how-to-install-wsl2-windows-subsystem-for-linux-2-on-windows-10/), which is a virtualisation feature that lets Windows systems run binary executables compiled for Linux.

Recommended system requirements:
- 4-core CPU (or higher), Intel Core CPU or equivalent
- 8GB RAM or more
- 512GB solid state disk

Docker Desktop will need to be running for you to create, run, and connect to dev containers. You can keep it running in the background.

##### Creating a dev container

To manage dev containers through VSCode, install the following extensions:

- Container Tools (publisher: microsoft.com)
- Dev Containers (publisher: microsoft.com)

1. To create a new dev container, click **Remote Window > New Dev Container**. For Python 3, I recommend "Python 3" by Github devcontainers.
2. Click Additional Options, select **3.11-bookworm** (for Windows/Linux systems), or **3.11-bullseye** (for Macbook on M-series CPU). This will install Python 3.11 for the dev container.
3. Under Select Features, search for and enable the following:
   - Poetry (via pipx), in devcontainers-extra

   Click OK.
4. If prompted, trust the Github owner/organizations. Since anybody with an account can publish features or container images, be careful with what you install. Generally, container images and features published by Microsoft and Github are safe to use.
5. If prompted to include optional files/directories, do not select any. Click OK.

Docker will now build your dev container, and you can click the bottom-right notification to see its progress. It will download ("pull") the container image from Github, run the commands to install the requested features, and prepare it for use.

When ready, you will see the Remote Window button expand to include the text "Dev Container: Python 3 @ desktop-linux" (or a similar descriptor). Congratulations, you are now running in a dev container!

to close the container, click **Remote Window > Close Remote Connection** or **File > Close Remote Connection**.

##### Connecting to a dev container

After you have created a dev container, it is saved on your laptop, and VSCode can connect to it again (if Docker Desktop is running in the background).

1. Click **Remote Window > Attach to Running Container...**.
2. Select the container you created previously.
3. The container will open in a new VSCode window. If the container is not running, you may be prompted to start it.

##### Accessing repositories in a dev container

Codespaces automates a lot of the process for you, which is how you can open a Codespace and immediately see the repository files.

With a dev container, you'll need to do some of the work.

