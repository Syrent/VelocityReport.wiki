# Discord webhook
If you don't know what a Discord webhook is you can read [Intro to Webhooks](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) article on the Discord website.   
If you don't know how to create a webhook you can read [Discord webhook](https://gist.github.com/jagrosh/5b1761213e33fc5b54ec7f6379034a22) tutorial by jagrosh.

## Configuration
1. Put your webhook URL in `discord.webhook_url`.
2. Change embed values as you like.
3. Set `discord.enabled` to `true`
4. Discord webhook is ready!

`settigs.yml` discord section:
```yml
discord:
    enabled: false
    webhook_url: ""
    embed:
        color: "#ff0000"
        author: "Report System"
        author_icon_url: "https://i.imgur.com/8ZQ9Z0I.png"
        author_url: "https://i.imgur.com/8ZQ9Z0I.png"
        title: "New Report"
        title_url: "https://i.imgur.com/8ZQ9Z0I.png"
        description: "**$reporter** reported **$reported** for **$reason** *($server)*"
        image_url: "http://cravatar.eu/avatar/%name%/64.png"
        thumbnail_url: "http://cravatar.eu/avatar/%name%/64.png"
        footer: "Report System"
        footer_icon_url: "https://i.imgur.com/8ZQ9Z0I.png"
```