# authelia for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for authelia 4.39.28,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/authelia/authelia
Help / documentation: https://github.com/authelia/authelia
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

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: by default Authelia makes no third-party calls and sends no analytics or telemetry; password-reset notifications are written to a file in the data folder, and the seeded configuration disables the upstream NTP startup check (time.cloudflare.com:123 UDP by default). Only if the administrator configures them in configuration.yml does it contact an SMTP mail server, an LDAP directory, OpenID Connect clients or Duo. No fixed default credential is packaged: a random admin password and random JWT, session and storage secrets are generated on first start into the data folder (.admin_password); sign in as admin, then change it. IMPORTANT: Authelia needs an HTTPS reverse proxy on your own domain; the seeded configuration.yml uses the placeholder domain example.com, so edit it before real use. The portal port is plain HTTP, trusted LAN only, never expose it directly to the internet. Root-start exemption: the container starts as root only so the upstream entrypoint can fix ownership of the TOS data folder (/config); it then drops with su-exec to PUID/PGID 1000:1000, where the Authelia server runs

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: by default Authelia makes no third-party calls and sends no analytics or telemetry; password-reset notifications are written to a file in the data folder, and the seeded configuration disables the upstream NTP startup check (time.cloudflare.com:123 UDP by default). Only if the administrator configures them in configuration.yml does it contact an SMTP mail server, an LDAP directory, OpenID Connect clients or Duo. No fixed default credential is packaged: a random admin password and random JWT, session and storage secrets are generated on first start into the data folder (.admin_password); sign in as admin, then change it. IMPORTANT: Authelia needs an HTTPS reverse proxy on your own domain; the seeded configuration.yml uses the placeholder domain example.com, so edit it before real use. The portal port is plain HTTP, trusted LAN only, never expose it directly to the internet.
