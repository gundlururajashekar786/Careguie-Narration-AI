# CareGuide Voice – Requirements

## Goal
A voice assistant website that narrates real, publicly listed information about five hospitals in the Hyderabad region and shows each hospital's location on a map.

## Hospitals covered
1. Vijaya Health Care, Kummariguda, Secunderabad 500003
2. Apollo Hospitals, Jubilee Hills 500033
3. Medicare Hospital, L B Nagar 500074 (name is shared by several hospitals; this entry is the L B Nagar one)
4. NIMS (Nizam's Institute of Medical Sciences), Punjagutta 500082
5. AIIMS Bibinagar, Yadadri Bhuvanagiri district 508126

## Functional requirements
- FR1: The user selects one of the five hospitals from a list.
- FR2: A **Start narration** button reads an AI-assistant script aloud using the browser's text-to-speech.
- FR3: A **Stop narration** button immediately stops speech and resets the page state.
- FR4: The script text is shown on screen and the sentence being spoken is highlighted.
- FR5: Each hospital shows address, hours, OPD timings, emergency information, phone number and notes.
- FR6: An embedded map shows the hospital location, with an **Open in Google Maps** link and a **Call hospital** link.
- FR7: The user can choose a narration voice; Indian English voices are listed first when available.
- FR8: Switching hospitals stops any narration in progress.

## Non-functional requirements
- Runs offline except for the map; no build step, no API key, one HTML file.
- Works in current Chrome and Edge (Web Speech API `speechSynthesis`).
- Responsive layout, keyboard focus visible, light and dark colour schemes, reduced-motion respected.
- A visible disclaimer states that hours and phone numbers must be confirmed by calling, and that 112 is the emergency number.

## Data notes
- Data was compiled on 18 December 2026 from public directories and hospital pages. It is not an official feed.
- Vijaya Health Care has conflicting phone numbers across directories; the page lists the most commonly repeated one and mentions the others.
- AIIMS Bibinagar changed OPD registration timings from 1 August 2026.
- Nothing on the page is medical advice. No patient data is collected.
