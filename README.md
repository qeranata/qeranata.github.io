# Qeranata website

The site of Qeranata (ቀራናታ): https://qeranata.github.io

Plain HTML, CSS and a little JavaScript in one file. No framework, no build step, no cookies, no trackers. To look at it on your own computer, run `python3 -m http.server` in this folder and open http://localhost:8000.

## Files

- `index.html`: the whole page
- `img/`: pictures. `clip1.jpg` to `clip8.jpg` belong to the Shorts, `share.jpg` is the preview shown when the link is shared
- `fonts/`: Archivo and Noto Sans Ethiopic, both under the SIL Open Font License 1.1 (texts beside them)

## What changes often

Everything that changes stands together near the end of `index.html`:

- `LINKS`: addresses of the channels. An empty address hides the entry
- `NEWSLETTER`: address of the email sign-up form, once there is one
- `FILM` and `QUESTIONS`: the interview on the front page and the times of its questions
- `CLIPS`: the Shorts. A clip appears as soon as its YouTube ID is entered, or from the date behind it, if there is one
- `PROGS`: the six programmes

## Still open

- A postal address under Publisher

## Own domain

Settings, Pages, Custom domain. Afterwards replace `https://qeranata.github.io` by the new address everywhere in `index.html`.
