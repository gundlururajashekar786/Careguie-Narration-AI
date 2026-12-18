# CareGuide Voice

A voice assistant website for five Hyderabad-region hospitals: Vijaya Health Care, Apollo Hospitals (Jubilee Hills), Medicare Hospital (L B Nagar), NIMS (Punjagutta) and AIIMS (Bibinagar).

## Run it
1. Keep the four files in one folder.
2. Open `index.html` in Google Chrome or Microsoft Edge.
3. Click a hospital on the left.
4. Click **Start narration** to hear the assistant read the hospital's details.
5. Click **Stop narration** at any time to stop.

Internet is needed only to display the map. Speech uses your browser's built-in voices.

## Files
| File | Purpose |
|---|---|
| index.html | The website, narration script and map |
| requirements.md | Functional and non-functional requirements |
| readme.md | This file |
| tasks.md | Task list and roadmap |

## Editing hospital data
Open `index.html` and find the `HOSPITALS` array in the script section. Each hospital has `address`, `hours`, `opd`, `emergency`, `phone`, `tel`, `notes` and a map search text `q`. Change the values and the narration script updates automatically.

## Important
Hours and phone numbers come from public listings and can change. Always call the hospital to confirm. In an emergency, dial 112.
