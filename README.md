# Qup Recover – recover-online.com

The website for **Qup Recover**, a daily companion for recovery from substance use. It has the public pages, and the dashboard where a doctor or counsellor reads the data a patient has chosen to share.

[recover-online.com](https://recover-online.com) · [App Store](https://apps.apple.com/app/id6762452909) · [Google Play](https://play.google.com/store/apps/details?id=com.qupda.recover)

It is one of three parts:

| Repository | What it is |
| --- | --- |
| [recover_app](https://github.com/janegil-staff/recover_app) | The iPhone and Android app |
| **recover_next** (this one) | The website and the clinician dashboard |
| [recover_api](https://github.com/janegil-staff/recover_api) | The Node.js API both of them use |

## How sharing works

1. In the app, the patient taps Share and gets a six-digit code that works for ten minutes.
2. The clinician enters the code on the front page of recover-online.com.
3. The website checks the code with the API and opens the dashboard for that visit. The data stays in the browser tab and is gone when the tab is closed. There are no clinician accounts and nothing is stored on the website.

## The dashboard

- **Overview:** a calendar coloured by craving level, a wellness index with a sparkline, a year in pixels, monthly substances, medications and trends, and risk events.
- **Graphs:** mood and cravings over time, whether cravings lead or follow mood, sober streaks and how they compare, the mix of substances, day-of-week patterns, side effects, weight, and wellbeing on a radar chart, with key findings and comparison between periods.
- **Log:** every check-in on a timeline, with filters and detected events.
- **Medications** and **questionnaires** (GAD-7, PHQ-9, AUDIT, DAST-10, CAGE and readiness to change) with their scores.
- **Summary** with the advice the patient marked as relevant.
- **PDF export** of the whole report.
- Light and dark themes, in 11 languages.

The public pages are the landing page, a download page with the store links, the privacy policy and account deletion.

## Built with

Next.js (App Router) · React 19 · Recharts · a PDF report built in the browser

## Run it

```bash
npm install
npm run dev      # http://localhost:3000
```

| Setting | What it does |
| --- | --- |
| `API_URL` | The Recover API that checks share codes (defaults to the deployed API) |
| `SERVER_ACTIONS_ENCRYPTION_KEY` | Keeps server actions working across deployments |

## Project layout

```
src/app/page.js                   landing page and the share-code form
src/app/api/verify-code/          checks a code with the API
src/app/dashboard/                overview, graphs, log, medications, questionnaires, summary
src/components/dashboard/         calendar, charts, log, PDF export
src/app/download, privacy, delete-account
src/translations/                 texts for the website and dashboard
```

## License

© Qup DA. All rights reserved.
