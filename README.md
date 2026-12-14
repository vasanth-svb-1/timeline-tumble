# Timeline Tumble

A timed, host-controlled timeline puzzle about placing mystery events in
chronological order. Each round challenges you to decide where a moment belongs
before the clock runs out.

The game is inspired by [WikiTrivia](https://wikitrivia.tomjwatson.com/) and
uses its publicly hosted deck JSON files by default. This is a standalone
implementation, not the WikiTrivia application.

## Features

- Configurable 5–120-second timer per mystery card (15 seconds by default).
- Host-selected placement on a chronological timeline.
- Correct placement earns 1 point; an incorrect placement or timeout earns 0.
- Revealed cards are inserted at their actual chronological position, even
  after an incorrect placement or timeout.
- Participant labels, time per card, cards per category, and category sources
  can be configured from the home screen.
- A category locks for the current competition as soon as it is selected.
- Scores, participant labels, category state, and settings are saved in the
  browser's `localStorage`.
- Cards are shuffled before each category round.
- A round progress bar and responsive layout keep the host oriented on large
  displays and smaller screens.

## Run locally

No build step or package installation is required. Serve the project directory
over HTTP:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>. The app fetches deck data from the public
internet at runtime. For an event with unreliable connectivity, download
compatible deck JSON files, serve them alongside the app, and update category
URLs in the host's **Category sources** editor.

## Project layout

```text
.
├── index.html       # App markup and client-side game logic
├── styles.css       # Standalone visual identity and responsive styles
├── assets/          # Local legacy assets; excluded from Git
├── README.md        # Project overview and run instructions
├── ATTRIBUTION.md   # Data source and asset review notes
└── .gitignore       # Common local/editor files to exclude from Git
```

This is intentionally a small, dependency-free static app. Keeping
`index.html` at the repository root makes it straightforward to serve locally
or deploy with a static hosting service. The current interface uses system
fonts and does not load the legacy logos or font files in `assets/`. Those
local-only assets are excluded from Git because their redistribution rights
haven’t been confirmed.

## Before publishing

- Review [ATTRIBUTION.md](./ATTRIBUTION.md) before adding any third-party
  assets to the public repository.
- Choose and add a project license only after confirming that the included
  assets and any third-party data permit the intended use. No project license
  is included yet.
- The default decks are hosted by the upstream WikiTrivia project; their
  availability and terms are controlled by that project.
- Check that the selected GitHub repository name and any desired domain or
  social handles are available. GitHub repository names are unique per owner,
  not globally.

## Name

**Timeline Tumble** presents the experience as a playful history puzzle rather
than a conventional quiz. The tagline is “Mix up the moments. Put history in
order.” A GitHub search returned no exact repository-name match for
`timeline-tumble` at the time of writing. Search did surface a similarly
worded `timeline.tumblenet.me` repository, so this is not a trademark, domain,
or broader web availability check.
