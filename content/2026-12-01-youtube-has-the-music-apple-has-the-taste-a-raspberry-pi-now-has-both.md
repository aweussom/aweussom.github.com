Title: YouTube Has the Music. Apple Has the Taste. A Raspberry Pi Now Has Both.
Date: 2026-12-01 13:20
Slug: youtube-has-the-music-apple-has-the-taste-a-raspberry-pi-now-has-both
Tags: deno, javascript, raspberrypi, selfhosted
Summary: I asked whether a YouTube Music client could be a JavaScript-only web app. It couldn't. One day later a Deno server on an idle Raspberry Pi plays Apple Music's editorial playlists from YouTube Music, and verifies every single song first.

This morning I asked a simple question. I had been reading
[TubeHaus](https://github.com/biolend83/tubehaus), a very good open-source
YouTube client by biolend83, and I wanted to know: could the YouTube Music
part of it be done in JavaScript alone? A web app. Open it on the phone, add
it to the home screen, done.

The answer was no.

By early afternoon a Raspberry Pi at home was playing Apple Music's "Top 100:
Norway" through YouTube Music, with every song checked to be the same
recording first, a search engine borrowed from my guitar-tab app, and a radio
that no longer takes me from Norwegian folk music to Uzbek throat singing.
Nobody asked for any of this. Least of all me.

## The no, in three parts

A web page cannot talk to YouTube's internal API, because YouTube sends no CORS
headers for anyone else's origin. A page cannot set the `Origin` or
`User-Agent` headers that the working stream clients need to match. And the
stream URLs YouTube hands out are tied to the IP address that asked for them,
so even if the phone got one, it would only play from wherever it was fetched.

Every TubeHaus client that works has a native side or a server. So: a small
server. I have a Raspberry Pi called radio-ai-9 that is the back node for my
AI radio station and is, frankly, mostly idle. It could use a hobby.

The harness suggested Deno. I had never heard of Deno. It turns out to be a
JavaScript runtime with a built-in web server, a test runner, a linter, and a
permission model where the program can only touch the network, files and
environment variables you list on the command line. No `npm install`, no
`node_modules`, no build step. The whole server ended up at about 2,500 lines
of plain JavaScript with zero dependencies, using about 55 MB of memory.

I am keeping Deno.

## Two numbers that rule YouTube

Every interesting thing about this project turned out to be a measurement.

**The Range header.** Fetch an audio file from YouTube's video servers without
a `Range` header and you get throttled to about 33 KB/s. A 3.7 MB song took
**112 seconds**. Ask for the exact same bytes with `Range: bytes=0-<size-1>`
and it took **0.41 seconds**. Same file, same server, same Pi. One header.
The server now always sends one, even when the phone didn't.

**The visitor ID.** Ask YouTube for a stream without a visitor identity and
the answer is `LOGIN_REQUIRED`: *"Sign in to confirm you're not a bot."* Ask
again with a fresh visitor ID and it answers in 110 milliseconds. YouTube
doesn't need to know who you are. It needs you to be *someone*.

## "YouTube is a mess"

The first version just searched YouTube Music, and it worked, and I hated
browsing it. YouTube has every song ever recorded, including live recordings
from a phone at the back of a pub, and its idea of a playlist is whatever
someone uploaded.

Apple Music, on the other hand, has editors. Charts per country, genre
curators, mood lists, decades, and the Sing lists. Their public web pages
carry all of it as a blob of JSON, readable without an account.

So the deal became: Apple's taste, YouTube's library. My one rule, typed in
mid-sentence while the harness was still working:

> Do not add anything from Apple Playlists that we cannot verify is available
> on YouTube Music. 99.99% will be, but...

So every song on an Apple playlist is looked up on YouTube Music, and it is
only shown if artist, title and length (within a few seconds) all agree, and
neither title is another version (live, remix, acoustic, karaoke). Anything
else is left out, and the page says how many.

| Playlist | Songs | Verified | Time |
|---|---|---|---|
| Today's Hits | 83 | 83 | 9.3 s, four lookups at a time |
| Top 100: Norway, cold | 100 | 100 | ~13 s, songs appear as they're found |
| Top 100: Norway, kept on the Pi | 100 | 100 | 3.5 ms |

The first cold run of Top 100: Norway actually came back 96 of 100. The four
"misses" were bugs, not missing songs. Apple writes "Last Christmas (Single
Version)", and my version check read the word *version* as a different
recording. And two YouTube search rows simply had no artist on them at all,
so they couldn't be verified until the server learned to ask the song's own
page who sang it. After those fixes: 100 of 100.

