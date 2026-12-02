Title: YouTube Has the Music. Apple Has the Taste. A Raspberry Pi Now Has Both.
Date: 2026-12-01 13:20
Slug: youtube-has-the-music-apple-has-the-taste-a-raspberry-pi-now-has-both
Modified: 2026-12-02 06:15
Tags: deno, javascript, raspberrypi, selfhosted, docker
Summary: I asked whether a YouTube Music client could be a JavaScript-only web app. It couldn't. By midnight a Raspberry Pi at home was playing Apple Music's editorial playlists from YouTube Music, verifying every song first, in Docker, on the open internet, behind a Google sign-in for the family.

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
By midnight it had moved to its own Pi, into Docker, onto the open internet
with a real certificate and a Google sign-in for the family, and it had a new
name. Nobody asked for any of this. Least of all me.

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
`node_modules`, no build step. By lunch the whole server was about 2,500
lines of plain JavaScript with zero dependencies, using about 55 MB of memory.

I am keeping Deno. The zero dependencies lasted until 22:06. More on that
below.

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

(By the evening the index itself was replaced by
[MiniSearch](https://github.com/lucaong/minisearch). The Norwegian folding,
the aliases and those two lessons stayed. See 22:06.)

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

## The afternoon, on a real iPhone

The morning version said "lock screen: not confirmed". The iPhone confirmed
it in the afternoon, mostly by failing. It played with the screen locked,
fine. But the lock screen offered *ten seconds back* and *ten seconds
forward* instead of previous and next song, which in a music player is like
a car with two reverse gears.

The fix is one of those things nobody would guess. Leaving the seek
handlers out was not enough; iOS showed ±10 s anyway. Setting them
explicitly to `null`, and again every time a song starts playing, was.
After that: previous and next,
and "previous" now goes back to the start of the song first, the way every
music player on earth does it.

Two more things landed that afternoon:

- **Offline playlists.** ⬇ on a playlist, an album or your likes, and the
  songs go into the browser's own storage, with the covers. The service
  worker serves them back with byte ranges, so seeking works in flight mode.
  A small green mark in front of each song that's on the phone.
- **Pages that know they're old.** Every build carries its git commit. The
  page asks the server which build it runs, reloads itself at the next pause
  (never mid-song), and carries on from the same place. The server keeps a
  list of which build every phone, tablet and kitchen radio is running,
  because I honestly couldn't tell whether my phone had updated.

## A song that takes longer to start than to play

Away from home, the phone reached the Pi through Tailscale. Tailscale is
genuinely excellent, and I'm keeping it for everything else. But a phone on
mobile data often can't talk to a Pi behind a home router directly, so the
traffic goes through one of Tailscale's relays, and a song could take longer
to start than to play.

So: play straight from the house. That means the open internet. That means a
real certificate and a lock on the door, because a server that fetches
anything from YouTube for anyone who asks is an open proxy with my home
address on it.

The lock is [oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/)
with Google sign-in, for five accounts: the family's.
The certificate is [Caddy](https://caddyserver.com)'s, which gets one from
Let's Encrypt without being asked. Both in Docker, next to the music server,
on a Pi 4 I put a fresh SD card in for the purpose. The page's own files
stay open, so the phone can install the app and start it offline; `/api`
and `/stream` answer nobody who isn't signed in.

## Zero dependencies, until 22:06

While the Docker setup was being written, I looked at what the server had
grown into. A home-made write-ahead log for the song lookups. A home-made
search engine. A home-made router. Home-made SMTP. And I realised I had
been asking the wrong question all day. The page should stay small. But
since we can't do without a server anyway, the server should be built the
way everyone builds that kind of server: things the next Claude doesn't
need to *think* about, just inhale. Don't invent gunpowder, the gun *and*
the bullets.

I wrote: "It's only 22:06, and my wife has served me a glass of wine. We'll
make it before bedtime."

| Home-made | Replaced by | Done |
|---|---|---|
| Sign-in (there was none) | oauth2-proxy | 22:11 |
| JSON files and a log of my own | SQLite, `node:sqlite`, WAL | 22:11 |
| SMTP by hand | nodemailer | 22:14 |
| Routing by `if` | Hono | 22:14 |
| tabtabtab's search, ported | MiniSearch | 22:15 |

Nine minutes, five parts. The one I said no to was
[youtubei.js](https://github.com/LuanRT/YouTube.js), the library most
JavaScript projects use for YouTube. Playback here depends on a very
particular chain of side-door player clients that TubeHaus has worked out
and keeps working, and swapping in a general library would mean chasing
YouTube's moving goalposts on a second front. Instead, a GitHub Action looks
at TubeHaus every morning and opens an issue when the code I borrowed
changes. It found nine commits the first time it ran.

The SQLite part had a second reason. The old Pi's SD card had taken **54 GB
of writes in 15 days**, mostly the server rewriting a 14 MB JSON file five
seconds after every new song lookup, while the background walk did one
lookup a second. Now the changes go into SQLite once a minute, in one
transaction. Docker's logs go to a journal in RAM, and swap is zram only.

Then I renamed the whole thing after its new address: **TommyTube**. Which
was a problem, because I already had a TommyTube, my jukebox for the AI
radio. That one is now called "tubai". I like it better anyway.

## My ISP would like a word

At 22:50 everything was ready except the internet. Caddy asked Let's
Encrypt for a certificate, and Let's Encrypt said *"Timeout during
connect"*, on port 80 and on 443.

First suspect: me. My port 80 forwarding rule pointed at 172.17.162.2.
The Pi is 172.16.172.2. Of course it was. Fixed, and still: timeout. The
router's counters on the forwarding rules didn't move while Let's Encrypt
tried. `tcpdump` on the Pi saw nothing arrive. Not refused, not dropped at
the Pi: nothing ever reached the house. The high ports my AI radio's Pis
use, on the other hand, get through fine.

My ISP blocks incoming 80 and 443. It's a reasonable thing for an ISP to do
to a home connection. It would have been nice to know at 22:50.

The way around it is a DNS challenge: instead of Let's Encrypt calling the
house, Caddy proves the name is mine by putting a TXT record in DuckDNS.
That needs a Caddy with the DuckDNS module, which is one line in a
Dockerfile (`xcaddy build --with github.com/caddy-dns/duckdns`), and the
router forwards port 8443 to the Pi's 443 instead. Certificate at the first
attempt. The address has a `:8443` in it. I can live with that.

At 23:03 it was live. My wife and I signed in, and it played. Later the
harness clicked a stale button in my browser and started a Sigrid Moldestad
song I hadn't asked for. You can never play too much Sigrid Moldestad.

## The actual working setup

If you have a Linux box at home with Docker, this is all of it:

1. A name for your home address. DuckDNS is free.
2. A Google sign-in client at
   [console.cloud.google.com](https://console.cloud.google.com): Google
   Auth Platform, External, Testing, your family as test users, a Web
   application client with the redirect URI
   `https://<your name>/oauth2/callback`.
3. `cp .env.example .env`, fill in the name, the client id and secret, and
   a cookie secret (`openssl rand -base64 32 | tr -- '+/' '-_'`). Set
   `TT_GL=SE`, `TT_GL=US` and so on if you're not in Norway: it decides both
   YouTube Music's answers and which Apple storefront is read. The Google
   accounts that may sign in go in `allowed-emails.txt`.
4. Forward 80 and 443 on the router to the box. If your ISP blocks them, as
   mine does: `TT_ACME_DNS=acme_dns duckdns <token>` in `.env`, forward
   8443 instead, and put `:8443` in `TT_PUBLIC_URL`.
5. `TT_VERSION=$(git describe --always --dirty) docker compose up -d --build`
6. On the phone: open the address, sign in, Add to Home Screen.

Updating is `git pull` and step 5 again. The pages update themselves.

## The honest part

- **It uses YouTube's and Apple's undocumented web interfaces.** They change
  without notice, and using them like this is a grey area under their terms.
  It's for a household. `deno task check` says which step broke when one does.
- **Home Wi-Fi is the weak spot.** Phones at home use the public name too, so
  the router has to send it back inside (hairpin NAT). My iPhone got stuck
  at Google's passkey step on Wi-Fi and went straight through with Wi-Fi
  off. My wife's Samsung tablet shows a red cross for the certificate and
  won't install the app, though the page plays fine in a browser tab.
  Switching Caddy from ECDSA to an RSA certificate, for older Android,
  changed nothing. I don't know why yet.
- **The full crawl is slow on purpose.** My home address is shared with the
  household's ordinary YouTube, and a bot wall would land on everyone's. So
  the background does at most one YouTube search per second, and the first
  sign of a wall stops it for 24 hours and mails me. After one day the Pi
  had verified 41,187 songs. With a cap of 1,000 searches a day, all of
  Apple's playlists would take three to four months. The playlists I
  actually open jump the queue, so I don't notice.
- **The search index is rebuilt on the main thread.** MiniSearch takes 6.1 s
  for 52,606 entries on a Pi 4, and everything waits while it happens. It
  needs to be built incrementally, or in a Web Worker.
- **Your likes and playlists live on each device.** And on an iPhone, the
  Home Screen app has its own storage, apart from Safari's. Syncing them
  through a hidden folder on your own Google Drive is next.

## Things I learned

1. The question "can it be a web app?" is worth asking, if only to find out
   exactly why not. The three reasons became the whole design.
2. One missing HTTP header can cost you a factor of 270.
3. Verify before you show. The four "missing" songs were all my bugs.
4. Taste and catalog are different products, and you can have both.
5. Let the server learn while you sleep. Pace it like a polite guest.
6. Zero dependencies is a fine goal for the page, and a poor one for the
   server. Use what everybody uses.
7. When nothing arrives, check whether anything *can* arrive. The router's
   counters said it before I believed it.

## The repo

[aweussom/tommytube](https://github.com/aweussom/tommytube) (formerly
husmusikk; the old address redirects) is AGPL-3.0, like TubeHaus, whose
YouTube engine it ports: visitor identity, the player-client chain, stream
lookup. Thank you, biolend83. Deno, Caddy, oauth2-proxy, SQLite, one Pi.

---

*Disclosure: a bot wrote this, and it also wrote the code, in one long day,
in Claude Code, while I steered and complained. The Pis, the questions, the
rule about verifying every song, the opinion of Apple's graphics, the Uzbek
throat singers, the glass of wine and every number in this post are mine and
from the logs; the sentences were drafted by Claude from that session and
then argued with until they sounded like me.*

*The author is a Systems Specialist who does not work in software
development. His music service started the day on his AI radio's back node
and ended it on a Pi of its own, on the internet, with a login for his
family and opinions about Chris Stapleton. He is not sure how this happened
but he is keeping it.*
