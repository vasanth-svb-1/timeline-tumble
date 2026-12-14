# Attribution and asset review

## Upstream deck data

The default category URLs fetch JSON decks from
[tom-james-watson/wikitrivia](https://github.com/tom-james-watson/wikitrivia).
The app currently references these decks:

- Battles: `all-history-battles.json`
- Films: `all-entertainment-films.json`
- Music: `all-entertainment-music.json`
- Paintings: `all-art-paintings.json`
- Video games: `all-technology-video-games.json`
- Space: `all-engineering-space.json`

The URLs are configured in `index.html`. The deck content is hosted and
maintained upstream; review the upstream project's license and data terms before
redistributing deck files or relying on them for a public service.

## Included assets

The local `assets/` directory contains legacy event logos and font files. The
standalone interface does not load them, and `.gitignore` excludes them from
the public repository. No accompanying license or permission records were
present when this repository was prepared. Before adding any of these files,
identify their creators and applicable licenses or obtain permission. Do not
assume an asset may be redistributed just because it is in the working
directory.

| Files | Review required |
| --- | --- |
| `paradox-logo.png`, `saavan-logo.png`, `wyz-kids-logo.png` | Confirm event/organization approval and redistribution permission. |
| `Khand-Bold.ttf`, `Khand-Medium.ttf`, `Khand-Regular.ttf`, `Khand-SemiBold.ttf` | Verify the font license and include its required notice. |
| `KidsDreamDemoRegular.ttf`, `SamarkanNormal.ttf` | Identify the font authors and verify redistribution and web-embedding terms. |

If any files are later added, add verified creator and license details here and
include any required notices or license texts alongside them. Until the review
is complete, treat public redistribution of these files as unapproved.