The Pi now walks every playlist in the background, so most are already
checked before I open them.

## "I hate the Apple graphics"

My words, not the harness's. Apple's playlist covers are a particular
aesthetic, and that aesthetic is not mine.

So the covers are now a 2×2 mosaic of the album covers of the first four
songs from different albums. These are the real records, from YouTube Music's
pictures of verified songs. Until the Pi has checked a playlist, its name is
drawn on a gradient instead. Apple's own artwork is never shown.

![Home: Top charts, The Top Songs of 2026 and Updated Playlists from Apple Music, each cover a 2×2 mosaic of the albums inside]({static}/images/youtube-has-the-music-apple-has-the-taste-a-raspberry-pi-now-has-both/home-mosaics.png)

The look otherwise is dark and green, because I asked for Spotify's colours.
The genre buttons are from TommyTube, my own jukebox for my AI radio, because
I like those better than anything Spotify has.

![Search: Sing as a wide pink tile, then Pop, Rock & metal, Hip-hop & R&B, Electronic and the other families as gradient tiles, every genre as a coloured chip below]({static}/images/youtube-has-the-music-apple-has-the-taste-a-raspberry-pi-now-has-both/browse-genres.png)

## From Sigrid Moldestad to Uzbekistan

"Start radio" in YouTube Music is a random walk with a mean streak. I started
it from Sigrid Moldestad, a Norwegian folk singer, and some time later I was
listening to live recordings with poor sound and then throat singers from
Uzbekistan. Which is cool enough, mind you, but how we ended up *there* is
anyone's guess.

Apple's own song radio is good, and it's subscriber-only. But the ingredients
are public. The iTunes search API (no key, 0.6 s) gives the song's Apple
artist id. The artist page (1.4 s) has "Similar Artists". For Sigrid
Moldestad:

> Hekla Stålstrenga, Aasmund Nordstoga, Odd Nordstoga, Ingebjørg Bratland,
> Spindel, Sondre Bratland, Liv Merete Kroken, Gjermund Larsen Trio,
> Odd-Erik Lothe, Kirsten Bråten Berg, Olav Stedje, Ola Bremnes.

That is a correct list. A station is now those artists' top songs, as official
audio only, taken in turns, with the starting artist coming back every fourth
song or so. a-ha radio gives Eurythmics, Pet Shop Boys, Tears For Fears,
Depeche Mode and Alphaville. About three seconds to build, cached for six hours.

No throat singers. I'm a little sad about that, honestly.

## Search, borrowed from a guitar-tab app

