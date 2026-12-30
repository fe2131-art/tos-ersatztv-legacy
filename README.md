# ersatztv-legacy for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ersatztv-legacy v26.17.0,
packaged unmodified from the official upstream Docker image.
Official site: https://ersatztv.org
Help / documentation: https://ersatztv.org/docs/
Source repository: https://github.com/fe2131-art/tos-ersatztv-legacy
Publisher: fe2131-art

## Package contents

The submitted package (`ersatztv-legacy-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `ersatztv-legacy-fe2131art.lang`, `ersatztv-legacy-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-ersatztv-legacy#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Zlib licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-ersatztv-legacy (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: opening the web UI fetches public release notes from api.github.com (no user data sent; cached in memory); optional Plex, Trakt, Jellyfin and Emby integrations contact plex.tv/api/v2, api.trakt.tv or the server address you enter only when you configure them; the troubleshooting upload sends an age-encrypted archive (up to 25 MB, deleted by the server after 7 days) to upload.ersatztv.org only when you click Upload. No telemetry, analytics or usage data is sent.

## Licence

Upstream licence: Zlib
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: opening the web UI fetches public release notes from api.github.com (no user data sent; cached in memory); optional Plex, Trakt, Jellyfin and Emby integrations contact plex.tv/api/v2, api.trakt.tv or the server address you enter only when you configure them; the troubleshooting upload sends an age-encrypted archive (up to 25 MB, deleted by the server after 7 days) to upload.ersatztv.org only when you click Upload. No telemetry, analytics or usage data is sent.
