# Adi Kapnobatai

Tech enthusiast building web, desktop and Android applications as personal projects, with AI-assisted development, in **Python**, **JavaScript/TypeScript**, **PHP**, **C# (.NET)** and **Kotlin**.

- **Data and analytics:** collecting data from REST APIs and local sources, merging, deduplicating and caching it, then turning it into statistics, charts and searchable databases.
- **Media and health:** music and movie catalogs, subtitle processing and personal health metrics.
- **Monitoring and automation:** dashboards for servers, local networks and Home Assistant devices.
- **Flight simulation:** an aircraft reference web app and, separately, cockpit hardware integration for Stream Deck (PilotsDeck) and SPAD.neXt, including research into undocumented LVars, BVars and events.

---

# Featured Projects

## <img src="images/banners/ettstats.svg" width="100%" alt="🏓 ETTStats">

**The story behind your rating.** ETTStats is a fan-made analytics site for **Eleven Table Tennis VR**. Search any player and go beyond the raw match list, with context and patterns you don't get in the game.

### See a player at a glance

- Current ELO, rank and trend, wins, losses, win rate and unique opponents.
- ELO evolution chart, with details for each match.
- Recent ranked and casual matches, summarized by day.

### Meaningful insights

- Signature victory, biggest comeback, longest match and most active day.
- Rivalries: most played opponent, head-to-head history and top local rivals.

### Share and explore

Create a share card for a player, open the same profile on ElevenVR or 11'ClubHouse, and use the site in nine languages.

### Under the hood

Plain **HTML**, **CSS** and **JavaScript** with **Chart.js** for the charts, and a **PHP** backend that proxies the Eleven API and caches match history on the server.

ETTStats is unofficial and not affiliated with the Eleven team.

