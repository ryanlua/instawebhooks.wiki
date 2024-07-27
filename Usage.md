Usage is simple once you have everything installed, just run the script with the Instagram username you want to monitor and the Discord webhook URL you want to send new posts to.

```console
$ instawebhooks
usage: instawebhooks [-h] [-v] [-i REFRESH_INTERVAL] [-c MESSAGE_CONTENT] [-e] [--version] instagram_username discord_webhook_url
```

# Positional Arguments

## `INSTAGRAM_USERNAME`

The Instagram username to monitor for new posts.

Usernames must follow the Instagram username format:

* Starts with a letter or underscore.
* Does not contain consecutive periods.
* Is between 2 and 30 characters long.
* Ends with an alphanumeric character or underscore.

### Example values

* `instagram`
* `instagram.official`
* `instagram_official`

## `DISCORD_WEBHOOK_URL`

The Discord webhook URL to send new posts to.

URLs must follow the Discord webhook URL format:

* `https://discord.com/api/webhooks/{webhook_id}/{webhook_token}`
* `https://discordapp.com/api/webhooks/{webhook_id}/{webhook_token}`

### Example values

* `https://discord.com/api/webhooks/123456789012345678/abcdefghijklmnopqrstuvwx`
* `https://discordapp.com/api/webhooks/123456789012345678/abcdefghijklmnopqrstuvwx`

# Optional Arguments

## `-h, --help`

Show this help message and exit.

### Example

```console
$ instawebhooks -h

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

## `-v, --verbose`

Enable verbose logging.

Changes the logging level to debug, showing the following logs in addition to the default info logs:

* When a check for new posts is started.
* If a new post is found or not.
* When a post is sent to Discord.

### Example

```console
$ instawebhooks INSTAGRAM_USERNAME DISCORD_WEBHOOK_URL -v

Verbose output enabled.
```

## `-i REFRESH_INTERVAL, --refresh-interval REFRESH_INTERVAL`

The refresh interval to check for new posts in seconds (default: 3600).

### Example

This will check for new posts every 30 minutes (1800 seconds).

```console
$ instawebhooks INSTAGRAM_USERNAME DISCORD_WEBHOOK_URL -i 1800
```

## `-c MESSAGE_CONTENT, --message-content MESSAGE_CONTENT`

The message content to send to Discord (default: "").

Accepts placeholders for the post information:

* `{post_url}` - The URL to the post on Instagram
    * `https://www.instagram.com/C8wRGmyR-6N`
* `{owner_url}` - The URL to the owner's profile on Instagram
    * `https://www.instagram.com/raenlua`
* `{owner_name}` - The owner's full name
    * `Ryan Luu`
* `{owner_username}` - The owner's username
    * `raenlua`
* `{post_caption}` - The post's caption
    * `This is a post caption.`
* `{post_shortcode}` - The post's shortcode
    * `C8wRGmyR-6N`
* `{post_image_url}` - The post's image URL
    * `https://www.instagram.com/p/C8wRGmyR-6N/media`

### Example

This will send a message to Discord with the post URL and the owner's name along with the post embed.

```console
$ instawebhooks instagram discord_webhook_url -c "New post from {owner_name}: {post_url}"
```

## `-e, --no-embed`

Don't show the post embed and only send message content

A message content must be provided when using this option. Empty messages cannot be sent.

### Example

This will send a message to Discord with the post URL and the owner's name without the post embed.

```console
$ instawebhooks instagram discord_webhook_url -e -c "New post from {owner_name}: {post_url}"
```