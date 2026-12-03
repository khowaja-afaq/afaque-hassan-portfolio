# Afaque Hassan — Design Portfolio

A static, single-page portfolio. The editable HTML, CSS, JavaScript and project gallery data are in `dist/index.html`. Images, project boards and films are in `dist/media/`.

## Run locally

From the repository root, run `python3 -m http.server 8000 --directory dist` and open http://localhost:8000. No package installation, build command, database or environment variables are required.

## GitHub and deployment

Extract the ZIP and commit the contents of this folder at the root of your GitHub repository. Include the entire tracked `dist/` directory. To deploy on Vercel, import that repository, select the Other framework preset, leave the build command empty and use `dist` as the output directory.

## Editing projects

Each Work card has a unique data-key that matches an entry in the projectdata JSON block. Its data-kind matches a category filter. Keep media paths relative to index.html. Each project entry contains its title, introduction, gallery pages and optional video and poster. The inquiry form opens the visitor’s email application. Consultation booking uses the external Calendly link.

Source snapshot: published portfolio version 10, commit 0294a45a8d572d465658ce8f9156fd25b5133243.
