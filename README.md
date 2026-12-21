# Hong Xu — personal website

Static academic site for teaching, research, and related work. Layout follows the spirit of [svivek.com](https://svivek.com/).

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub Pages

This repo is set up for project Pages at:

`https://HeavenlyBerserker.github.io/website2026/`

1. Push to `main`.
2. On GitHub: **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Branch: `main`, folder: `/ (root)`.
5. Save.

## Structure

```
index.html
teaching.html
research.html / projects.html / publications.html / contact.html
courses/
  comp141-s27/     COMP 141 sections 02 and 03 (Spring 2027)
  data486-s27/     DATA 486 course site (Spring 2027)
  comp141-f26/     COMP 141 course site (Fall 2026)
  comp322-f26/     COMP 322 course site (Fall 2026)
css/
```

Course sites live under `courses/<code>-<term>/` (e.g. `comp141-f26`) so they
share this GitHub Pages deploy. Teaching links point there. Add materials,
syllabus PDFs, and calendar rows inside each course folder as the semester
develops.

Directories whose names start with `hidden` are ignored by Git at any depth.
Private materials live in `instructor-course-material/`, a separate checkout of the private
`course-materials` repository. Its layout mirrors this site: course planning
is under `instructor-course-material/courses/<course>/`. Private COMP 322 materials are organized
under `instructor-course-material/courses/comp322-f26/projects/`, `labs/`, and `references/`.
Exam PDFs, answer keys, and LaTeX sources are under each course's private
`exams/` folder. Commit and push that repository independently.
The public repository ignores the entire directory, so it is not included in
GitHub Pages deployments. A local HTTP server can still serve ignored files,
so Git ignore rules are not access controls.
