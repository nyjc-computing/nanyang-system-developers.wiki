## Accessing repositories in a codespace

Codespace takes care of the configuration so that when the codespace is ready, you'll already see the repository files in the Explorer.

## Accessing repositories directly on local system

### Clone the repository onto your system

On Mac systems, you can clone the repository into a folder. This will create a copy of the repository files on your system. You will need to run `git pull` periodically to keep the branch up to date with GitHub.

1. Click **Source Control** in the left Activity Bar, then **Clone Repository**.
2. Click **Clone from GitHub**, or paste the repository URL.
3. You will be prompted for a folder location to clone the repository into. Note that a new folder will be created in this directory. The folder will be named after the repository.

Now you can click **Source Control > Open Folder** and select the newly cloned folder. From here, you have a few options:

### Method 1: Set up a virtual environment

See [Virtual Environments](https://nyjc-computing.github.io/nanyang-system-developers/electives/virtual-environments.html) for details.

You can run the following to enter a virtual environment with the dependencies installed:
```bash
poetry install
poetry shell
```

### Method 2: Access the folder in a dev container (not recommended on Windows systems)

If the repository has a dev container configuration file (usually in `.devcontainer/devcontainer.json`), a notification in the bottom right corner will ask you if you want to reopen the folder in a dev container. Click on it to open a new dev container, which will use the provided devcontainer config file.

**Note:** The above _will not work on Windows systems_, for historical reasons[^1]. Hence, local cloning is not recommended on Windows systems for working in dev containers.

[^1]: See [Newline [Wikipedia]](https://en.wikipedia.org/wiki/Newline) or google "CRLF" for details. **tl;dr**: Windows uses `CRLF` for linebreaks, while Mac, Linux, and most other operating systems use `LF` only. Since the repository was cloned on a Windows system, `git` automatically converts linebreaks to `CRLF`. However, since the dev container is running Linux (Windows dev containers are only supported with Windows Server), it treats the `CR` as not being part of the linebreak, which causes all kinds of problems with scripts and files.

## Accessing repositories stored in a dev container

If you just opened a newly created dev container, it will look quite empty, and the options for a remote host (your dev container is considered a remote host) look different compared to local host.

But the steps are largely the same: you'll clone the repository into the dev container (each dev container has its own storage space, called a volume), and then open it.

### Cloning repositories in a dev container

1. Click **Source Control > Clone Repository**.
2. Paste the repository URL or select it under Clone from GitHub.
3. When asked to choose a folder to clone, you are likely to see `/home/vscode/` as the starting directory. **Do not use this directory.**. Dev containers typically set up a separate workspace volume for your repository files; change the directory to `/workspaces/`. (You should see the option get autoselected as you type.)
4. Click **Select as Repository Destination**. When the repository is cloned and ready, VSCode will prompt you to open the cloned repository. Click **Open** and it will bring you to the Explorer tab, inside the repository folder.

To exit the repository view, click **File > Close Folder**.

### Opening a previously cloned repository in a dev container

1. Click **Source Control > Open Folder**.
2. Change the directory to `/workspaces/`. You will see subfolders appear, each one (likely) representing a repository you have cloned before. Select them, or type the full path manually.
3. Click OK.
