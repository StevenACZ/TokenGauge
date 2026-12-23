<p align="center">
  <img src="docs/images/icon.png" width="128" height="128" alt="TokenGauge icon">
</p>
<h1 align="center">TokenGauge</h1>
<p align="center">Your Claude Code and Codex quota in the Mac menu bar.</p>
<p align="center"><strong>English</strong> &nbsp; <a href="README.es.md">Español</a></p>
<p align="center">
  <a href="https://github.com/StevenACZ/TokenGauge/releases/latest"><img src="https://img.shields.io/github/v/release/StevenACZ/TokenGauge?label=release&color=2563eb" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-4b5563?logo=apple&logoColor=white" alt="macOS 14 or later">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-16a34a" alt="MIT license"></a>
  <a href="https://github.com/StevenACZ/TokenGauge"><img src="https://img.shields.io/github/stars/StevenACZ/TokenGauge?label=stars&color=f59e0b" alt="GitHub stars"></a>
</p>
<p align="center">
  <a href="https://github.com/StevenACZ/TokenGauge/releases/latest"><img src="https://img.shields.io/badge/Download_for_Mac-2563eb?style=for-the-badge&logo=apple&logoColor=white" alt="Download for Mac"></a>
  <a href="https://tokengauge.stevenacz.com/"><img src="https://img.shields.io/badge/Website-4b5563?style=for-the-badge" alt="Website"></a>
</p>

<p align="center">
  <img src="docs/images/demo.webp" width="660" alt="The TokenGauge panel with Claude limits, a forecast and the activity calendar">
</p>

## Features

- **Codex, Claude or both:** see what is left of your 5-hour session and weekly limits, and when they reset.
- **Will it last?** A forecast tells you whether each limit reaches its reset at your current pace.
- **A menu bar you can read:** percentages, bars or rings, in three sizes, with the limits you choose.
- **Activity by day, week or year:** a calendar with your streaks, models and reasoning effort.
- **Several Claude accounts:** add other Claude Code logins, on this Mac or another one, each with its own color.
- **Privacy mode:** hide your account email before you share your screen.
- **English and Spanish:** follows your system language, or pick one in Settings.

You need [Codex CLI](https://developers.openai.com/codex/cli/) or [Claude Code](https://code.claude.com/docs/en/quickstart) signed in with your subscription. You do not need both.

## Install

You need an Apple Silicon Mac (M1 or later) with macOS 14 or later.

**Download:** get the DMG from the [latest release](https://github.com/StevenACZ/TokenGauge/releases/latest), open it and drag TokenGauge to Applications. It is signed and notarized.

**Homebrew:**

```sh
brew tap stevenacz/tap
brew trust stevenacz/tap
brew install --cask tokengauge
```

TokenGauge looks for new versions on GitHub once a day. You install them with one click, and you can turn the check off in Settings.

## Permissions

- **Keychain:** macOS may ask once so TokenGauge can read the Claude Code login you already have.
- **Local Network:** only if you add a Claude account that lives on another Mac.
- It never asks for Accessibility, Screen Recording, Automation or Full Disk Access.

## Privacy

No analytics and no servers of its own. TokenGauge reads numbers, dates and model names from your local activity, never your prompts or the answers. Quota requests go to your provider and the update check goes to GitHub. More in [data and privacy](docs/data-and-privacy.md).

## Build from source

You need Swift 6.2 or later.

```sh
git clone https://github.com/StevenACZ/TokenGauge.git
cd TokenGauge
make ci-check
make stage
```

`make install-dev` installs a signed copy in `/Applications` and needs an Apple Development identity.

## Learn more

- [Full guide: views, numbers and several Claude accounts](docs/guide.md)
- [Data and privacy](docs/data-and-privacy.md)
- [Release guide](docs/RELEASING.md)
- [Changelog](CHANGELOG.md), [contributing](CONTRIBUTING.md) and [security](SECURITY.md)

## License

[MIT](LICENSE)

TokenGauge is an independent project, not affiliated with OpenAI or Anthropic. Provider names and marks belong to their owners. Sparkle notices are in [docs/licenses](docs/licenses).
