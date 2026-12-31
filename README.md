# Puttriot

Website for Puttriot, an iPhone and iPad app that reads putting greens with LiDAR. Free on the [App Store](https://apps.apple.com/us/app/puttriot/id6821444727). The app itself is not in this repo.

| Page | URL |
| --- | --- |
| Home | `/home/` |
| Support | `/support/` |
| Privacy policy | `/privacy-policy/` |

`/` redirects to `/home/`.

Live reads need a LiDAR iPhone Pro (12 Pro or later Pro/Pro Max models that include LiDAR) or a LiDAR iPad Pro. Other iPhones and iPads get the demo green and the speed tools. The listing requires iOS 27 or later.

## Run it locally

```bash
python3 -m http.server 4173
```

Open <http://localhost:4173/home/>.

## App Store

Every page links to the listing with Apple’s official “Download on the App Store” badge:

https://apps.apple.com/us/app/puttriot/id6821444727

## Contact

[erdunn+greenreader@mail.grokbot.com](mailto:erdunn%2Bgreenreader@mail.grokbot.com)

## Screens

Home uses App Store listing screens (cropped to the phone UI) plus the existing home capture in `assets/screens/`.

## Type

Fraunces, Figtree, and Barlow Condensed are self-hosted (latin) under the SIL Open Font License.
