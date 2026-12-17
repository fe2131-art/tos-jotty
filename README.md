# jotty for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for jotty 1.31.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/fccview/jotty
Help / documentation: https://github.com/fccview/jotty/blob/1.31.0/howto/DOCKER.md
Source repository: https://github.com/fe2131-art/tos-jotty
Publisher: fe2131-art

## Package contents

The submitted package (`jotty-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `jotty-fe2131art.lang`, `jotty-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-jotty#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-jotty (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Jotty is a self-hosted notes and checklist app; your notes, checklists, accounts and encryption keys stay in files in the TOS data folder on this NAS and are never sent anywhere by the app. By default the app calls the GitHub API (https://api.github.com/repos/fccview/jotty/releases/latest) to check for a newer version and shows a 'new version available' notice, but this package turns that off (STOP_CHECK_UPDATES=yes), so no update check runs and the shipped version stays pinned (wave78-A verified the endpoint in app/_server/actions/github/index.ts; 8-hour cache, reads public release info only, sends no data). Next.js telemetry is disabled in the image itself (NEXT_TELEMETRY_DISABLED=1). No other analytics or telemetry was found in the upstream source (wave78-A: no umami/plausible/sentry/posthog hits, no external fonts or CDN). The diagram editor connects to https://embed.diagrams.net only when you use it; video embeds and share links contact YouTube or the social network you choose only when you use them. Optional OIDC single sign-on is not configured in this package, so no login traffic goes to any identity provider; if you enable it yourself later, logins go to the provider you configure. Public sharing links and the optional PWA offline cache work entirely on this NAS. Authentication is on: on first visit you are redirected to /auth/setup to create the admin account; there is no preset password and no account is packaged. Keep port 19511 on a trusted LAN only and never expose it to the internet. This package is not affiliated with or endorsed by the Jotty project (fccview).

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Jotty is a self-hosted notes and checklist app; your notes, checklists, accounts and encryption keys stay in files in the TOS data folder on this NAS and are never sent anywhere by the app. By default the app calls the GitHub API (https://api.github.com/repos/fccview/jotty/releases/latest) to check for a newer version and shows a 'new version available' notice, but this package turns that off (STOP_CHECK_UPDATES=yes), so no update check runs and the shipped version stays pinned (wave78-A verified the endpoint in app/_server/actions/github/index.ts; 8-hour cache, reads public release info only, sends no data). Next.js telemetry is disabled in the image itself (NEXT_TELEMETRY_DISABLED=1). No other analytics or telemetry was found in the upstream source (wave78-A: no umami/plausible/sentry/posthog hits, no external fonts or CDN). The diagram editor connects to https://embed.diagrams.net only when you use it; video embeds and share links contact YouTube or the social network you choose only when you use them. Optional OIDC single sign-on is not configured in this package, so no login traffic goes to any identity provider; if you enable it yourself later, logins go to the provider you configure. Public sharing links and the optional PWA offline cache work entirely on this NAS. Authentication is on: on first visit you are redirected to /auth/setup to create the admin account; there is no preset password and no account is packaged. Keep port 19511 on a trusted LAN only and never expose it to the internet. This package is not affiliated with or endorsed by the Jotty project (fccview).
