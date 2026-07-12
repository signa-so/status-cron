# status-cron

Triggers the synthetic checks for [status.signa.so](https://status.signa.so) every 5 minutes.

GitHub Actions on public repos have free unlimited minutes, and Vercel Hobby crons are daily-only — so this repo exists purely to schedule the `/api/check` probe. The probe itself runs on Vercel (outside Signa's AWS infrastructure, traveling the same path a customer does).

The bearer token lives in the `STATUS_CRON_SECRET` repo secret.
