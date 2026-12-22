# Tagaris

Self-hosted IT asset management for internal IT teams, MSPs and homelabbers. Track hardware, software licences, warranties, stock, purchasing and assignments, let staff report faults from a QR label, sync devices in from Microsoft Intune and Jamf, and know where everything is.

**[Website](https://tagaris.co.uk) · [Live demo](https://demo.tagaris.co.uk) · [Documentation](https://docs.tagaris.co.uk) · [Install](#quick-start) · [Changelog](https://tagaris.co.uk/changelog.html) · [Latest release](https://github.com/goodhall-solutions-ltd/tagaris/releases/latest)**

Tagaris runs as two containers, the app and PostgreSQL, on a small VPS or a homelab box with about 1 GB of memory. Your data stays on your server, with full export at any time. The one default outbound call is a daily version check, which sends the version, a random install ID and the month the server was set up, and can be switched off; the [privacy notice](https://tagaris.co.uk/privacy.html) has the detail. Images published before 29 November 2026 also let Prisma's command line tool contact Prisma's servers at each start; [Update check and privacy](https://docs.tagaris.co.uk/self-hosting#update-check-and-privacy) says how to stop it on an older version.

This repository holds the deployment files: an example compose file and .env for the standard install, plus a single-container variant. Tagaris itself is a commercial product with a free tier and its source code is not published. Images are on [Docker Hub](https://hub.docker.com/r/goodhallsolutions/tagaris).

**Try it without installing**: the demo at [demo.tagaris.co.uk](https://demo.tagaris.co.uk) is a full instance with a realistic dataset. Sign in with the credentials shown on the login page; the data resets nightly.

![The Tagaris asset register](screenshot.png)

## Quick start

```sh
mkdir tagaris && cd tagaris
curl -o docker-compose.yml https://raw.githubusercontent.com/goodhall-solutions-ltd/tagaris/main/example-docker-compose.yml
curl -o .env https://raw.githubusercontent.com/goodhall-solutions-ltd/tagaris/main/example.env
# Edit .env: set the database password, the auth secret and the public URL.
docker compose up -d
```

Open the address you set in `BETTER_AUTH_URL`: sign-in works only on that address. For a first look before a reverse proxy is in place, set it to `http://your-host:3000` in `.env`, run `docker compose up -d` again and open that. The first visit opens the setup wizard, which creates your organisation and the first administrator account. Database migrations run automatically at start.

Compose refuses to start until the database password and the auth secret are set. These settings deserve care:

- `POSTGRES_PASSWORD`: letters, digits and underscores only, because it is spliced into the database URL. `openssl rand -hex 24` gives a suitable value.
- `BETTER_AUTH_SECRET`: generate a strong value with `openssl rand -base64 32` and keep a copy. It signs sessions and encrypts the secrets Tagaris saves.
- `BETTER_AUTH_URL`: the address people actually reach the app on, not localhost. QR labels, invite links and sign-in depend on it.
- `TRUSTED_PROXIES`: behind a reverse proxy, even a single one, its address or network (for example `172.16.0.0/12` for a Docker network), so the sign-in limits and the audit log use each client's own address. Behind Cloudflare, also list every range from https://www.cloudflare.com/ips/. Never list the addresses people connect from.

The full guide, including reverse proxy, storage and upgrades, is at [docs.tagaris.co.uk/self-hosting](https://docs.tagaris.co.uk/self-hosting).

### Single container

[example-docker-compose-bundled.yml](example-docker-compose-bundled.yml) runs the same app with PostgreSQL inside the one container, good for Unraid and other single-machine setups. See the [self-contained install guide](https://docs.tagaris.co.uk/self-host-bundled). Pointing Tagaris at a PostgreSQL server you already manage is covered in the [dedicated-database guide](https://docs.tagaris.co.uk/self-host-external).

## What it does

- **One register for everything IT.** Hardware, software licences, domains, warranties, accessories, components and consumables, with a dated history, photos and attachments (receipts, invoices, manuals) on every asset. Check assets out to people and to multi-level locations (site, floor, room, rack). Dell, Lenovo and Apple serial numbers are recognised, with links to the maker's warranty lookup.
- **Labels, scanning and fault reporting.** Printable QR label sheets for assets and locations. The [iOS](https://apps.apple.com/gb/app/tagaris/id6801475105) and [Android](https://play.google.com/store/apps/details?id=uk.co.tagaris.app) apps scan a label to look up, move or audit an asset, or add one from the phone, and audits keep working offline. Anyone can report a fault from a label through a no-login staff form, and IT tracks the issue against the asset.
- **Several organisations on one install.** For MSPs and groups: each organisation has its own register, people and settings, application administrators work across all of them, and an organisation's own users see only theirs. Roles, access groups for particular jobs and site limits per person say who may change what.
- **Purchasing and contracts.** Vendors, purchase orders that become assets and stock when the delivery arrives, and support and lease contracts with notice-period reminders.
- **Reporting and alerts.** Built-in reports with CSV export and print, spend by vendor and category, a custom report builder with saved reports, and a daily email digest of renewals due, warranty expiries, contracts to act on, low stock and new issues. Slack and Teams webhooks and a calendar feed carry the same alerts.
- **Integrations and self-hosting.** Device sync from Microsoft Intune and Jamf Pro, people pulled from Microsoft Entra ID, single sign-on with Entra ID, Okta, Google Workspace or any OpenID Connect provider, two-factor authentication, email by SMTP, Microsoft 365 or Google Workspace, a Jira integration and a documented REST API with personal and organisation keys. Scheduled encrypted backups with restore and S3-compatible offsite, full export to CSV or JSON at any time, and migration from Snipe-IT or GLPI through their APIs with a preview first.

Included on every plan: single sign-on, an org-wide audit log, a report builder, scheduled email reports, the API and a Jira integration. Device sync from Microsoft Intune is free, and the Jamf Pro connector is free and still in testing. A Team licence adds seats for the people who change things.

## Screenshots

| | |
|---|---|
| ![An asset's page: details, whereabouts, history and attachments](screenshots/asset-detail.png) | ![The asset list with filters and search](screenshots/assets.png) |
| ![The Reports page](screenshots/reports.png) | ![The locations tree, site to room](screenshots/locations-tree.png) |

## Free and paid

Every feature is free. The free plan is the install owner plus unlimited view-only people: no asset limit, no export limit, no trial clock, with single sign-on, the audit log, reports, the API and the Jira integration included. A Team licence (5, 10, 25 or 50 seats) adds people who change things: Admins, Editors, and view-only people given a permission through an access group. The owner never uses a seat. Multiple organisations on one install is a paid add-on. Keys arrive by email within minutes of checkout, activate once, and are then verified offline on your own server; air-gapped installs use a licence file with no internet at all. Team is free to try for 30 days (five seats, no card): request a key with your work email on the [pricing page](https://tagaris.co.uk/pricing.html).

## Updating

Take a backup, then pull a newer image and start the stack again; migrations run automatically.

```sh
docker compose pull && docker compose up -d
```

The `latest` tag tracks the current release. For anything beyond a trial, pin a major version such as `goodhallsolutions/tagaris:2`. The 2.6 series is supported, and the current release, now 2.6.3, is the one that gets security patches, as [SECURITY.md](SECURITY.md#supported-versions) sets out. See [Upgrading](https://docs.tagaris.co.uk/upgrading), and from 2.6.1 or earlier, [Upgrading to 2.6.2](https://docs.tagaris.co.uk/self-hosting#upgrading-to-262).

Keep your `.env`: an existing install keeps the values it already uses. The database keeps the password it was created with, so a new one stops the app connecting, and a new `BETTER_AUTH_SECRET` signs everyone out and makes the saved secrets unreadable. A line added with `echo ... >> .env` overrides the earlier one, because Compose takes the last of two duplicate lines, so edit the existing line instead. If you take newer copies of the example files, carry your values across:

- Earlier copies of `example.env` shipped `change_me_letters_and_digits_only` as the database password and `change_me_generate_with_openssl_rand_base64_32` as the secret, and the single-container example used that secret when `.env` set none. An install still on them keeps them for now; the new compose files read them from `.env` only, so put them there.
- The standard example now builds the database URL from `POSTGRES_PASSWORD` and ignores a `DATABASE_URL` line, so check that `POSTGRES_PASSWORD` matches the password in your old `DATABASE_URL`.

An install that runs on a placeholder secret keeps working and shows the install owner a banner; [Replacing BETTER_AUTH_SECRET](https://docs.tagaris.co.uk/self-hosting#replacing-better_auth_secret) explains how to change it without losing saved settings.

From 2.6.2:

- On its first start the standard install moves off the Postgres superuser to a limited role of its own, `tagaris_app`, and says so in the log. `TAGARIS_DB_ROLE=off` in `.env` skips it.
- Scheduled jobs run at their times in `TZ`, Europe/London unless `.env` sets another. They always ran at UTC before, so in summer they now run an hour earlier.
- Teams alerts need a webhook made with the Workflows app. Microsoft retired the older Teams connector webhooks in May 2026, so [replace](https://docs.tagaris.co.uk/reports-alerts#webhooks-tickets-and-calendar) any added before then.

## Issues and support

Bug reports and feature requests are welcome in [issues](https://github.com/goodhall-solutions-ltd/tagaris/issues). For questions, start with the [documentation](https://docs.tagaris.co.uk) or email contact@goodhallsolutions.co.uk. For security reports see [SECURITY.md](SECURITY.md); please do not open a public issue for a vulnerability.

## Links

- Website and pricing: https://tagaris.co.uk
- Live demo: https://demo.tagaris.co.uk
- Documentation: https://docs.tagaris.co.uk
- iOS app (iPhone and iPad): https://apps.apple.com/gb/app/tagaris/id6801475105
- Android app: https://play.google.com/store/apps/details?id=uk.co.tagaris.app
- Docker Hub: https://hub.docker.com/r/goodhallsolutions/tagaris
- Changelog: https://tagaris.co.uk/changelog.html
- Releases: https://github.com/goodhall-solutions-ltd/tagaris/releases

## Licence

The deployment files in this repository may be freely copied and adapted. The Tagaris application is proprietary software from Goodhall Solutions; the free plan is licensed for use at no charge, and paid plans add seats and organisations. See [LICENSE](LICENSE) and the full terms at https://tagaris.co.uk/terms.html.
