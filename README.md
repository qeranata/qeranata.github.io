# Qeranata website

The site of Qeranata (ቀራናታ): https://qeranata.com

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

## Domain

qeranata.com is registered at Spaceship. The entries there, under Advanced DNS:

- four A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- one CNAME record for `www`: `qeranata.github.io`

On GitHub the domain is set under Settings, Pages, Custom domain. GitHub keeps it in the file `CNAME` in this folder, so that file has to stay.
