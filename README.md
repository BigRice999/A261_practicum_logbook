# A261 Practicum E-Logbook

Web-based practicum logbook developed for recording and presenting internship activities.

## Main Features

- Student Information
- Practicum Progress Tracking
- Calendar View
- Weekly Timeline
- Daily Tasks
- Project Tasks

## Entry Categories

Each recorded day defaults to **Working day**. Use the category selector on an
entry card to mark it as a **Public holiday** or **Taking leave**; the card
changes to a pale blue or pale purple panel. Manual selections are saved in the
current browser.

To set a category for a new entry in the shared logbook, add a `category`
property to its object in `data/logbook.json`. Accepted values are
`working-day`, `public-holiday`, and `taking-leave`; omit the property for a
working day. Browser selections override the JSON category only in that
browser.

## Access

The website is publicly accessible for viewing.

Logbook records are maintained by the author through the GitHub repository.
