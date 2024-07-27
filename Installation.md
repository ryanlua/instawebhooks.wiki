InstaWebhooks expects that you have [Python 3.8 or higher](https://www.python.org/downloads/) (and [pip](https://pypi.org/project/pip/) if you are using it to install) to be installed.

## Using pip (recommended)

The recommended way to install is using [pip](https://pypi.org/project/pip/). This allows for easy installation, upgrading, and installation.

To install:

```
pip3 install instawebhooks
```

To upgrade to it's latest release:

```
pip3 install --upgrade instawebhooks
```

## From development container

We fully support [development containers](https://containers.dev/) for easily getting started, whether you want to test out InstaWebhooks before installing it or if you want to contribute.

### GitHub Codespaces

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/RyanLua/InstaWebhooks?quickstart=1)

1. To get started, click the "Open in GitHub Codespaces" badge or the Code button, then click the Codespaces tab, and "Create codespace on main"
![Create codespace on main](https://github.com/user-attachments/assets/229f37b8-9650-4809-b79a-37a565f6c855)
2. You may be prompted to configure your codespace, you can leave it alone since the default configuration is adequate enough
3. Wait for the codespace to be created and fully loaded. InstaWebhooks will be installed automatically; you can run `instawebhooks --help` to check

For more information about creating a codespace, see "[Creating a codespace for a repository](https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository)."

### Visual Studio Code

[![Open in Dev Containers](https://img.shields.io/static/v1?label=Dev%20Containers&message=Open&color=blue&logo=visualstudiocode)](https://vscode.dev/redirect?url=vscode://ms-vscode-remote.remote-containers/cloneInVolume?url=https://github.com/RyanLua/InstaWebhooks)

1. Follow the [installation steps for Visual Studio Code Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers#_installation).
2. Click the "Open in Dev Containers" badge or locally clone this repository and click "Reopen in Container" from the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).
![Reopen in Container](https://github.com/user-attachments/assets/c1fb1ba6-a423-4e03-9d69-d7df6635583d)
3. Wait for the codespace to be created and fully loaded. InstaWebhooks will be installed automatically; you can run `instawebhooks --help` to check

For more information about dev containers in Visual Studio Code, see "[Developing inside a Container](https://code.visualstudio.com/docs/devcontainers/containers#_installation)".

## From source code

You can additionally install from source code. This allows you to modify the Python code yourself (i.e. change the embed looks or message contents).

1. [Clone the repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) onto your machine
    ```
    git clone https://github.com/RyanLua/InstaWebhooks.git
    ```
2. Navigate to the repository's directory
    ```
    cd InstaWebhooks
    ```
3. Install the required packages that InstaWebhooks uses:
    ```
    pip3 install -r requirements.txt
    ```
4. Now you are done. To run InstaWebhooks just call the file like you would with any other CLI
    ```
    python3 src/instawebhooks <INSTAGRAM_USERNAME> <DISCORD_WEBHOOK_URL>
    ```