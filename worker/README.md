# Vampire DonationAlerts Worker

Server-side backend for the Blood OBS donation bar. It uses a separate Worker, D1 database, Durable Object and OAuth application. The old sparkling-rice-c3e1 Worker remains untouched.

## What it does

- DonationAlerts Authorization Code OAuth through a normal browser.
- Server-side OAuth callback at /oauth/callback; OBS is not involved in sign-in.
- AES-GCM encryption of Access/Refresh Tokens stored in D1.
- Separate owner-panel session and unique key for each OBS widget.
- DonationAlerts Centrifugo/WebSocket listener in a Durable Object.
- Duplicate protection by (account_id, donation_id).
- Public state API and live WebSocket for the personal widget URL.

## Resources

- Worker: vampire-donations
- D1: vampire-donations-db
- D1 binding: DB
- Durable Object binding: LISTENER
- Durable Object class: DonationAlertsListener
- Panel: https://charmeeck.github.io/vampire-donation-widget/admin.html

## Cloudflare secrets

Add these as Secrets in Worker → Settings → Variables and Secrets:

- DA_CLIENT_SECRET — Client Secret of the new DonationAlerts OAuth app.
- APP_ENCRYPTION_KEY — Base64 value made from 32 random bytes.
- INTERNAL_SECRET — long random value used for internal Worker/DO communication.

DA_CLIENT_ID is a public variable in wrangler.toml. Never put Client Secret, tokens or encryption keys in GitHub, HTML or OBS.

## OAuth

Register the callback URL in the new DonationAlerts OAuth app:

https://vampire-donations.charmwizard.workers.dev/oauth/callback

Scopes:
- oauth-user-show
- oauth-donation-subscribe

## Deploy

Use Cloudflare Workers Builds:

- Repository: Charmeeck/vampire-donation-widget
- Branch: main
- Root directory: worker
- Build command: npm install
- Deploy command: npm run deploy

Create the D1 database vampire-donations-db first, paste its ID into wrangler.toml and set DA_CLIENT_ID to the new OAuth app Client ID. The deploy script applies D1 migrations then deploys the Worker.

Health check:
https://vampire-donations.charmwizard.workers.dev/health
