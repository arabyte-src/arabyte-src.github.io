# Arabella — Interactive personal portfolio

Open `index.html` in a browser, or run `python3 -m http.server 8000` and open `http://localhost:8000`. No package installation, accounts, backend, or database required.

## Features
- Seven curated projects, with category filters, search, reset, and accessible project-detail dialogs.
- Light/dark theme with local preference persistence, responsive layout, active section navigation and scroll progress.
- Optional public GitHub repository browser: click Load from GitHub to retrieve additional public repos, excluding already featured entries and the profile README. Sort by update date or name. The GitHub API requires internet access and may rate-limit anonymous requests. A link to all repositories is always available. No token required.
- KAKAN screenshot links, KENNY research scope and FIXIT team awards.

## Content notes
The three featured projects use previously provided project information. Four additional entries use previously identified repository names and descriptions; their current contents and availability could not be reverified. Diagrams are conceptual, not screenshots. GitHub metadata is not a claim of sole authorship. No private repos are loaded. LinkedIn/email are omitted until verified.

## Customize
All CSS, markup, and JavaScript are in `index.html`. Edit curated project cards and the `info` object together. Update the `known` set when adding cards to prevent duplicates in the live repository browser.

## Deploy
Upload `index.html` and this README to a GitHub Pages repository and enable Pages for the branch/root folder.