YouTube Music's search knows everything, but it doesn't know what my Pi
knows. So the server builds its own index from everything it has verified:
songs, playlists, the cards on the pages, the genres. The search algorithm is
lifted from [tabtabtab](https://github.com/aweussom/tabtabtab), my guitar-tab
app. It folds Norwegian letters (ø→o, aa→a), so "pata" finds "Påtå". Its
aliases make "jul", "julesanger" and "Christmas" the same word. Rare words
count more than common ones, and misspellings get corrected by edit distance.
A song also carries the names of the playlists it's on, so "chill" finds chill
songs whose titles never say so.

It went wrong twice, which is the useful part:

1. tabtabtab treats every word as a prefix in short queries. Searching "jul"
   gave me "Substitution (feat. Julian Perretta)" and "4th of July" ahead of
   any Christmas song. Now a word the index knows matches only itself.
2. The spelling correction only knows what the Pi has seen. "kjartan pata"
   was confidently "corrected" to "kjartan papa". Now it only corrects when
   YouTube itself found nothing.

Suggestions while typing come from the same index, with pictures. Typing
"chris" suggested Chris Stapleton, with the subtitle "Artist • 3 songs". That
was the number of *his* songs the Pi happened to have verified, not his
discography.

"Hmm. DET var VELDIG rart!" I thought (yes, I still THINK in Norwegian); And quite a few interesting discoveries has been preceded by that exact phrase?

It says "Artist" now:

![Typing "chris": Chris Holsten and Chris Stapleton as artists, the Christmas genre, three playlists and an album, then YouTube's own suggestions]({static}/images/youtube-has-the-music-apple-has-the-taste-a-raspberry-pi-now-has-both/suggest-chris.png)

His "Popular" list also expands from 5 to 20, 50, all 80, with one version of
each song. The studio recording beats the live one, even when the live one is
more popular.

![The player on "Chris Stapleton: popular": You Should Probably Leave, with add-to-playlist, dislike and like next to the title]({static}/images/youtube-has-the-music-apple-has-the-taste-a-raspberry-pi-now-has-both/player-stapleton.png)

## The part where the harness turned off my music

I was listening to an Apple Christmas playlist on shuffle. A few seconds into
the first song, it made some weird noises and skipped to "Silver Bells".

The server log was very clear about what happened. At 12:14:05 my phone
started a song. At 12:14:07 the harness deployed a new version of the server
and restarted it. Then it did it again at 12:14:31. The stream was cut
mid-song, the page treated a broken stream as a bad song, and skipped.

The fix is small and good: when a stream breaks, the page waits a moment,
reconnects, and continues the *same* song from the *same second*. It only
skips if the song fails twice. Deploys are now invisible, which matters,
because I also told it to commit and push after every change from now on.

## The actual working setup

If you have a Linux box at home and Tailscale, this is all of it:

1. Install Deno: `curl -fsSL https://deno.land/install.sh | sh`
2. Copy the repo to the box and try `deno task start`, then
   `curl http://127.0.0.1:8796/api/health`.
3. Set your country if you're not in Norway: `HM_GL=SE`, `HM_GL=US` and so on.
   It decides both YouTube Music's answers and which Apple storefront is read.
4. Run it as a service. `deploy/husmusikk.service` runs it at low priority
   with a 300 MB memory cap, so it doesn't bother whatever else lives there.
5. HTTPS on your tailnet only:
   `sudo tailscale serve --bg --https=8444 http://127.0.0.1:8796`
6. Optionally `HM_LAN_PORT=8444` for plain HTTP on the home network on the
   same port, because I will not remember two numbers.
7. On the phone: Tailscale app with **Use Tailscale DNS** on, open the address,
   Add to Home Screen.

My kitchen radio, a Pi with a touch screen running a fullscreen browser,
just gets the LAN address as a shortcut. An iPhone gets AAC instead of Opus,
automatically. Several devices can play different things at the same time.

## The honest part

- **It uses YouTube's and Apple's undocumented web interfaces.** They change
  without notice, and using them like this is a grey area under their terms.
  It's for a household. `deno task check` says which step broke when one does.
- **There is no login.** It lives on my tailnet and home network and nowhere
  else, and it should stay that way.
- **The full crawl is slow on purpose.** The nightly crawl found 2,311 Apple
  playlists across about 50 genres. My home address is shared with the
  household's ordinary YouTube, and a bot wall would land on everyone's. So the
  background does at most one YouTube search per second *and* at most 1,000 a
  day, and the first sign of a wall stops it for 24 hours. Apple's playlists
  overlap less than I hoped: over the first 228, each new playlist still needed
  about 57 new lookups. That makes roughly 115,000 for the rest, so verifying
  all of them will take three to four months. Spreading the crawl over my
  other computers wouldn't help: at home they all leave through the same
  address. The playlists I actually open jump the queue, so I don't notice.
- **The search index is rebuilt on the main thread.** With 21,766 entries
  that takes 1.9 s on the Pi, and everything waits while it happens. At the
  end of the crawl it will be far worse, so it's moving to a Web Worker next.
- **iPhone lock screen: not confirmed.** The page uses the recipe from two of
  my other projects (plain `<audio>`, Safari's audio session set to
  "playback", resume when the system paused it). Neither has been confirmed
  on a real locked iPhone yet, and an hour-long locked session on Android
  is still on the to-do list too.
- **Your likes and playlists live on each device.** Syncing them through a
  hidden folder on your own Google Drive, the way TommyTube does, is next.

## Things I learned

1. The question "can it be a web app?" is worth asking, if only to find out
   exactly why not. The three reasons became the whole design.
2. One missing HTTP header can cost you a factor of 270.
3. Verify before you show. The four "missing" songs were all my bugs.
4. Taste and catalog are different products, and you can have both.
5. Let the server learn while you sleep. Pace it like a polite guest.

## The repo

[aweussom/husmusikk](https://github.com/aweussom/husmusikk) is AGPL-3.0, like
TubeHaus, whose YouTube engine it ports (visitor identity, the player-client
chain, stream lookup). Thank you, biolend83. Deno, no dependencies, one Pi.

---

*Disclosure: a bot wrote this, and it also wrote the code, in one day, in
Claude Code, while I steered and complained. The Pi, the questions, the rule
about verifying every song, the opinion of Apple's graphics, the Uzbek throat
singers and every number in this post are mine and from the logs; the
sentences were drafted by Claude from that session and then argued with until
they sounded like me.*

*The author is a Systems Specialist who does not work in software development.
His AI radio station's back node now also runs his music service, crawls Apple
Music while he sleeps, and has opinions about Chris Stapleton. He is not sure
how this happened but he is keeping it.*
