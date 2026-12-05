# Mindful Money Tracker

A personal budget tracker based on the Mindful Money Tracker budget sheet: income, the four
buckets (Needs, Goals, Wants, Giving back) against your target percentages, saving goals,
an emergency fund, recurring bills you tick off each month, a monthly plan for every
expense item (plan vs actual, with warnings at 80% and when over), bank SMS / statement
import, and a year in review.

## Use it

- **Android app:** download `MindfulMoneyTracker.apk` from the
  [Latest Android app release](https://github.com/fahad86-lgtm/mindful-money-tracker/releases/tag/apk-latest)
  on your phone and open it. Android will ask you to allow installs from your browser the first time.

## Your data

Everything you enter is stored **only on the device you enter it on**. Nothing is sent to
GitHub or anywhere else. To move data between your phone and laptop, or to keep it safe,
use **Setup → Backup → Download backup file**, then **Restore from file** on the other device.
Never commit a backup file to this repository: the repository is public.

## How it's built

- `www/` — the whole app (one HTML file) plus offline support and icons.
- `.github/workflows/android.yml` — wraps `www/` in an Android app with Capacitor and
  publishes the APK to the `apk-latest` release on every change.
