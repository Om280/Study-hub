# Study hub

A personal study site for six VIT B.Tech courses: Computation Structures (BACSE103), Structured and Object-Oriented Programming (BACSE104), Data Structures and Algorithms (BACSE105), Operating Systems (BACSE106), Discrete Mathematics and Linear Algebra (BAMAT205) and Engineering Physics (BAPHY105).

It has chapter notes, syllabus checklists with progress rings, spaced revision, flashcards, chapter quizzes, 61 CAT and FAT past papers with a timed exam mode, a daily streak and a focus timer.

It is a plain static site: one `index.html` plus JSON course packs. There is no build step and nothing to install.

## Layout

```
index.html          the whole app (HTML, CSS and JavaScript)
favicon.svg
content/            course packs, loaded by relative path at start-up
  BACSE103.json ... BAPHY105.json
  papers.json       past papers
```

## Run it locally

The JSON files are fetched, so open the site through a local server rather than double-clicking `index.html`:

```
npx serve .
```

or

```
python3 -m http.server 8000
```

Then open the address it prints (for example http://localhost:8000).

## Your progress

When the site runs on its own (Vercel, Cloudflare Pages, localhost), progress is saved in your browser's local storage. Use **Backup** in the header to export it and restore it on another device or browser. Clearing site data in the browser clears your progress, so export a backup now and then.

## Deploy on Vercel

1. Sign in at vercel.com and choose **Add New > Project**.
2. Import this GitHub repository.
3. Framework preset: **Other**. Leave the build command empty and set the output directory to `.` (the repository root).
4. Choose **Deploy**. Every push to the main branch redeploys the site.

## Deploy on Cloudflare Pages

1. In the Cloudflare dashboard, go to **Workers & Pages > Create > Pages > Connect to Git**.
2. Pick this repository.
3. Framework preset: **None**. Leave the build command empty and set the build output directory to `/`.
4. Choose **Save and Deploy**. Every push to the main branch redeploys the site.

## Updating content

Edit the JSON files in `content/` and push. Each course pack has `code`, `name`, `chapters`, `notes`, `cards`, `quiz` and `practice`; `papers.json` has `papers`, each with its `questions`.
