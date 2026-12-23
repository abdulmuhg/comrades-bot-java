# Comrades Music Bot (Java)

A small Discord music bot written in Java with JDA and LavaPlayer. Members queue songs by name or URL, and the bot plays them in their voice channel.

> A small project from April 2025, kept for reference and no longer maintained. It needs one code change before it can log in; see [Status](#status).

![Java](https://img.shields.io/badge/Java-11+-ED8B00?logo=openjdk&logoColor=white)
![JDA](https://img.shields.io/badge/JDA-5.0%20beta-5865F2?logo=discord&logoColor=white)
![Status](https://img.shields.io/badge/status-not%20maintained-lightgrey)

## Commands

| Command | What it does |
| --- | --- |
| `!play <song or URL>` | Joins your voice channel and plays the track or playlist, or adds it to the queue. Plain text searches YouTube and takes the first result |
| `!skip` | Skips the current track |
| `!stop` | Stops playback, clears the queue and leaves the voice channel |
| `!queue` | Shows the current track and the next 10 in the queue, with who asked for each |
| `!help` | Shows the commands |

## How it's built

| Class | Role |
| --- | --- |
| `MusicBot` | Entry point: builds the JDA client with the message and voice intents |
| `CommandManager` | Parses `!` commands from chat |
| `PlayerManager`, `GuildMusicManager` | One LavaPlayer audio player per server |
| `TrackScheduler` | The queue: plays the next track when one ends |
| `AudioPlayerSendHandler` | Streams LavaPlayer audio frames to Discord |

Java · JDA 5 · LavaPlayer (fork) · SLF4J and Logback · Gradle with the Shadow plugin

## Running it

`MusicBot` currently passes an empty token to JDA, so load `bot.token` from `config.properties` there first. You also need Java 11+ and a bot token from the [Discord Developer Portal](https://discord.com/developers/applications) with the Message Content and Server Members intents turned on.

```bash
git clone https://github.com/abdulmuhg/comrades-bot-java.git
cd comrades-bot-java
cp config.properties.example config.properties   # put your token in it; it's gitignored
./gradlew shadowJar
java -jar build/libs/discord-music-bot.jar
```

Keep your token out of git: `config.properties` is in `.gitignore`, and only the placeholder `config.properties.example` is committed.

## Status

Built in April 2025 as a quick music-bot experiment and no longer maintained. For a fuller bot, see [comrades](https://github.com/abdulmuhg/comrades) (Kotlin, slash commands, moderation tools).

Known gaps if you pick it up:

- `MusicBot` doesn't read `config.properties` yet: the token loading was taken out, so the bot won't log in until it's added back.
- YouTube playback depends on the LavaPlayer fork keeping up with YouTube changes.
