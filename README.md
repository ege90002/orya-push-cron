# Orya — push notifications watcher

Public scheduled workflow (every 5 minutes) that calls the Orya production endpoint
`/api/notifications/cron` (protected by the `CRON_SECRET` repository secret) to detect new
incoming crypto transactions and send Web Push notifications.

No secrets are stored in this repository; the cron secret lives in GitHub Actions secrets.
