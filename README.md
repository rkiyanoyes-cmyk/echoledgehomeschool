# Echo Ledge Homeschool

The boys' learning website: one front door for Reading Trail, Number Trail and World Explorer.

## The pages
| Address | What it is |
|---|---|
| `/` (index.html) | **Reading Trail**: tap your name, then do the day's three steps in order: 📖 Reading → 🔢 Number Trail → 🌎 World Explorer |
| `/world/` | **World Explorer**: geography and history map games (continents, oceans, US states, countries, animals, landmarks) |
| `/math/` | **Number Trail**: placeholder until it moves here |
| `/voice/` | Reading Trail's recorded voice (Heart voice + the grown-up's own letter-sound recordings) |
| `/world/audio/`, `/world/levels/` | World Explorer's voice clips and maps |

## Where the data goes
Everything is saved to the Google Sheet **"Reading Trail — Weekly Reading Assessment"** in the family Google Drive,
through the Reading Trail Google Apps Script (the web address in `RT_API`).

* One "report" tab for each child: one easy-to-read row per activity
  (Reading Trail sessions, Pip's lessons, speed drills, Read to Pip, Word of the day, reward games,
  World Explorer rounds, grown-up changes). The **About** tab explains every column.
* The older per-child tabs and the hidden `_data` tab hold the detailed record and saved progress. Don't edit `_data`.
* Read to Pip recordings stay on the computer they were made on (only the grades go to the Sheet).

## Reading Trail at a glance
* 5 minutes of UFLI (each boy's current lesson, set by a grown-up; mastery-paced) and spelling rules, then about 10 minutes of grammar
  (noun = person, place, thing or idea; verb = action word; adjective = describing word; prepositions; sentences),
  labelled with Common Core / Maine standards. 15 minutes of practice, 20 minutes in total.
* Word of the day (2+ syllables, from good children's books), Pip's lessons built from what each boy keeps missing,
  a 1-minute speed drill on mastered UFLI words, and a recorded, graded reading to Pip.
* One reward game (Balloon Pop, Star Catcher or Silly Story, the boy's choice) every 8–10 questions, played once each.
* Dyslexia-friendly Andika font throughout.

## Updating
The site files are built from the Reading Trail and World Explorer sources; publish by pushing to `main`.
