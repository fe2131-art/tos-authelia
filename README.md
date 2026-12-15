# authelia for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for authelia 4.39.28-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/authelia/authelia
Help / documentation: https://github.com/authelia/authelia
Source repository: https://github.com/fe2131-art/tos-authelia
Publisher: fe2131-art

## Package contents

The submitted package (`authelia-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `authelia-fe2131art.lang`, `authelia-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-authelia#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-authelia (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: as shipped, no third-party calls, analytics or telemetry; reset notifications go to a file in the data folder, and the NTP startup check (default time.cloudflare.com:123 UDP) is disabled. SMTP, LDAP, OpenID Connect or Duo only if configured. No fixed default credential: random admin password and secrets are generated on first start (.admin_password). Needs an HTTPS reverse proxy on your own domain (seed uses placeholder example.com). Portal is plain HTTP, LAN only.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: as shipped, no third-party calls, analytics or telemetry; reset notifications go to a file in the data folder, and the NTP startup check (default time.cloudflare.com:123 UDP) is disabled. SMTP, LDAP, OpenID Connect or Duo only if configured. No fixed default credential: random admin password and secrets are generated on first start (.admin_password). Needs an HTTPS reverse proxy on your own domain (seed uses placeholder example.com). Portal is plain HTTP, LAN only.
