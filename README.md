<p align="center"><img src="docs/logo.svg" alt="Receivarr logo" width="120"></p>

<h1 align="center">Receivarr</h1>

<h3 align="center">IPTV player, done right</h3>

A very opinionated IPTV player for your TV, phone and browser. It puts programmes first: you tune in for the match, and the channel is just where it happens to be. It uses the [Dispatcharr](https://github.com/Dispatcharr/Dispatcharr) API, and works with a plain Xtream or M3U list too.

> **Beta.** Expect bugs and changes. You bring your own channels: Receivarr provides none.

**Receivarr:** **Overview** · [Android](https://github.com/davidtvieira/receivarr-android) · [Web](https://github.com/davidtvieira/receivarr-web) · [Companion](https://github.com/davidtvieira/receivarr-companion)

[Download](#download) · [Tailscale built in](#tailscale-built-in) · [Screenshots](#screenshots) · [Features](#features) · [Recommended setup](#recommended-setup) · [How it works](#how-it-works) · [Roadmap](#roadmap) · [Support](#support)

## Download

| For | Get it |
|---|---|
| **TV** | [Latest release](https://github.com/davidtvieira/receivarr-android/releases/latest) (`receivarr-tv`) · [Know more](https://github.com/davidtvieira/receivarr-android/tree/main/tv) |
| **Phone and tablet** | [Latest release](https://github.com/davidtvieira/receivarr-android/releases/latest) (`receivarr-mobile`) · [Know more](https://github.com/davidtvieira/receivarr-android/tree/main/mobile) |
| **Web** | `ghcr.io/davidtvieira/receivarr-web:latest` · [How to install](https://github.com/davidtvieira/receivarr-web) |
| **Companion** (optional) | `ghcr.io/davidtvieira/receivarr-companion:latest` · [How to install](https://github.com/davidtvieira/receivarr-companion) |

## Good

<img src="docs/step-1.svg" alt="Step 1 of 3">

All you need is an Xtream Codes login or an M3U link.

- **Programmes first.** Home shows what's on now and next, with your favourites at the top.
- **Live preview on the TV.** The selected channel plays silently on Home before you open it.
- **The same everywhere.** One set of pages, built for the remote, touch or mouse.
- **Clean design.** Few buttons, dark and light themes, your accent colour.
- **Multiview.** Several channels at once, within your connection limit: side by side, stacked, in a grid or picture-in-picture.
- **Rewind live TV.** Go back a few minutes, even on channels without catch-up. Turn it on in Settings.

## Better with Dispatcharr

<img src="docs/step-2.svg" alt="Step 2 of 3">

Connect your own [Dispatcharr](https://github.com/Dispatcharr/Dispatcharr) server and you also get recordings, account details and a login for each person.

| | Simple | With Dispatcharr |
|---|---|---|
| Sources | One Xtream login or M3U link | All your providers in one channel list |
| Sign in with | The provider's login or link | Each person's own login and permissions |
| Recordings | No | One programme or every episode |
| Catch-up | Xtream only | Yes, where the provider keeps an archive |
| Account page | No | Providers, expiry dates and connections |
| Your app connects to | Your provider | Your own server |

## Tailscale built in

Watch your own server from anywhere, **without opening a port and without installing the Tailscale app**. The TV and mobile apps have [Tailscale](https://tailscale.com) inside:

- **Simple to set up.** Turn it on during setup and sign in to your Tailscale account. On the TV, scan the code with your phone.
- **Private.** The connection to your server is encrypted from end to end.
- **Only for Receivarr.** The rest of the device keeps its normal connection.
- **Optional.** At home you can leave it off.

Your server has to be on the same Tailscale network. In the browser, use Tailscale on the device itself.

## Best with the companion

<img src="docs/step-3.svg" alt="Step 3 of 3">

The [companion](https://github.com/davidtvieira/receivarr-companion) is a small optional server that makes Receivarr feel like one service on all your screens.

| | Without it | With it |
|---|---|---|
| Favourites, history and look | On each device | The same on every device |
| Recordings | One shared list | Each person's own |
| Programme pictures | Channel logos instead | Downloaded once, through the network you choose |

If you watch alone on one device, you can do without it.

## Screenshots

### TV

| Home | Explore | Guide |
|---|---|---|
| ![TV home](docs/screens/television-home.png) | ![TV Explore](docs/screens/television-explore.png) | ![TV guide](docs/screens/television-guide.png) |

### Mobile

| Home | Explore | Guide |
|---|---|---|
| ![Mobile home](docs/screens/phone-home.png) | ![Mobile Explore](docs/screens/phone-explore.png) | ![Mobile guide](docs/screens/phone-guide.png) |

### Web

| Home | Explore | Guide |
|---|---|---|
| ![Web home](docs/screens/browser-home.jpg) | ![Web Explore](docs/screens/browser-explore.jpg) | ![Web guide](docs/screens/browser-guide.jpg) |

> **Demo screenshots.** Receivarr provides no channels. The channel names, logos and programmes are shown only as examples and belong to their owners.

## Features

- Home, Explore, TV guide and search
- Favourite channels and favourite categories
- Catch-up and rewind, from the start or from a chosen time
- Recordings, now or scheduled, with clash warnings and storage in use
- Audio, subtitles, picture size, stream details and picture-in-picture
- Parental PIN and locked channels
- Crash and bug reports with logins and addresses blanked
- English and Portuguese

## Recommended setup

Home and Explore are built from your guide, so tidy channels give better suggestions.

1. **One channel, several streams.** In Dispatcharr, put every source and quality of a channel together. No duplicates, and a spare if one fails.
2. **The right guide on each channel.** Pick one with categories and pictures where you can.
3. **Favourite categories.** Choose and order them in Explore. Home shows those first.
4. **The companion next to Dispatcharr.** If you use it, run it on the same server, in [Dispatcharr's compose file](https://github.com/davidtvieira/receivarr-companion#docker). They start together, and it can share Dispatcharr's VPN.

## How it works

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

    tv --> dispatcharr
    mobile --> dispatcharr
    browser --> webserver --> dispatcharr

    tv -. extras .-> companion
    mobile -. extras .-> companion
    webserver -. extras .-> companion
    companion -- signs in as each viewer --> dispatcharr
    dispatcharr --> provider([Your IPTV provider])
```

- The Android apps talk to Dispatcharr directly. The browser goes through the web server.
- The dotted lines are the companion's extras. Every app works without it.
- In Simple mode there is no Dispatcharr: the apps, or the web server, connect to your provider.

## Roadmap

- Movies and shows
- Casting from the phone
- Community: see who else is watching, chat and watch together
- Desktop (Linux, Windows and macOS), iPhone and iPad

## Support

Receivarr is free and open source. If you enjoy it, you can [support me on Ko-fi](https://ko-fi.com/davidtvieira). Donations give no channels or extra features.

## Disclaimer

Receivarr provides no channels, streams or content, and does not support piracy. Use it only with sources you have the right to watch. It is an independent project, not affiliated with Dispatcharr, and comes with no warranty.

## License

[MIT](LICENSE)
