# Panem Field Journal — Chapter 1 prototype

This static prototype keeps the story text and page-specific activities inside `index.html`. Character sprites live in `public/sprites/`; the left panel shows only characters assigned to the current scene. Students can click a sprite to open and save personal notes for that character. Each page has its own activity. The reader uses a Verdana/Arial font with compact paragraph spacing and browser read-aloud controls that highlight spoken words.

## Run and publish

Open `index.html` through a static web server, for example `python -m http.server 8000`, then visit `http://localhost:8000`. To publish, commit `index.html`, the `public/sprites/` folder, and this README to a repository and select the root folder in GitHub Pages settings. No build step or extra chapter file is needed.

## Progress and save codes

Drafts and progress save in browser local storage. “Save code” copies a portable code to the clipboard so a student can bring it to another device or a TA. This prototype has no central teacher dashboard; a TA needs the student's code to load and review their work.

Only publish the supplied novel text in a location approved for your classroom license.
