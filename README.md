# Deutsch A1 Academy 🇩🇪

A responsive Arabic/German learning web app for beginners preparing for A1-level German exams.

## Included in this first build
- Responsive dashboard and mobile navigation
- Ten structured A1 lesson outlines with vocabulary and grammar notes
- Searchable vocabulary library with personal mastery tracking
- A1 grammar reference table
- Interactive multiple-choice quiz with explanations and saved best score
- Listening practice using browser German text-to-speech where supported
- Exam skills overview for Lesen, Hören, Schreiben and Sprechen
- Progress tracking saved locally in the browser
- Dark/light appearance preference

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Publish with GitHub Pages
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for GitHub Pages to publish the site.

## Learning content and exam notice
All practice questions and learning examples in this repository are original learning materials designed around general A1 skills. This is not an official Goethe-Institut or telc product and does not reproduce official exam papers. Always check the official exam providers for current exam specifications:
- Goethe-Institut: https://www.goethe.de/en/spr/prf/ueb/pa1.html
- telc: https://www.telc.net/

## Technical notes
Progress is stored in the browser's localStorage on the device. Listening playback uses the browser's speech synthesis engine; voice availability depends on the device and browser.