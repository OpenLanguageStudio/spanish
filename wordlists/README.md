# Word lists

`a1.txt` to `b2.txt` are word forms a learner at each level is expected to know, one per line. The engine's check `OL-A26` counts the words of a page's tracks against the list for the page's level and the levels below it.

## Source

These are **frequency bands, not official CEFR lists**. The Plan curricular del Instituto Cervantes is "Reservados todos los derechos" and the other official lists carry no licence that lets us publish them, so none of them is used.

The lists are cut from hermitdave/FrequencyWords, https://github.com/hermitdave/FrequencyWords, Spanish, OpenSubtitles 2018 (content licensed CC BY-SA 4.0, the licence of this coursebook). Word forms are ranked by how often they occur in subtitles; the ranks below are the cut-offs of each level. The cleaning drops digits, most one-letter tokens, subtitle artefacts and common English words that run through the subtitle files.

Each level's file also holds every word that level's own pages teach: `{stack}` phrases (the first column of pack tables) and `ol-examples` boxes.

Band cut-offs (rank in the cleaned frequency list): A1 to rank 4500, A2 to rank 9000, B1 to rank 18000, B2 to rank 36000.

A1 also lists the letters of the alphabet (the course spells words aloud), the numbers to a hundred and the names, places, nationalities and days its tracks use, kept in `names.txt` (a source file for the build; the engine reads the level files only).

## Size

| Level | Words listed on the level |
|---|---|
| A1 | 5139 |
| A2 | 4299 |
| B1 | 8835 |
| B2 | 17895 |

## Rebuild

`lexctl wordlist build --language es --band a1=4500,a2=9000,b1=18000,b2=36000 --out wordlists` (Lex's tools).
