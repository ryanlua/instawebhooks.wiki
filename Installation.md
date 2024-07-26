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

## From [development container](https://containers.dev/)

