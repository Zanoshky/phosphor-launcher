<p align="center">
  <img src="docs/img/icon-192.png" width="96" height="96" alt="Phosphor icon">
</p>

<h1 align="center">Phosphor</h1>

<p align="center">Your home screen, as a living terminal. Phosphor draws your whole home screen in text, like an old monitor: a big block clock, a sky that follows the real weather, live gauges, your notifications, small tools, cliamp radio and your apps. All of it is on one glowing grid.</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.zanoshky.phosphor&amp;referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dphosphor-2026-11"><b>Google Play</b></a> ·
  <a href="https://zanoshky.github.io/phosphor-launcher/privacy.html"><b>Privacy</b></a> ·
  <a href="https://zanoshky.github.io/phosphor-launcher/"><b>User guide</b></a> ·
  <a href="https://github.com/Zanoshky/phosphor-launcher/issues/new/choose"><b>Report a bug</b></a>
</p>

<p align="center">
  <img src="docs/img/phone-1-home.webp" width="320" alt="The Phosphor home screen">
</p>

This repo is the public home for Phosphor users: the user guide, bug reports and feature requests. The app itself is a paid Android launcher and its source is not here.

## Quick start

1. Install Phosphor from Google Play. It runs on Android 10 or newer.
2. Open it. Three short screens: pick a look, pick your pages, and make it your home.
3. The tour then shows three gestures on your own home, and you try each one.
4. Swipe sideways for pages, swipe up for apps and search, swipe down for notifications.
5. Hold empty space, or tap ◆ up top, for the main menu: looks, ready pages, add a panel, pages, edit layout, help and settings.
6. Open looks and try the twenty looks, and your home is ready.

## The guide

| Page | What is in it |
| --- | --- |
| [Guide](https://zanoshky.github.io/phosphor-launcher/guide.html) | Everything from A to Z, in order |
| [Use cases](https://zanoshky.github.io/phosphor-launcher/use-cases.html) | Ways to set it up |
| [Cookbook](https://zanoshky.github.io/phosphor-launcher/cookbook.html) | Short recipes, a few taps each |
| [FAQ](https://zanoshky.github.io/phosphor-launcher/faq.html) | Answers and fixes for common problems |
| [Report a bug](https://zanoshky.github.io/phosphor-launcher/report.html) | What to include in a good report |

The guide source is plain HTML in [docs](docs).

## Report a bug or ask for a feature

1. Search the [open issues](https://github.com/Zanoshky/phosphor-launcher/issues) first. If yours is there, add a thumbs up or a comment.
2. Otherwise open a [bug report](https://github.com/Zanoshky/phosphor-launcher/issues/new?template=bug_report.yml) or a [feature request](https://github.com/Zanoshky/phosphor-launcher/issues/new?template=feature_request.yml).
3. Add your app version, phone model and Android version, and a screenshot if you can. Crop out anything private first: issues are public.

## License

Marko shares the guide text and images in this repo under [CC BY 4.0](LICENSE). The Phosphor app itself is proprietary and is not covered by this license.

## Config pages

`docs/config.html` is the online editor and reference for `phosphor.conf`. `docs/phosphor.conf.txt`, `docs/phosphor-conf.json` and `docs/llms.txt` come from the same data. A script writes all four from the spec the app makes from its own source. Do not edit them by hand.

After each release, make the spec in the app repo, then make the pages here:

```
cd ~/coding/phosphor && ./gradlew :app:testDebugUnitTest --tests '*ConfSpecExportTest*'
cd ~/coding/phosphor-launcher && node scripts/conf-pages.mjs ~/coding/phosphor/app/build/conf-spec/phosphor-conf.json
```

Then commit and push. The script needs only Node.
