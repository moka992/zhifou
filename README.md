# Zhifou · Website

Source of the public website for **Zhifou**, the tarot, I Ching and astrology app for iPhone and iPad.

| Page | English | Other languages |
| --- | --- | --- |
| Overview | https://moka992.github.io/zhifou/ | `/zh-Hans/`, `/zh-Hant/`, `/ja/`, `/ko/`, `/es/` |
| Privacy Policy | https://moka992.github.io/zhifou/privacy/ | `/<lang>/privacy/` |
| Terms of Use | https://moka992.github.io/zhifou/terms/ | `/<lang>/terms/` |
| Support | https://moka992.github.io/zhifou/support/ | `/<lang>/support/` |

Developer: Yusen Wang, individual developer of Zhifou · Contact: wm88889@hotmail.com

## Integrity

- Only the repository owner can change these documents. The `main` branch is protected: force pushes and branch deletion are blocked, and the full history of every change stays public in the commit log.
- The published site is built from `locales/*.json` by `build.mjs` into `docs/`, which GitHub Pages serves.
- The pages load nothing from other sites: no cookies, analytics, fonts or scripts from third parties.

## Build

```sh
node build.mjs   # validates every language against English, then writes docs/
```

## Copyright

Copyright © 2026 Yusen Wang. All rights reserved. The text, design and images are published for reading; they are not licensed for reuse. Tarot artwork shown in screenshots is Pamela Colman Smith's 1909 deck (public domain).
