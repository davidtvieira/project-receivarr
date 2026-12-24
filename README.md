<p align="center"><img src="docs/logo.svg" alt="Receivarr logo" width="120"></p>

<h1 align="center">Receivarr</h1>

<h3 align="center">IPTV player, done right</h3>

A very opinionated IPTV player for your TV, phone and browser. It puts programmes first: you tune in for the match, and the channel is just where it happens to be.

> **Alpha.** Expect bugs and changes. Receivarr provides no channels: you bring your own, and you are responsible for having the right to watch them.

[Apps](#the-apps) · [Screenshots](#screenshots) · [How it works](#how-it-works) · [Features](#features) · [Recommended setup](#recommended-setup) · [Roadmap](#roadmap)

## Good

<img src="docs/step-1.svg" alt="Step 1 of 3">

Connect with an Xtream Codes login or an M3U link and you get live TV, the guide, search and favourites, plus catch-up where an Xtream provider keeps an archive.

## Better with Dispatcharr

<img src="docs/step-2.svg" alt="Step 2 of 3">

The [Dispatcharr](https://github.com/Dispatcharr/Dispatcharr) API is supported natively, so you also get:

- **Recordings:** record a programme or every episode, and watch it back on any app
- **Catch-up and rewind** from your server's archive
- **Your account:** providers, expiry dates and connections at a glance
- **Multiview** that respects your connection limit
- **Your permissions:** each person sees and does what their Dispatcharr user allows

## Best with the companion

<img src="docs/step-3.svg" alt="Step 3 of 3">

An optional server for sharing your setup with your Dispatcharr users:

- **Favourites** that follow you to every app
- **Recordings per person**, with limits on shared storage and on how many run at once
- **Watch with friends:** see who's watching what and chat on each channel

## The apps

| App | For | Code |
|---|---|---|
| **TV** | Android TV and Google TV, built for the remote | [receivarr-android / tv](https://github.com/davidtvieira/receivarr-android/tree/main/tv) |
| **Mobile** | Android phones and tablets, the same pages adapted to touch | [receivarr-android / mobile](https://github.com/davidtvieira/receivarr-android/tree/main/mobile) |
| **Web** | Any browser, served from a Docker container | [receivarr-web](https://github.com/davidtvieira/receivarr-web) |
| **Companion** | Optional server with extras for each viewer | [receivarr-companion](https://github.com/davidtvieira/receivarr-companion) |

The TV and mobile apps share one project and its [core](https://github.com/davidtvieira/receivarr-android/tree/main/core).

## Screenshots

### TV

| Home | Guide | Player |
|---|---|---|
| ![TV home](docs/screenshots/tv-home.png) | ![TV guide](docs/screenshots/tv-guide.png) | ![TV player](docs/screenshots/tv-player.png) |

### Mobile

| Home | Guide | Player |
|---|---|---|
| ![Mobile home](docs/screenshots/mobile-home.png) | ![Mobile guide](docs/screenshots/mobile-guide.png) | ![Mobile player](docs/screenshots/mobile-player.png) |

### Web

| Home | Guide | Player |
|---|---|---|
| ![Web home](docs/screenshots/web-home.png) | ![Web guide](docs/screenshots/web-guide.png) | ![Web player](docs/screenshots/web-player.png) |

## How it works

There are two ways to connect.

```mermaid
flowchart LR
    apps[TV, mobile and web apps]
    apps -- With Dispatcharr --> dispatcharr[Your Dispatcharr] --> provider([Your IPTV provider])
    apps -- Simple: Xtream or M3U --> provider
```

Simple has no recordings or account details. The Android apps ask which way on first start; the web app uses Dispatcharr when `DISPATCHARR_URL` is set on the server.

### With Dispatcharr

Sign in to your own [Dispatcharr](https://github.com/Dispatcharr/Dispatcharr) server with your Dispatcharr user. You get everything.

```mermaid
flowchart LR
    subgraph devices [Your devices]
        tv[TV app]
        mobile[Mobile app]
        browser[Browser]
    end

    subgraph home [Your server]
        dispatcharr[Dispatcharr<br/>channels, guide, catch-up, recordings]
        webserver[Receivarr web]
        companion[Companion<br/>optional]
    end

    tv[TV app] --> dispatcharr
    mobile[Mobile app] --> dispatcharr
    browser[Browser] --> webserver --> dispatcharr

    tv -. extras .-> companion
    mobile -. extras .-> companion
    webserver -. extras .-> companion
    companion -- signs in as each viewer --> dispatcharr
    dispatcharr --> provider([Your IPTV provider])
```

- The Android apps talk to Dispatcharr directly.
- The browser talks to the web server, which talks to Dispatcharr for it.
- The dotted lines are the companion, used only for its extras.

### The companion

It runs beside Dispatcharr and adds what Dispatcharr cannot give each viewer. It only works with Dispatcharr, and every app works without it.

```mermaid
flowchart LR
    apps[TV, mobile and web] --> companion[Companion]
    companion --> recordings[Own recordings list<br/>recording and storage limits]
    companion --> favourites[Favourites synced<br/>across devices]
    companion --> community[Who is watching<br/>chat per channel]
```

It signs in to Dispatcharr as each viewer, so Dispatcharr's permissions apply. It never needs an admin key.

## Features

### On every app

- Home, Explore, TV guide and search
- Favourite channels, and favourite programme categories with search
- Catch-up and rewind, from the start or from a chosen time
- Local rewind: the last minutes of live TV, on channels without catch-up too
- Recordings: now or scheduled, from a chosen time or every episode, with clash warnings and storage in use
- Multiview: picture-in-picture, side by side, stacked or a grid, within your connection limit
- Audio and subtitle choice, picture size and stream details
- Picture-in-picture
- Account page, parental PIN and locked channels
- Who's watching and chat (with the companion)
- Crash and bug reports you can send back, with logins and addresses blanked
- Dark and light themes, accent colours, English and Portuguese

## Recommended setup

Recommendations come from your guide, so a tidy channel list and a good EPG give better, cleaner ones.

1. **One channel, several streams.** In Dispatcharr, add the different sources and qualities of a channel as streams of a single channel. You get no duplicates, and another stream to fall back on if one fails.
2. **The right EPG on each channel.** Assign each channel its own guide in Dispatcharr. Pick one with programme categories and pictures where you can.
3. **Favourite categories in the app.** In Explore, pick the categories you care about and put them in order. Home shows those first, then the rest of your favourite channels.

## Roadmap

- Movies and shows section (video on demand)
- Casting from the phone
- Signed APK downloads

## License

[MIT](LICENSE)
