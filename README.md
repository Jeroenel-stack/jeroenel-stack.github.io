# Jiro Altamera portfolio

Live at **https://jeroenel-stack.github.io**

A portfolio that plays like a fighting game. Projects are bouts, jobs are punched time cards, and the final boss is a punch clock guarding 486 internship hours. The letter O in the name is a record you can scratch. Right under it stands Jiro himself in 3D, made from one photo, who turns into concrete, lightning and manga ink.

- With blood: https://jeroenel-stack.github.io
- Without blood: https://jeroenel-stack.github.io/clean (also has its own link preview, so use this one for recruiters)

It is plain HTML, CSS and JavaScript. There is no build step.

## Run it on your computer

The page loads its sound files with `fetch`, so open it through a small local server instead of double-clicking the file:

```
python -m http.server 8000
```

Then go to http://localhost:8000.

## Change it

| What | Where |
| --- | --- |
| Text, jobs, contact details | `index.html` |
| Fighters, quiz questions, tech stack | the lists at the top of the script in `index.html` |
| Pictures | `img/` |
| The 3D portrait | `img/me/`: `b-*` is the black suit, `w-*` the white suit used when the blood is off. Names and lines are in `FORMS` in `index.html` |
| Demo videos | `video/`, and their covers `img/p-*.webp` |
| Beat, scratches and sound effects | `audio/` (`me.mp3` belongs to the 3D portrait) |

Every push to `main` updates the live site after a minute or two.

## Fonts

Climate Crisis, Archivo and VT323, all under the SIL Open Font License. The license texts are in `fonts/`.
