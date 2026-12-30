# Changelog

What changed in Orpheus, newest first. Also at [orpheusbot.app/changelog](https://orpheusbot.app/changelog). Older entries use the command names of the time.

## Catching up: what changed since October

29 December 2026

We shipped a lot this autumn and didn't write all of it up. These are the changes you may have missed.

**New**

- **A redesigned dashboard.** Your [dashboard](https://orpheusbot.app/dashboard) has a new look on every page, on computers and phones: the player, playlists, radio, stats, settings and your own music.
- **Play next.** Put a song or a whole playlist right after the current one, from the [dashboard](https://orpheusbot.app/dashboard) or with the `next` option in `/play`.
- **What's playing in your servers.** The first page of the [dashboard](https://orpheusbot.app/dashboard) shows the song playing in your servers, before you open one.
- **The player in a voice channel's chat.** Put the player card in a voice channel's own chat, from the [dashboard](https://orpheusbot.app/dashboard) or with `/admin channel`.
- **A message when Orpheus is muted.** If it's server-muted or not allowed to speak, it pauses, says why, and carries on once you can hear it.
- **Communities on the home page.** orpheusbot.app now shows some of the communities that use Orpheus.

**Improved**

- **When you can't hear the music.** Orpheus notices when its sound isn't reaching you. It rejoins, loads the song again and tries another audio server before it asks for your help.
- **24/7 channels after an update.** They get Orpheus back within minutes. Join one that's still waiting and it moves to the front.
- **Playing a song after an update.** Bringing channels back now leaves room for your `/play`.
- **Shorter gaps between songs.** The next song is ready ahead of time more often, and autoplay picks its next one before the last one ends.
- **Songs that stop partway.** If a song drops in the middle, Orpheus loads it again and carries on from the same point.
- **Faster stations.** A station starts as soon as its first song is found, and the queue fills in behind it.
- **Busy moments.** When too many songs are being looked up at once, Orpheus waits a little and tries yours again.
- **Songs with a guest artist.** Orpheus is better at finding the right song when the title names a featured artist.
- **Importing a playlist twice.** If you already have one with that name, you choose: replace it, add to it or use a new name.
- **Paused, and why.** When everyone leaves a 24/7 channel, the player says it's paused because nobody's listening.
- **Stop asks first.** Stop clears the queue for everyone, so the dashboard's Stop button needs a second tap.
- **Signing in.** The sign-in page shows exactly what Discord shares with Orpheus.

**Fixed**

- **Playing, but silent.** Orpheus could look like it was playing while nobody heard a thing. We found a cause and fixed it.
- **Lost voice connections.** Some dropped connections were never picked up again. Orpheus now rejoins by itself.
- **The wrong artist.** A song that couldn't be played could be replaced by one with the same title from somebody else.
- **A finished song starting over.** This happened when the next song in the queue couldn't be found.
- **Repeats.** After a restart, a radio song could come up twice, and one play could be listed twice in Recently played.
- **Paused music starting by itself.** It now stays paused when Orpheus moves it to another audio server.
- **Music cut off as it started.** This could happen after a moderator had removed Orpheus from a channel.
- **Stations in a quiet 24/7 channel.** `/radio station` could answer "Nothing is playing right now" and start nothing.
- **Player cards jumping around.** In an empty 24/7 channel, the card could be deleted and posted again while people were chatting.
- **Links that don't work.** A slow link or a playlist Orpheus can't read now gets a clear answer.
- **Searching live radio.** `/radio live` could fail when the station directory it uses was down.

## A welcome guide and volume buttons

26 December 2026 · version 1.5.10

New servers now get shown around. Everyone else gets fewer moments where the music just stops.

**New**

- **Welcome guide.** Add Orpheus and its first message walks you through getting started, one step at a time, with a button for each step. You don't need to know a single command to get music going.
- **Volume buttons.** Type `/volume` with nothing after it to see the current level, then turn it up or down with the buttons. No more guessing a number.

**Improved**

- **24/7 when the queue runs out.** With 24/7 on and nothing left to play, Orpheus tells you it's still in the channel and offers a few stations to start with one tap, instead of sitting there in silence.
- **Lyrics.** `/lyrics` now uses one open lyrics library for every song, so the same song gets the same words each time.

**Fixed**

- **Orpheus left after a few songs wouldn't play.** If several songs in a row failed, Orpheus left your voice channel. Now it stays and moves on to the next song by itself.
- **“Couldn't play this song” on busy evenings.** Some songs that exist were turned away at the busiest times of day. Orpheus now tries other ways to reach a song before it gives up.
- **Server commands outside a server.** Using a server command outside a server showed an error. Now you get a button to add Orpheus to a server instead, and command menus only show options that work where you are.
- **Fancy-font names on cards.** Server and song names written in styled letters, like 𝓂𝒾𝒹𝓃𝒾𝑔𝒽𝓉, showed up wrong on now-playing cards. Every card has been redrawn and they show properly now.

## Fewer Silent Songs

10 November 2026 · version 1.5.1

**Improved**

- **Fewer songs that won't play.** Some songs were skipped as unavailable when they could have played. Orpheus now gives them another try first.
- **Shorter silences.** When a song has trouble streaming, the gap before it carries on is about half as long.
- **Performance and bug fixes.** Plus smaller fixes and speed improvements behind the scenes.

## Updates You Barely Notice

8 November 2026 · version 1.5.0

Orpheus 1.5.0 is mostly about steadiness: updates are gentler on playback, more requests start successfully, and server owners have a new way to help people find their server.

**New**

- **Show off your server.** Server owners can now list their server on orpheusbot.app/servers with `/admin showcase`, which shows the card before it goes up, with or without a Join button. Orpheus looks at each listing before it shows, and owners can take it off whenever they like.
- **A new look.** A sharper Orpheus logo, and a refreshed website with new Features, Docs and Dashboard pages.

**Improved**

- **How Orpheus updates.** Updates used to knock Orpheus out of your voice channel. Now most updates go by without you noticing, and the most you should hear is a second or two of silence.
- **Commands during an update.** Commands keep working while Orpheus updates, and `/play` no longer gets lost when it's slow to answer.
- **Back in your channel sooner.** After an update, 24/7 channels are playing again sooner.
- **Fewer songs that fail to start.** More songs start on the first try.
- **Spotify links.** Spotify songs and playlists load more reliably.
- **Removed by a moderator.** If a moderator disconnects Orpheus, it stays disconnected instead of joining again automatically.
- **Player card in the right channel.** The player card no longer turns up in the wrong channel when Orpheus can't post in yours.
- **A tidier command list.** The command list only shows commands you can use.
- **Status page.** The status page is clearer, and older incidents have their own page.
- **Better guides.** New and clearer guides for linking your accounts, setting Orpheus up, and using Apple Music.
- **Privacy and Terms.** The Privacy Policy and Terms now explain more clearly what Orpheus stores and why.
- **Performance and bug fixes.** Plus smaller fixes and speed improvements behind the scenes.

**Fixed**

- **24/7 channels that went quiet.** Fixed a rare issue where a 24/7 channel could appear to be playing after an update while remaining silent.
- **Your place in a kept queue.** A saved queue now picks up where the song stopped instead of starting it over.
- **Live streams.** Pasted live streams now play reliably.
- **/leave on an idle seat.** `/leave` now works when a 24/7 channel is idle.

## Your Music, Right Where You Left It

24 October 2026 · version 1.4.6

Orpheus 1.4.6 makes 24/7 channels hold on to your music through updates and restarts, helps more songs start on the first try, and keeps the player tidy.

**Improved**

- **More songs start first time.** If a song fails to start, Orpheus now tries it again on its own before moving on, so fewer songs get skipped.
- **Smoother on busy days.** Orpheus now spreads music evenly across its audio servers, keeping playback steady when things are busy.

**Fixed**

- **24/7 keeps your music through updates.** When Orpheus updates or reconnects, 24/7 channels now keep their queue, the song that was playing or paused (at the same point in the song), the player card and the channel status. Commands keep working straight away.
- **No more duplicate queues.** Restarts no longer add the same songs to your queue twice.
- **Announce new songs, switched off.** With "Announce new songs" turned off, Orpheus now updates one player card instead of posting a new one for each song.

## Music That Keeps Going

21 October 2026 · version 1.4.5

Orpheus 1.4.5 makes your listening experience more reliable, helping your music keep playing when something goes wrong and making 24/7 voice channels more dependable.

**Improved**

- **Music keeps playing through interruptions.** If an audio server stops working, Orpheus automatically switches your music to another server, helping playback resume without manual intervention.
- **Clearer service status.** The status page now gives you a better picture of how an audio server issue affects music playback.

**Fixed**

- **Voice connections recover automatically.** If Orpheus loses its connection to your voice channel, it will attempt to reconnect and resume playback. For 24/7 servers, it also keeps its place in the channel.
- **Duplicate playback.** Playing a song while another request is being processed will no longer cause the same song to start twice or disrupt the queue.

## A Better 24/7 Experience

18 October 2026 · version 1.4.4

Orpheus 1.4.4 brings improvements to 24/7 voice channels, gives you more control over playback, and makes more SoundCloud songs available to play.

**New**

- **`/leave`.** Use `/leave` to disconnect Orpheus from your voice channel whenever you need to.

**Improved**

- **Stop keeps Orpheus in your channel.** When 24/7 is enabled, using `/stop` stops playback and clears the queue without disconnecting Orpheus. It stays in the channel, ready for your next song.
- **SoundCloud playback.** More SoundCloud songs can now play successfully, and SoundCloud links are better supported in `/play` suggestions.
- **Smoother updates.** Updates now cause fewer interruptions to your music, helping playback resume with less downtime.

**Fixed**

- **24/7 channel recovery.** Orpheus now reliably returns to your configured 24/7 channels after updates and restarts.
- **SoundCloud search reliability.** Unavailable songs are handled more gracefully, so a single song that cannot play is less likely to interrupt the rest of your search or queue.

## Fewer songs that fail, and music that stays paused when nobody is listening

7 October 2026 · version 1.4.1

Orpheus 1.4.1 fixes what members ran into after 1.4.0. Fewer songs fail to start or play a different version, 24/7 rooms stay paused when they are empty, and Spotify playlists and live radio work properly again.

**New**

- **Radio suggestions that play.** Leave the search box empty in `/radio live` and Orpheus suggests popular stations. Every suggestion is checked to make sure it is actually playing, and stations that stop working drop out of the list.
- **Maintenance countdown on the player.** Before planned maintenance, the player shows a small line with a countdown and when music should be back.

**Improved**

- **Smoother updates.** When Orpheus restarts for an update, songs come back steadily instead of all at once, so fewer of them fail on the way back.
- **A clearer status page.** The status page now separates songs that failed from songs that played a different version, follows the last few minutes rather than the last hour, and keeps its history back to 12 September.

**Fixed**

- **Fewer songs that fail to start.** Far fewer songs fail to start or fall back to a different version.
- **Empty 24/7 rooms stay paused.** After an update or restart, a 24/7 channel with nobody in it stays paused instead of playing to an empty room. Music carries on when someone comes back and uses `/resume`.
- **Find my Spotify playlists.** The dashboard can find your Spotify playlists again, and Spotify links start faster.
- **Lyrics on every server.** Lyrics for Spotify songs load on every server again.

## More room to play, songs that start, and links from more places

6 October 2026 · version 1.4.0

Orpheus 1.4.0 makes playback more reliable and gives you more ways to find and listen to music. Songs start faster, queues recover more reliably, and more music services are supported. Autoplay and radio are working again, while the command system and dashboard have been simplified. Discord can take up to an hour to show the new commands.

**New**

- **Links from more music services.** You can now paste links from Apple Music, Amazon Music, Deezer, Audius and more into `/play`. Bandcamp, Audiomack, Shazam, JioSaavn, Genius and Last.fm links are also supported, including compatible short links. Orpheus reads the song information from the link and finds the matching song to play.
- **Vote-skip.** Servers can now enable vote-skip from `/admin setup` or the dashboard. Choose what percentage of the people in the voice channel need to vote before the current song is skipped. Members with Manage Server, DJs and the person who queued the song can still skip without a vote.
- **Server charts.** `/server charts` shows the most-played songs in your server each week. You can also have the previous week's chart posted automatically to a channel every Monday.
- **Server Rewind.** `/server rewind` gives your server a monthly look at its listening habits, including songs played, hours listened and its top artist. Rewind is available to every server.
- **Personalised suggestions.** Leave the song field empty when using `/play` and Orpheus can suggest music based on your listening history. Suggestions include recently played songs, favourites, frequently played artists and popular music from your server.
- **Live radio.** `/radio live` lets you search and play internet radio stations by name, genre, country or language.
- **Taste Match.** `/me taste` lets you compare your music taste with another user. Both users need to enable Taste Match in their privacy settings first.
- **Playlist syncing.** Spotify playlists imported into Orpheus can now be synced with their current contents. The dashboard can also find your public Spotify playlists and import them for you. Long playlists are now handled more reliably as well.
- **Playlist export.** `/playlist export` can export a playlist as a list of Spotify links.

**Improved**

- **More reliable playback.** Songs are now more likely to start successfully. Orpheus is also better at avoiding preview-only songs and finding a full version when one is available.
- **Faster song starts.** Recently played songs can now start faster, while new searches have been streamlined to reduce unnecessary lookups.
- **Better song matching.** Orpheus is now more careful when matching a song by name. Different versions such as club mixes, extended mixes and edits are less likely to be returned when you asked for the original song. Titles written in different alphabets are also matched more accurately.
- **Autoplay and radio.** Autoplay and several radio stations are working again.
- **More reliable queues.** Queues are now restored more reliably after restarts and connection problems. Queue loops are also preserved, and a queue can be recovered with `/resume` when playback cannot immediately continue.
- **Better playback status.** Orpheus now reports a song as playing once playback has actually started. This also reduces duplicate and misleading status messages when songs are queued or replaced.
- **Improved 8D.** The 8D effect now includes a subtle room effect to make the sound feel more natural.
- **Dashboard.** The dashboard has been made faster and more responsive. The player can now seek through songs, reorder the queue and apply effects. Search results also include recently played and liked songs.
- **Privacy.** `/me privacy` and the dashboard now give you more control over how your listening activity appears. Ghost Mode can hide your name from charts and rankings while your plays continue to count.
- **Status.** The status page now shows the health of music playback, commands and the dashboard, along with historical information from the previous 90 days. The same information is available in `#status` in the Orpheus Discord.

**Changed**

- **A simpler command system.** Orpheus now has fewer commands, with related features grouped together. Server settings are available under `/admin`, queue controls under `/queue`, radio features under `/radio`, and personal settings under `/me`. `/help` has also been redesigned to make commands easier to find, with categories and links to the relevant guides.
- **`/play` and `/resume`.** `/play` now requires a song or link. If you want to continue an existing queue, use `/resume`.
- **Now-playing text.** The song title shown under the voice channel can now be disabled from `/admin setup` or the dashboard. Titles containing explicit or inappropriate terms are also replaced with a generic now-playing message.
- **Lyrics.** Lyrics are now provided through LRCLIB and credited directly in the lyrics panel.

**Fixed**

- Songs that previously stopped after a short preview can now fall back to a full version when available.
- Some songs that failed to play now get a second try.
- Songs recovering after a restart no longer appear as "Unknown title".
- Skipped songs no longer incorrectly trigger playback failure messages.
- "Queue finished" no longer appears while Orpheus is still finding a replacement for a failed song.
- Pasted links in `/play` are handled more reliably.
- Long Amazon Music links now appear correctly in the `/play` menu.
- Orpheus now refuses voice channels it cannot access instead of waiting for the connection to fail.
- Queue and player state are handled more reliably during restarts and reconnects.

## Fewer songs that won't start

25 September 2026 · version 1.3.6

**Fixed**

- Songs sometimes failed to start.

## Now playing, where everyone can see it

23 September 2026 · version 1.3.5

**New**

- The song playing now shows under the voice channel's name, so everyone in the server can see what's on. Servers that added Orpheus earlier may need to allow the Set Voice Channel Status permission.

**Improved**

- Search and radio keep working when something goes wrong, and tell you what happened.

## Quieter when a channel is closed

23 September 2026 · version 1.3.4

**Improved**

- Orpheus no longer keeps trying to post in a channel it isn't allowed to use. Music still plays, without the player card.

## SoundCloud songs that start

23 September 2026 · version 1.3.3

**Improved**

- Some SoundCloud songs can't be played directly, so Orpheus plays the same song and tells you.

**Fixed**

- Some SoundCloud songs never started.

## Steadier updates

23 September 2026 · version 1.3.2

**Improved**

- Music now comes back faster after an update.

## Fewer interruptions when Orpheus updates

22 September 2026 · version 1.3.1

**New**

- During maintenance, Orpheus now says so in your music channel, and removes the message once the music is back.

**Improved**

- Shorter pauses between songs on radio stations.

**Fixed**

- Orpheus sometimes left a voice call during an update. It now stays in the channel and carries on where it left off.

## A heads-up before updates, and a better start

22 September 2026 · version 1.3.0

**New**

- When you add Orpheus to a server, it posts a short message on how to get started.
- Before a planned update, servers with music playing get a heads-up an hour ahead. Upcoming maintenance also shows on the status page and in #status in the Orpheus Discord.
- Orpheus has its own Discord server, with a lofi station that plays around the clock, live status, and every update as it goes out.

**Improved**

- After an update, music comes back sooner, and Orpheus no longer tries to rejoin a channel it isn't allowed into.

**Changed**

- Apple Music links aren't supported, and Orpheus now says so.

**Fixed**

- `/admin stay` now brings Orpheus into your voice channel. Before, it only changed the setting, so it looked like nothing had happened.
- Some songs failed to play.
- Orpheus repeatedly leaving and rejoining a voice channel it couldn't play in.

## Smoother playback

18 September 2026

**New**

- Music now pauses when the last person leaves the voice channel, and starts again the moment someone comes back. With 24/7 on, Orpheus keeps its place in the queue.

**Fixed**

- Songs sometimes played with no sound.
- Short gaps in playback.

## A radio menu, and stations for moods, scenes, decades and country charts

17 September 2026

**New**

- `/radio station` on its own opens a menu only you can see. Pick a kind of station, then a station, with Next and Previous for the longer lists.
- More stations to pick from: moods like Focus and Late night, scenes like Phonk, Drill and Amapiano, every decade from the 60s to the 2020s, and Deezer's top 100 worldwide or for one of 24 countries.
- "From what's playing" builds a station around the artist of the song on now.

**Improved**

- The station box of `/radio station` suggests stations as you type, so "dnb" finds Drum and bass. Anything else you type still works.
- The dashboard's Radio page lists every station by kind, with a box to search them all.
- Autoplay follows what people asked for most recently.

**Changed**

- Orpheus's status in Discord points to `/play` and orpheusbot.app, and takes turns with how many servers it's in and how many songs it has played.

**Fixed**

- Replies say "1 track" where they used to say "1 track(s)".

## Save and export playlists, and autoplay that follows the room

17 September 2026

**New**

- A Save button on the player card and on the dashboard's player puts the song playing into one of your playlists, or into a new one you name there.
- `/playlist add` saves the song playing to a playlist by name. A name you don't have yet makes a new playlist.
- `/playlist export` and the Export menu on the dashboard's playlists download a playlist as CSV for transfer sites, as plain text or as M3U links.
- The dashboard's player has a volume slider.
- A new orpheusbot.app with features, a comparison with other bots, full docs, every command, and this changelog.

**Improved**

- When the dashboard can't do what you pressed, it tells you why.
- Autoplay carries on from the artists behind the last five songs people asked for instead of only the last one, keeps to their genres, and mixes artists so one doesn't take over.
- Statistics group songs under the right artist.
- In Discord's command picker, `/dislike` says it stops radio and autoplay picking a song, and `/play` lists the links it can play.
- A redesigned status page.

**Changed**

- Filters switch off when the queue finishes, and after three hours on. `/filter` turns them back on.

**Fixed**

- `/filter off` now turns off bass boost, treble and soft as well. Before, they stayed on and stacked under the next filter you picked.
- The dashboard sometimes asked you to sign in again.
- The dashboard no longer shows the next song's cover or lyrics for a moment when a song changes.

## See who queued what, and lyrics on the dashboard

16 September 2026

**New**

- Every song says where it came from. The player card and the dashboard show who added it, or which radio station or autoplay picked it.
- The dashboard's player shows the cover, album and release year when Orpheus can match the song to a release, and a Lyrics tab that scrolls along with the song when the lyrics have timings.
- Anyone in the voice channel can skip and add songs from the dashboard, following the same DJ role rules as the buttons in Discord.
- `/liked remove` takes a song off your liked list. Liking a song again moves it back to the top, and `/liked play` skips artists your server has blocked.
- When Orpheus leaves an empty channel it keeps the queue for a day, and the next `/play` in that server offers to bring it back. Turning 24/7 off keeps the queue too.
- orpheusbot.app/invite takes you straight to adding Orpheus to a server.

**Improved**

- Imports tell you when they stop short and why, and saving a playlist tells you why it left songs out.

**Fixed**

- Likes and blocks are saved under the artist's name, so "Not this artist" blocks the artist you meant.

## A new dashboard

14 September 2026

**New**

- A rebuilt dashboard, with the player, queue, statistics and settings in one app.

**Improved**

- When your sign-in runs out, the dashboard asks you to sign in again instead of showing an error.
- `/play` does a better job of picking the result that matches what you typed, and radio and autoplay stay closer to the artist you started from.

## A status page, and long imports

13 September 2026

**New**

- orpheusbot.app/status tells you whether Orpheus is working right now, split into Discord commands, music playback and the dashboard, with a chart of the last 90 days.
- Orpheus can split a playlist too long for one import across several of your playlists.

**Improved**

- Theme stations like phonk or summer are built from playlists that are about that theme.

**Fixed**

- Music now carries on after an update.

## Fewer songs that won't play

11 September 2026

**Improved**

- If several songs in a row can't be played, Orpheus stops and keeps your queue.

**Fixed**

- Playlist imports now skip unavailable songs instead of failing.

## Choose where the player goes

8 September 2026

**New**

- Pick the text channel the player card is posted in with `/channel` or on the dashboard's Settings page.

**Improved**

- Orpheus says why before it leaves an empty voice channel.
- Radio understands a genre even when it's spelled a little differently.
- Imports say how many songs they can bring in.

**Changed**

- Apple Music came off the list of sources, because its links don't play. If you import an Apple Music playlist, Orpheus tells you it isn't supported.

## Who can skip

7 September 2026

**New**

- Everyone can sign in to the dashboard. Servers you listen in are shown read-only next to the ones you manage.

**Improved**

- When something is wrong on our side, commands tell you straight away instead of failing quietly.
- More radio stations to choose from, and `/play` suggestions say so when they can't load.

**Changed**

- Anyone in the voice channel can skip, and a DJ role limits that to the people you choose.
- The invite no longer asks for Manage Messages. Orpheus only ever deletes its own messages, which doesn't need it.

## The website and the dashboard

6 September 2026

orpheusbot.app went up, with a dashboard where you sign in with Discord to see what's playing, manage the queue, start radio, look at your server's statistics and change its settings.

- By this point Orpheus already had `/play` with Spotify and SoundCloud links, radio with likes and blocks, 24/7, lyrics, filters, saved playlists, `/search` and skipping sponsor segments.

**New**

- The player card has a Dashboard button that opens your server's page.
- People with Manage Server can change the server's settings.
- Radio stations can start from a theme like phonk, 2000s or summer.
