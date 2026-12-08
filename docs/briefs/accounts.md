# Brief: BaiGanio Account terms and privacy (legal)

> Status: APPROVED 2026-12-08. Copied from baiganio-platform `plans/accounts/brief-legal.md`. Do not edit it here.
> To change it, open an issue in `BaiGanio/baiganio-platform` (template "Change request").
> Master plan: baiganio-platform `plans/accounts/README.md` (private).
> Issues: BaiGanio/baiganio-platform#11, #14.
> This brief has all you need. You do not need the platform repo.

## Goal

One terms page and one privacy notice for the BaiGanio Account (the shared Keycloak sign-in).
Every BaiGanio app links to them. Keycloak shows them at sign-up.

## Facts

| Item | Value |
|---|---|
| Repo | `BaiGanio/legal`, public, GitHub Pages |
| Terms | `https://baiganio.github.io/legal/terms` |
| Privacy | `https://baiganio.github.io/legal/privacy` |
| Controller | the owner, as a person. Contact `privacy@baiganio.io` |
| Minimum age | 16 |
| Versions | Git history. A change in the terms bumps a version on the page. |

## The privacy notice must say

- What the account keeps: email (also the username), optional first and last name, password hash,
  2FA data, login events (kept 30 days), terms acceptance time.
- Where: Keycloak on a Raspberry Pi at home (Bulgaria), nightly backup.
- Processors: Cloudflare (tunnel, DNS), SendGrid (email checks and resets; Brevo later).
- Social login sources, when they are on: GitHub, Google.
- How to see, change and delete the account: the app profile page or the Keycloak Account Console.
- BGAPI keeps a small profile keyed by the account id and deletes it when the account is deleted.
- An app that keeps more data has its own short notice.

## Works when

1. Both URLs answer 200 and have no tracking scripts.
2. The Keycloak sign-up terms step and the login footer link both URLs.
3. A legal check of the text is done before sign-up goes live.
