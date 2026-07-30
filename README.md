# Dr. Panjabrao Deshmukh Polytechnic — Leave Management Portal

A leave application system for the Computer Engineering Department.
Lecturers submit leave applications with an alternate arrangement
(covering lecturer, class, theory/practical time) and admins review,
approve/reject, and export PDF reports.

Data is stored in Firebase (Firestore) under the `ad-leave` project, so
this works the same whether opened on desktop or mobile.

## Live link

Once GitHub Pages is enabled for this repository (see below), this
portal will be reachable at:

```
https://<your-github-username>.github.io/<repository-name>/
```

Share that link with lecturers — that's the only thing they need.

## Updating the portal later

Whenever the app needs a change:
1. Edit `index.html` directly on GitHub (click the file → pencil/edit
   icon → make changes → "Commit changes"), or replace it via
   "Add file → Upload files"
2. GitHub Pages automatically redeploys within about a minute — no
   need to re-share a new link or file with anyone

## Security note

This repository is public, which means anyone can view the page
source, including the Firebase project configuration. This is normal
and expected — Firebase web API keys are not secret. What *does*
matter is your Firestore **security rules** (Firebase console →
Firestore Database → Rules) — make sure these are locked down before
relying on this for real use, since a public link means literally
anyone on the internet can now reach this page.
