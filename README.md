# SafePlate: Bridging the Food Safety Gap

A web prototype that aims to move food safety inspections in Hyderabad from complaint-driven to preventive. Built for the Problem Solving in Engineering (PSE) course at Anurag University.

## The problem

- About 18% of food samples tested in India failed safety standards in FY26 (40,023 of 2,23,808).
- Hyderabad has close to 60,000 food outlets and about 6,000 raids a year.
- Most inspections happen only after someone falls ill.

## What it does

| User | Screen |
|---|---|
| Vendor | Registers with a licence, uploads daily photos in four slots, answers random checks, logs packaged items and expiry dates |
| Customer | Opens a shop's QR page, sees its hygiene score and leaves a yes/no hygiene review |
| Food safety officer | Sees outlets ranked by risk, rates photos, approves licences and records raid results |

All three feed one hygiene score from 0 to 100. Outlets below 40 are marked for a raid.

`camera.html` is a separate webcam demo. It takes timed photos and flags a covered, blocked or frozen camera.

## Run it

You need Python 3 and a modern browser.

```
python -m http.server 8000
```

Open http://localhost:8000. On Windows you can double-click `start.bat`; on Mac or Linux run `sh start.sh`.

The demo OTP is `1234`. "Reset sample data" restores the sample shops.

## Files

- `index.html`: project page
- `app.html`: vendor, customer and officer screens, with the scoring logic
- `camera.html`: kitchen camera demo
- `style.css`: shared styles

## Limitations

- OTP and GPS are simulated.
- Data is stored only in the browser. There is no backend yet.
- The sample shops are made up.
- AI hygiene detection is planned, not built.

## Next steps

- Train and test a hygiene detection model on open kitchen datasets
- Add a backend with a MySQL database
- Pilot with a college canteen and a few vendors

## Tools

HTML, CSS, JavaScript and [qrcodejs](https://github.com/davidshimjs/qrcodejs). Built with help from Claude (Anthropic).

## Sources

- Ministry of Health and Family Welfare reply to Parliament, FY26 (via NewKerala)
- NewsMeter, 5 April 2025 (GHMC food safety)
