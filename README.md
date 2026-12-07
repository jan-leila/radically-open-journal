# Radically Open Journal

A Pebble app for keeping an RO-DBT diary card. The watch asks the questions at
the end of each day; the phone keeps the history and turns it into spreadsheets.

## What it does

- **Daily survey on the watch.** One question per screen. Up and Down change
  the answer, Select moves on, Back goes to the previous question.
  - Ratings run from 0 to 5 in steps of 0.5. They start at the value from the
    latest day you entered, or at 2.5 if there is none.
  - Yes/No questions toggle with Up or Down and start at the answer from the
    latest day you entered, or No.
- **Questions.** Three are always asked: urge to commit suicide (0-5), taken
  prescribed meds (yes/no), other drugs & alcohol (yes/no). After that come two
  sections you fill in yourself from the settings page on the phone:
  *Thoughts, Sensations, Emotions* and *Social Signaling* (up to 24 questions
  between them, each either a 0-5 rating or yes/no). A question can be moved to
  the other category and keeps its past answers. Every item, the three daily
  ones included, can have a description to remind you what it means to you; it
  is shown on the settings page and in a key under the report.
- **Reminder.** At the time you pick the watch buzzes and offers Snooze (Up),
  Start (Select) or Ignore (Down). If nobody answers within two minutes it
  snoozes by itself, up to three times. It uses the watch's wakeup alarm, so it
  works with the phone out of range.
- **Reports.** The settings page builds a report for any week, or for the
  entire dataset. **Save .xlsx** writes a spreadsheet laid out like the paper
  RO diary card ("DiaryCard (print this)"): one card per week with MON-SUN down
  the side, the questions grouped under their category in settings order, and
  a key with the item descriptions underneath. It prints landscape, one week per page.
  On Android the Pebble app has to handle the download for this to work (the
  Gravel fork's `settings-page-downloads` branch does). **Copy for
  spreadsheet** copies the same data as plain rows (a category row, a question
  row, one row per day) to paste into any spreadsheet.

A card filled in before 4am counts for the previous day, so snoozing past
midnight does not put the entry on the wrong date.

**Missed days.** On the home screen, Up steps back through the last 30 days and
Down comes forward again; Select fills in the day shown. The home screen says
whether each day is filled in. The watch only keeps the answers of the latest
day, so opening today's card again edits it, while opening an older filled-in
day starts it over (pre-filled from the latest day) and replaces it on save.

## Building

```sh
nix-shell                            # pebble.nix pinned with npins (see shell.nix)
pebble sdk install 4.9.169           # once; newer SDKs need pebble-tool >= 5.1
pebble build                         # -> build/radically-open-journal.pbw
pebble install --emulator basalt     # or aplite, chalk, diorite, emery, flint, gabbro
```

## Releasing and installing

Pushing to the `release` branch runs `.github/workflows/release.yml`, which
builds the app and publishes `radically-open-journal-v<version>.pbw` as a GitHub
release (version from `package.json`). Open that file on the phone to install
it. After a release, the workflow bumps the version on `main`; if the version
on `release` is already published, the run stops without building.

```sh
git push origin main:release
```

To work on the settings page, open `config/index.html` in a browser. Outside the
phone app it loads sample data and Save only shows what would be stored.

## How it fits together

| Path | Role |
| --- | --- |
| `src/c/main.c` | App start-up and the home screen |
| `src/c/survey.c` | The question screens and the "Saved" screen |
| `src/c/reminder.c` | Wakeup scheduling and the reminder screen |
| `src/c/comm.c` | Messages to and from the phone |
| `src/c/data.c` | Watch storage and date helpers |
| `src/c/ui.c` | Shared drawing helpers |
| `src/pkjs/index.js` | Phone side: stores history and settings, syncs the watch |
| `config/index.html` | Settings and reports page shown in the phone app |

The phone holds the full history (in the Pebble app's storage for this
watchapp). The watch keeps only the question list, the latest day's entry, which recent
days are filled in, and up to
ten entries it has not yet managed to hand over, which it sends the next time
the app is opened with the phone connected. Nothing is sent to any server: the
settings page is bundled into the app (`wscript` embeds `config/index.html` at
build time) and reports are generated on the phone.

Removing a question keeps its past answers; it still gets a column, in its
last category, in any report covering days that have answers for it. A question's answer type cannot
be changed after it is saved, for the same reason. Remove it and add a new one.
