# Rob Run Helper: your data

[Français](fr.md) · [Terms of use](terms-en.md)

Rob Run Helper is a free Discord bot for ROB RUN players. It is unofficial and not affiliated with Discord or the makers of the game.

*Last updated: January 2, 2027.*

## What the bot keeps

- **Your Discord ID**, to find what you saved.
- **Your timers**: the type, the duration and the name you give them.
- **"My base"**: your production equipment.
- **"Work out my sentence" and "Larry's plans"**: what you enter there.
- **Each server's settings**: language, chosen channels and roles.
- **Roles given automatically, if the server uses them**: your ID and the role, so you don't get it again if you remove it. The bot then asks Discord for the list of members and their roles, without saving it.

The bot does not read channel messages. It holds the latest lines of its own log in memory, without saving them: if anyone other than the server owner deletes one, the bot puts it back. Screenshots sent with "Read my stash" are read and then forgotten, never saved.

## Who can see it

- The bot's replies to you are visible only to you.
- If a server has chosen a channel for the bot's log, its staff can see who installs a feature, takes or returns a role, starts or stops a timer, and has a stash read. The name you give a timer is never written there.
- If your direct messages are closed, a reminder may be posted in the server's reminder channel, where others may see it.
- "Report a mistake" sends your text to the bot owner, without your name.
- The bot owner can access the database for maintenance and troubleshooting. They also see which servers use the bot, and the name of whoever changes their settings.

Nothing is sold and nothing is used for advertising.

## How long

| Data | Kept for |
| --- | --- |
| Finished timers | 7 days |
| "Work out my sentence" and "Larry's plans" | 14 days without opening them |
| "My base" | 90 days without using it |
| A server's settings | 30 days after the bot leaves |
| Roles given automatically | Until you leave the server |
| Backups | The last 30, one per day |
| Log messages | Until server staff delete them |

## Deleting your data

"My base" and "Work out my sentence" have a "Reset" button, and timers can be stopped in "My timers". For anything else, or a question, use the [Issues](https://github.com/TraffyOFF/RobRunHelper-privacy/issues) tab of this page. It is public: do not post anything personal there.

## Other services

- **Discord**: the bot runs on it, under [its own policy](https://discord.com/privacy).
- **MetaForge, Steam and DeepL**: used for game information and its translation. No player data is sent to them.
