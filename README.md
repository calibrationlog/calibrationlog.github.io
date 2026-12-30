# Calibration Log

The gauge calibration register for small machine shops. Every instrument, its last calibration, its interval, and the date it is next due, on one screen, offline, on an Android phone.

- Website and download: https://calibrationlog.github.io
- Free Excel version of the same register: https://calibrationlog.github.io/template
- Calibration due date calculator: https://calibrationlog.github.io/calculator.html

## What this repository holds

The static site for the app: the landing page, the free template page, the due date calculator, and two guides.

| File | What it is |
| --- | --- |
| `index.html` | Landing page |
| `template.html` | The free Excel template page |
| `Calibration-Log-Template.xlsx` | The template itself, four sheets, due dates calculated |
| `calculator.html` | Calibration due date calculator, runs in the browser |
| `calibration-interval.html` | Guide: how often calipers and micrometers should be calibrated |
| `iso-9001-calibration-records.html` | Guide: what calibration records ISO 9001 requires |
| `icon.svg` | App icon and favicon |

## The app

Android, offline, no account and no subscription. It stores the last calibration date and the interval, computes the due date, marks each gauge overdue, due soon or OK against an alert window the shop sets, and keeps one certificate per gauge as a PDF or a photo. It does not request the internet permission, so the register stays on the phone.

It deliberately does not send reminders and does not keep a history of past calibrations. If you need those, a spreadsheet or a laboratory system is the better tool.

## License

The site content and the Excel template are free to use and share. The Android app is a paid product, $50 once, sold on Payhip.