🌐 [https://ettstats.eu](https://ettstats.eu)

---

## <img src="images/banners/kapnoflyer.svg" width="100%" alt="✈ Kapnoflyer">

**Pick your next aircraft without digging through the hangar.** Kapnoflyer is a visual reference for the aircraft of Microsoft Flight Simulator 2024 and 2020: more than 130 planes for MSFS 2024 and over 60 for MSFS 2020, in one searchable list.

### Find the right plane

- Search by aircraft, type or engine.
- For MSFS 2024, filter by type, specialisation and edition, or by the kind of career mission you want to fly.
- Sort the list and switch between metric and imperial units.

### Know it before you fly it

- Take-off, stall, landing and cruise speeds, plus performance and dimension data where available.
- Cockpit and exterior photo galleries.
- One click to Wikipedia, SKYbrary or DOC 8643 for further reading.

### Under the hood

A fast static website built with plain **HTML**, **CSS** and **JavaScript**, without frameworks or a build step. **Python** tools maintain the aircraft database, including a sync with **EUROCONTROL** performance data.

🌐 [https://kapnoflyer.eu](https://kapnoflyer.eu)

---

## <img src="images/banners/kapnowatch.svg" width="100%" alt="🎬 KapnoWatch">

**"What are we watching tonight?"** KapnoWatch answers that by bringing platform charts, new releases and your own watch lists together in one place.

### Find where to watch any movie or show

Start typing a title and live search suggests matches as you go. Open it and you see right away which streaming platforms have it. Click a platform's logo to jump straight to that title there: in the platform's app on your phone or TV, or on its website on a computer.

### What's popular right now

- Today's Top 10 movies and TV shows in Romania from Netflix, Max, Prime Video, Disney+, SkyShowtime and Apple TV+.
- Hide the platforms you don't care about.
- A separate page with what's new on FileList over the last 7 or 90 days.

### Choose more easily

- Filter by genre (including the genres you want to leave out) and by release year.
- Sort alphabetically, by year, by IMDb rating or by **K Factor**, the app's own score.
- Live search works for actors too.

### Everything about a title

- Its ratings and awards, and who stars in it.
- Similar titles.
- From an actor's page you get their filmography.

### Your personal corner

Available after signing in:

- Your own lists: what you want to watch, what you've seen and what you liked.
- For TV shows, mark the seasons you've watched.
- Recommendations, filterable by the platform they're available on.
- Favorites, one click away.

### Your home library

- See what you already have on your Jellyfin server.

### Everywhere you are

KapnoWatch runs in the browser, on desktop and on mobile, where you can install it as an app. The interface is in Romanian. Without an account you see the public version, without personal lists and recommendations.

### Under the hood

A **Python** web app built with **FastAPI**, **Jinja2** templates and **SQLite**, installable on a phone as a progressive web app. It combines data from **TMDB**, **JustWatch**, **OMDb**, **IMDb** datasets and **Wikidata**, and uses **Playwright** to collect platform charts.

🌐 [https://csaf.go.ro/kapnowatch](https://csaf.go.ro/kapnowatch)

---

## <img src="images/banners/kapnopedia.svg" width="100%" alt="🎵 Kapnopedia">

**Who is the biggest name in a genre, or on a festival line-up?** Kapnopedia turns a catalog of over 9,600 artists into lists you can build and rank in a few clicks.

### Rank any list

Sort any selection by **Spotify followers** or **Spotify popularity**, highest or lowest first: the whole catalog, a genre, a festival or your own mix of filters.

### Build the list you want

- **By festival:** see the artists on a 2026 line-up, such as Hellfest, Untold or Graspop, and find the headliners and the hidden gems.
- **By genre:** from hip hop and punk rock to death metal and reggae, combined or excluded as you like.
- Narrow it down by country and debut year.

### Everything one click away

- Open an artist's discography without leaving the list.
- Jump to Spotify, YouTube, Instagram, Facebook and other platforms.

The page address keeps your filters and sorting, so you can bookmark or share any list.

🌐 [https://ettstats.eu/kapnopedia/](https://ettstats.eu/kapnopedia/)

---

## <img src="images/banners/msfs-cockpit-solutions.svg" width="100%" alt="🎮 MSFS Cockpit Solutions">

Design and development of advanced cockpit solutions for Microsoft Flight Simulator.

My work involves investigating aircraft implementations to identify undocumented variables, events and interfaces required for reliable hardware integration.

This includes:

- identifying undocumented Event IDs, LVars and BVars through systematic analysis and testing
- analysing aircraft systems and cockpit logic
- designing efficient hardware workflows
- developing Stream Deck profiles with PilotsDeck
- developing SPAD.neXt profiles for:
  - Logitech/Saitek Flight Multi Panel
  - Logitech/Saitek Flight Radio Panel
  - Logitech/Saitek Flight Instrument Panel
  - Logitech/Saitek X52 Pro HOTAS

The resulting profiles provide fast and intuitive access to aircraft systems, reducing cockpit workload throughout every phase of flight.

Aircraft I have investigated and developed profiles for:

- iniBuilds Airbus A330
- Boeing 737 MAX
- Cessna 208B Grand Caravan

---

# More Applications

## <img src="images/banners/kapnohealth.svg" width="100%" alt="❤️ KapnoHealth">

<a href="images/kapnohealth.webp"><img src="images/kapnohealth.webp" width="160" alt="KapnoHealth logo"></a>

**All your health data, side by side.** Watches, scales, blood pressure monitors and food trackers each keep their numbers in their own app. KapnoHealth brings them together in a web dashboard and an Android app.

### What you can follow

- Steps and activities, with workout details and heart-rate zones.
- Sleep, broken down into deep, REM and light stages.
- Weight and body composition, blood pressure, resting heart rate, heart-rate variability and respiration.
- Energy burned and nutrition, including macros and meals.

### How it helps

- One overview with the latest values, then a detailed page with charts and history for each metric.
- Compare periods from a week to a year.
- When several sources report the same thing, the app picks by priority, so records aren't counted twice.

### Where the data comes from

**Health Connect** on the phone, the **Google Health API** and exported health files. The Android app shows the data on its own and can also send it to the web dashboard over the local network.

### Under the hood

The dashboard is built with **Next.js**, **React**, **TypeScript**, **Tailwind CSS** and **Recharts**. The Android app is native, written in **Kotlin** with **Jetpack Compose**.

---

## <img src="images/banners/kapnosub-toolbox.svg" width="100%" alt="💬 KapnoSub Toolbox">

**Romanian subtitles for your whole media library, without the manual hunt.** KapnoSub Toolbox finds the movies and episodes in a Jellyfin library that have no Romanian subtitle, fetches one and repairs the ones that are broken.

### Find what is missing

- Scans your folders and lists everything without a Romanian subtitle, either as a file or embedded in the video.
- Searches OpenSubtitles and downloads the match, keeping an eye on your daily quota.
- Spots titles that have the same language twice, embedded and as a separate file.

### Fix what is broken

- **Encoding:** turns garbled characters into proper UTF-8.
- **Diacritics:** adds the missing ă, â, î, ș and ț, with a preview you can correct.
- **Timing:** shifts or stretches subtitles that run early or late.

### Your files stay safe

Video files are never modified, and every subtitle is backed up before it changes.

### Under the hood

A local web app written in **Python** using only the standard library, with a plain **HTML**, **CSS** and **JavaScript** interface that can be installed on a phone. It uses **ffprobe** to inspect video files and the **OpenSubtitles API** for downloads, and is covered by automated tests.

---

## <img src="images/banners/kapnonet.svg" width="100%" alt="📡 KapnoNET">

<a href="images/kapnonet.webp"><img src="images/kapnonet.webp" width="420" alt="KapnoNET device inventory with online status, filters and a table of network and smart-home devices"></a>

**Every device in the house, in one list.** A router knows addresses, smart-home apps know their own gadgets, and the same plug shows up under a different name in each. KapnoNET brings them together into a single inventory of the home network and smart home.

### The whole house at a glance

- Who is online, who is offline and which devices are still unidentified.
- For each device: name, type, brand, model, IP, room and when it was last seen.
- How it is connected: Wi-Fi band and signal strength, Ethernet or a smart-home hub.
- Battery level for battery-powered devices, and the ecosystems each device belongs to.

### Find and organise

- Search by name, IP or MAC, and filter by brand, source, connection, type or room.
- Give devices your own names, rooms and notes, or ignore the ones you don't care about.
- Mark a device as critical to be alerted when it goes offline.

### See what changed

An event history shows devices joining, leaving and appearing for the first time, so a new or unexpected one is easy to spot. Scanning runs automatically or on demand.

### Where the data comes from

The router and the local network show what is connected. **Home Assistant** adds rooms and smart-home devices, including Smart Life (Tuya), IKEA, Somfy and Google Home. IEEE vendor data helps identify unknown hardware.

### Under the hood

A lightweight **Python** service with its own HTTP server and a **SQLite** database, running as a background service. The interface is plain **HTML**, **CSS** and **JavaScript**, with a layout adapted for phones. It reads Home Assistant over its **REST** and **WebSocket** APIs.

---

## <img src="images/banners/kapnopanel.svg" width="100%" alt="🖥️ KapnoPanel">

<a href="images/kapnopanel.webp"><img src="images/kapnopanel.webp" width="420" alt="KapnoPanel dashboard with analog gauges for CPU, RAM, temperature and disks, process lists and service controls"></a>

**Your server's control room, styled like a vintage industrial panel.** KapnoPanel shows at a glance how a Linux server is doing and lets you act on it from the browser, with analog gauges, toggle switches and levers instead of charts and buttons.

### See the server's health

- Needle gauges for CPU and memory, a thermometer for processor temperature and one dial per disk for storage.
- The applications using the most processor and memory, grouped by app rather than by process.
- Live readings, refreshed about every second.

### Control it

- A card for each key service, with its status light, CPU and RAM use, an on/off switch and a restart lever.
- Every action asks for confirmation and explains what will stop working.
- Shutdown and reboot are tucked away behind the title plate and need a double confirmation.

It works on phones too, and only answers devices on the local network or VPN.

### Under the hood

A **Python** web server with no third-party packages reads live data directly from **Linux** and manages services through **systemd**. The panel is hand-built with **HTML**, **CSS**, **SVG** and **JavaScript**.

---

## <img src="images/banners/spotify-companion.svg" width="100%" alt="🎧 Spotify Companion">

<a href="images/spotify-companion.png"><img src="images/spotify-companion.png" width="420" alt="Spotify Companion showing the playlist, artist, song title, release year, album, next song, active device and album art"></a>

**An elegant desktop companion for the song you are listening to.** I wanted live information about what is playing on Spotify, above all the year the song came out, in an interface that looks good and is useful too.

### Your music at a glance

- Title, artist, album and album art, with accent colours taken from the cover.
- The name of the playlist you are playing from, and the device that is active on your Spotify account.
- Play, pause, skip and seek, and see what plays next, even on shuffle.
- Resize it from a thin strip to a larger panel, and keep it always on top.

### What sets it apart: the release year

Unlike players such as Spotify's own Miniplayer, Spotify Companion puts the year of the song front and centre, live, next to its album.

### Where the year comes from

Spotify often dates a song by a remaster, reissue or compilation, so the app compares **Spotify, MusicBrainz and Discogs** and shows the oldest release year it finds.

- When the album you are playing is a later release, its year is shown separately.
- Hover the album cover to compare what each of the three sources says.

### Under the hood

A native Windows app written in **C#** with **.NET 8** and **WPF**. It reads playback through the **Spotify Web API** and looks up release years with the **MusicBrainz** and **Discogs** APIs. Sign-in uses OAuth with PKCE, and the refresh token is stored encrypted with Windows DPAPI.

---

## <img src="images/banners/spotify-analytics-hub.svg" width="100%" alt="📊 Spotify Analytics Hub">

**Turn charts and artist lists into Spotify playlists.** I built this tool to create playlists from two kinds of sources: the relevant artists in a genre, and outside lists such as the Billboard charts. Analytics for my own account came along as a secondary feature.

### Where your playlists can start

- **By genre:** popular artists, or the popular and recent tracks in the genre you type.
- **Billboard:** weekly and year-end charts, fetched for you.
- **Pasted charts:** paste several weeks of "Song — Artist" lines and get them ranked by chart strength and popularity.
- **Other services:** import a playlist from Apple Music or YouTube Music.
- **One artist:** search for an artist and explore their profile.

The app finds the music on Spotify, and one click turns a report into a playlist in your account. Reports can also be saved or exported as CSV or JSON.

### Playlist Hub

Collect public Spotify playlists into your own lists by share link, then search them and sort them by saves, number of tracks, artist diversity or the owner's followers.

### Your own listening

Top tracks, artists and albums, liked songs, saved albums and recently played. Import Spotify's extended streaming history to get real play counts.

### Under the hood

A web app written in **JavaScript**, **HTML** and **CSS**, with a small **PHP** service that fetches outside sources and stores saved reports. It works with the **Spotify Web API** and signs in with OAuth with PKCE, using your own Spotify Client ID.

---

# Development Philosophy

As a technology enthusiast, AI-powered development tools let me turn ideas into working applications.

The tools help with the building, while the decisions stay mine:

- **Start from a real need:** every project solves something I wanted for myself.
- **Stay in control:** I choose what gets built, how it behaves and when it's good enough.
- **Verify, don't assume:** AI output is a proposal until it's tested.
- **Keep improving:** each version is a chance to learn something and make the app better.

---

# Technologies

**Languages:** Python · JavaScript · TypeScript · PHP · C# · Kotlin · HTML · CSS

**Frameworks and platforms:** Next.js · React · Tailwind CSS · .NET (WPF) · Android (Jetpack Compose)

**Data and integrations:** SQLite · MySQL · REST APIs · WebSockets · Chart.js · Recharts · Home Assistant

**Tools:** Git · GitHub

---

# AI Tools I Use

Claude Code · Cursor / Grok Build · Google AI Studio / Antigravity

---

Always learning.
Always building.
