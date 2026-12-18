# Medication helper

A large-print medication helper for a phone, tablet or computer, with profiles for each person and pet.

- **Today**: doses grouped by Morning, Afternoon, Evening and Bedtime, with a big "Mark as taken" button and undo.
- **My medicines**: add a medicine by taking a photo of the label or by typing it in. Pill colour pictures, refill warnings, side effects, and a check of all of one person's medicines together.
- **Print chart**: a weekly checkbox chart for the fridge.
- **Backup**: save everything to a file and restore it on another device.

## Two ways to run it

`index.html` is the whole app. It works out which mode it is in when it opens.

| | Free web app (any web host) | Claude page |
|---|---|---|
| Needs a Claude account | No | Yes |
| Where data is saved | On that device only. Use Backup to move it | Shared between devices |
| Photo reading | Text recognition on the device (Tesseract.js). Every field must be checked | Claude reads the label |
| Side effects and interactions | Official label text from openFDA | Claude's summary of the FDA labels |
| Works offline | Yes, after the first visit (except openFDA lookups and the first photo read) | No |
| Install to home screen | Yes | No |

To host the free version, serve these files from any HTTPS static host (GitHub Pages, Netlify, Cloudflare Pages): `index.html`, `sw.js`, `manifest.webmanifest`, `icon-*.png`.

Always follow the directions from the doctor or pharmacist. This is a reminder helper, not medical advice.
