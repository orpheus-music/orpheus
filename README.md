<p align="center">
  <img src="images/banner.png" alt="Orpheus, a music bot for Discord" width="100%">
</p>

# Orpheus, a music bot for Discord

Paste a link or type a song name, and Orpheus joins your voice channel and plays it. Music is free to play.

[Add Orpheus](https://orpheusbot.app/invite) · [Website](https://orpheusbot.app) · [Docs](https://orpheusbot.app/docs) · [Status](https://orpheusbot.app/status) · [Support server](https://orpheusbot.app/discord/github)

## Play your first song

1. [Add Orpheus](https://orpheusbot.app/invite) to your server. You need Manage Server there, which Discord asks for with any bot.
2. Join a voice channel.
3. Open the [dashboard](https://orpheusbot.app/dashboard), choose your server and search for a song. Or type `/play` in Discord.

<img src="images/dashboard.png" alt="The Orpheus dashboard: the song that's playing, the queue and the lyrics" width="100%">

## What it plays

| Kind | Which ones |
|---|---|
| Links it plays | SoundCloud, Bandcamp, Vimeo and Audius |
| Links it reads, then plays a matching copy of the song | Spotify, Deezer, Apple Music, Amazon Music, Audiomack, Shazam, JioSaavn and Last.fm |
| Also plays | Internet radio streams and direct links to audio files |
| Stations | 131, by mood, genre, scene, decade and country chart |

## What every server gets

| Feature | How it works |
|---|---|
| 24/7 | Turn it on and Orpheus stays in the voice channel when everyone leaves |
| Playlists | 50 per person, 500 songs in each. Import from a link, export as CSV, text or M3U |
| Queue | Up to 5,000 songs |
| Filters | Bass boost, Nightcore, Vaporwave, 8D, Karaoke, Treble and Soft |
| Volume | 0 to 200 |
| Lyrics | In Discord and on the dashboard, where they follow the song |
| Autoplay | Picks more songs when the queue ends |
| Server charts | The week's top songs, and a card that sums up the month |

<img src="images/playlists.png" alt="Importing a playlist from a link, and exporting one as CSV, text or M3U" width="100%">

## Commands

A few to start with. [All 57 commands](COMMANDS.md).

| Command | What it does |
|---|---|
| `/play` | Plays a song. Type its name or paste a link. |
| `/skip` | Goes to the next song. |
| `/pause` | Pauses the music. |
| `/queue view` | Shows the songs that come next. |
| `/radio station` | Starts a station that keeps going. Leave it empty to see them all. |
| `/playlist import` | Copies a playlist from a link, such as Spotify. |
| `/lyrics` | Shows the words of the song. Only you see them. |
| `/filter` | Changes the sound: bass boost, nightcore, 8D and more. |
| `/admin 247` | Keeps Orpheus in the channel all day and night. |
| `/admin setup` | Opens the main settings in one place. |

## Permissions

Orpheus never asks for Administrator or Manage Messages. This is everything it asks for:

| Permission | What it's for |
|---|---|
| View Channels, Send Messages, Embed Links | Posting the player card and replying to commands |
| Read Message History | Keeping the player card at the bottom of the chat |
| Connect, Speak, Use Voice Activity | Joining your voice channel and playing |
| Set Voice Channel Status | Showing the song under the voice channel's name |
| Attach Files | Images on the player card, such as the progress bar |
| Use External Emojis | The icons on the player card's buttons |
| Send Messages in Threads | Using commands in threads |
| Create Events | Publishing a server event |
| Manage Webhooks | Only if you turn on update announcements in `/admin setup` |

## Something wrong?

Ask in the [support server](https://orpheusbot.app/discord/github) or write to support@orpheusbot.app. [Troubleshooting](https://orpheusbot.app/docs/troubleshooting) covers the usual causes, and the [status page](https://orpheusbot.app/status) says if something is down.

## About this repository

The bot's code is private. This repository has its [commands](COMMANDS.md) and its [changelog](CHANGELOG.md). [open-data](https://github.com/orpheus-music/open-data) has the command list and a comparison of ten Discord music bots as files you can reuse.

Orpheus Music is built by Glex. It isn't connected to other bots or projects called Orpheus.
