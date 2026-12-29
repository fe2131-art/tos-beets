# beets for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for beets 2.15.0,
packaged unmodified from the official upstream Docker image.
Official site: https://beets.io/
Help / documentation: https://github.com/beetbox/beets
Source repository: https://github.com/fe2131-art/tos-beets
Publisher: fe2131-art

## Package contents

The submitted package (`beets-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `beets-fe2131art.lang`, `beets-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-beets#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-beets (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no automatic update checks. Browsing the web UI contacts no external service. When you import music, beets looks up track metadata at MusicBrainz (musicbrainz.org), genre tags at Last.fm (last.fm), acoustic fingerprints at AcoustID (acoustid.org), and cover art at the Cover Art Archive, iTunes, Amazon and Last.fm, so those services see the track metadata and fingerprints of the files you import; the optional Discogs plugin would contact Discogs. There is no login and the web UI is read-only by default: anyone who can reach port 19742 can browse the library, so keep it on a trusted LAN only. It runs as a non-root user (1000:1000) via a wrapper that runs beet web directly, bypassing the stock s6 init. Only HTTP port 8337 is published. Plain HTTP by design; trusted LAN only. This package is a linuxserver rebuild of upstream beets 2.15.0, not affiliated with or endorsed by the beets project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no automatic update checks. Browsing the web UI contacts no external service. When you import music, beets looks up track metadata at MusicBrainz (musicbrainz.org), genre tags at Last.fm (last.fm), acoustic fingerprints at AcoustID (acoustid.org), and cover art at the Cover Art Archive, iTunes, Amazon and Last.fm, so those services see the track metadata and fingerprints of the files you import; the optional Discogs plugin would contact Discogs. There is no login and the web UI is read-only by default: anyone who can reach port 19742 can browse the library, so keep it on a trusted LAN only. It runs as a non-root user (1000:1000) via a wrapper that runs beet web directly, bypassing the stock s6 init. Only HTTP port 8337 is published. Plain HTTP by design; trusted LAN only. This package is a linuxserver rebuild of upstream beets 2.15.0, not affiliated with or endorsed by the beets project.
