InstaWebhooks is a Python CLI powered by [Instaloader](https://instaloader.github.io/) which allows you to monitor any Instagram account for new posts and then send them to a [Discord webhook](https://discord.com/developers/docs/resources/webhook).

## Quickstart

With [Python](https://www.python.org/) installed, run the below to install InstaWebhooks and start it with default settings:

```console
$ pip3 install instawebhooks

$ instawebhooks raenlua https://discord.com/api/webhooks/123456789012345678/abcdefghijklmnopqrstuvwx
```

For more ways to install, see "[Installation](https://github.com/RyanLua/InstaWebhooks/wiki/Installation)."

## Usage

You can run the `--help` option with InstaWebhooks to see how to use it and all options available. 

```console
$ instawebhooks --help

usage: instawebhooks [-h] [-v] [-i REFRESH_INTERVAL] [-c MESSAGE_CONTENT] [-e] [--version] instagram_username discord_webhook_url

Monitor Instagram accounts for new posts and send them to a Discord webhook

positional arguments:
  instagram_username    the Instagram username to monitor for new posts
  discord_webhook_url   the Discord webhook URL to send new posts to

options:
  -h, --help            show this help message and exit
  -v, --verbose         increase output verbosity
  -i REFRESH_INTERVAL, --refresh-interval REFRESH_INTERVAL
                        time in seconds to wait before checking for new posts again
  -c MESSAGE_CONTENT, --message-content MESSAGE_CONTENT
                        the message content to send with the webhook
  -e, --no-embed        don't show the post embed and only send message content
  --version             show program's version number and exit

https://github.com/RaenLua/InstaWebhooks
```

For more detailed documentation and examples, see "[Usage](https://github.com/RyanLua/InstaWebhooks/wiki/Usage)."

## Help

If you need help with InstaWebhooks, [create a new discussion](https://docs.github.com/en/discussions/quickstart#creating-a-new-discussion) in the [Support category](https://github.com/RyanLua/InstaWebhooks/discussions/categories/support).

For bugs and feature requests, consider [creating an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue) instead.