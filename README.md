# home – Lindenhaus Apps on its own domain

This repository has no pages of its own. Its workflow (`.github/workflows/pages.yml`) takes the public pages – the home page,
`family/` and `player/privacy.html` – from [lindenhaus-apps.github.io](https://github.com/lindenhaus-apps/lindenhaus-apps.github.io),
which stays the one source, and publishes them on the domain set in Settings › Pages. Every three hours, on every push here and by hand.

Why a second site: Google's OAuth review wants the home page and privacy policy on a domain we own, and a custom domain on
lindenhaus-apps.github.io itself would move the player's signed lists, charts and links that live apps fetch from there.
