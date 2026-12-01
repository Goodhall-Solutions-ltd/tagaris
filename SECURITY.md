# Security

We take the security of Tagaris seriously. This page explains how to report a
problem and how the product is set up to keep your data safe.

## Reporting a vulnerability

If you find a security issue, please email security@goodhallsolutions.co.uk. Do not
open a public issue for it.

Tell us what you found, how to reproduce it, and the impact you think it has. We
aim to acknowledge a report within 3 working days and to keep you updated
while we work on a fix. Please give us reasonable time to fix an issue before
sharing it publicly.

A vulnerability in Microsoft's own services, such as Microsoft Graph or Entra ID, goes
to the Microsoft Security Response Center (MSRC) at secure@microsoft.com, not to us.
A problem in how Tagaris uses those services is ours, so report it to us as above.

## Supported versions

We support the latest release, which is 2.6.2. It is published as
`goodhallsolutions/tagaris` and `goodhallsolutions/tagaris-bundled` for
linux/amd64 and linux/arm64, under the tags `2.6.2`, `2.6`, `2` and `latest`,
which in each repository point at the same image.

| Version | Supported |
| --- | --- |
| 2.6.2 | Yes |
| 2.6.1 and earlier | No: upgrade to 2.6.2 |

The supported release gets security patches. When a fix needs no change to the
application's code, such as a newer base image or dependency, we rebuild the
image and push it again under the same tags, and the
[changelog](https://tagaris.co.uk/changelog.html) gives the date. Pull the image
again to pick it up. A fix that needs a code change comes as a new patch
release. A release stops being supported when the next one is published. Older
versions are not rebuilt, so a scanner keeps reporting findings in their tags
that the supported release has fixed. For findings a scan of the supported
release still shows, see [Images and dependencies](#images-and-dependencies)
below. The [upgrading guide](https://docs.tagaris.co.uk/upgrading) covers
moving to the latest release.

## How Tagaris is built for security

- **Self-hosted.** The app runs on your infrastructure, verifies its licence
  offline and never sends your asset data to us. Its one default outbound call
  to us is a daily check for a newer version, which sends the version number,
  a random install ID and the month the server was set up. Registering to keep
  in touch or applying a licence key sends the same ID, which links it to
  those details. Turn the check off in Application settings or with
  `UPDATE_CHECK=false`. The [privacy notice](https://tagaris.co.uk/privacy.html)
  sets out what we receive and what we do with it.
- **Access control.** Roles (SuperAdmin, Admin, Editor, View only) and access
  groups are enforced by a central least-privilege check on the server, not
  just hidden in the UI.
- **Authentication.** Email and password with optional two-factor (an
  authenticator app, an email code, or backup codes), and optional single sign-on
  with Microsoft Entra ID, Okta, Google Workspace or any OpenID Connect provider,
  with PKCE and a "require single sign-on" policy. The auth endpoints are rate
  limited to slow brute force, and ten wrong two-factor codes in a row lock
  two-factor sign-in for that account for 15 minutes.
- **Secrets at rest.** Mail, single sign-on, integration and S3 credentials and
  the backup passphrase are encrypted with AES-256-GCM, keyed from the install
  secret.
- **A limited database role.** On the standard install the app moves off the
  Postgres superuser at start-up and runs as a role of its own, so SQL in a
  restored backup cannot run with superuser rights.
- **Outbound webhooks.** Webhooks go only to public addresses and do not follow
  redirects. An install can set `WEBHOOK_ALLOW_PRIVATE=true` to let them reach a
  chat server on its own network; the server itself and link-local addresses
  stay closed either way.
- **Your data is portable.** Full CSV and JSON export is always available, so you
  are never locked in.

## Running it safely

- Set a strong, unique `BETTER_AUTH_SECRET` (`openssl rand -base64 32`) and keep
  a copy: changing it later signs everyone out, and the saved secrets carry
  across only when the old value is given in `BETTER_AUTH_SECRET_PREVIOUS` for
  one start (a placeholder from the example files is recognised without it).
  The compose files refuse to start while it is empty, and setup
  refuses a placeholder from the example files on a new install. An existing
  install that runs on a placeholder keeps working, logs a warning and shows
  the install owner a banner until the secret is replaced.
- Serve the app over HTTPS, behind a reverse proxy that terminates TLS. Set
  `BETTER_AUTH_URL` to the exact public URL.
- Behind a reverse proxy, set `TRUSTED_PROXIES` to its address or network (for
  example `172.16.0.0/12` for a Docker network). Behind Cloudflare, also list
  every range from https://www.cloudflare.com/ips/. Without it, a chain of
  proxies gives no client address, so everyone shares one set of sign-in,
  two-factor and password reset limits and the audit log records no address.
  Set it even for a single proxy, or a client can send its own
  `X-Forwarded-For` header and join that shared limit. Never list the
  addresses people connect from.
- Keep the container image up to date, and take regular database and photo
  backups (see [the install guide](https://docs.tagaris.co.uk/self-hosting) and
  [Backups and restore](https://docs.tagaris.co.uk/backups)).
- Encrypt offsite copies. A new S3 destination needs a backup passphrase; one
  saved on an earlier version without a passphrase keeps uploading plain
  archives until you set one under Application, Backups and save. Give each
  server its own bucket or prefix. Tagaris never deletes anything from the
  bucket, so set a lifecycle rule there to expire old archives.
- Restrict who can reach the database. It is not exposed outside the Compose
  network by default.

## Images and dependencies

Release images are built for linux/amd64 and linux/arm64. We track dependency
advisories with `npm audit` and update on a regular cadence. The container
images are scanned for known vulnerabilities before each release. No known
critical or high finding in the supported release's images affects a running
Tagaris. Scanners do flag
better-auth 1.6.23 for the advisories in the table below (one rated
critical). None of them affects Tagaris. From 2.6.2 the images leave out
development and build tools such as Playwright and tsx; the TypeScript
package is still present.

Advisories that scanners and `npm audit` report but that do not affect a
running Tagaris, because they are in optional parts of a library that Tagaris
does not enable:

| Advisory | Component | Why Tagaris is not affected |
| --- | --- | --- |
| GHSA-965c-763c-88jm (CVE-2026-114607) | better-auth Magic Link plugin | Tagaris does not use magic link sign-in. The emailed two-factor code is a different mechanism. |
| GHSA-r4xp-prcw-77qf | better-auth OAuth Proxy plugin | Tagaris does not use the OAuth proxy. |
| GHSA-q84f-53jg-9ppm | better-auth device authorisation plugin | Tagaris does not use device authorisation. |
| GHSA-44jh-23m7-hpcf | better-auth drizzle and kysely adapters | Tagaris uses the Prisma adapter. |

The better-auth plugins Tagaris enables are generic OAuth (single sign-on),
two-factor, the Expo plugin for the mobile app and the Next.js cookie helper,
with the Prisma adapter. The upgrade to the patched better-auth line is planned
for the next feature release, because it changes the single sign-on callback
path and needs compatibility work so that no customer has to change their
identity provider's configuration.
