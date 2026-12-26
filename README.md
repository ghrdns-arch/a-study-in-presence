# A Study in Presence — Vol. 01

A vertical cinematic film and a responsive interactive exhibition website built from the two original portrait uploads.

## Included
- `index.html` — responsive single-page exhibition website
- `assets/portrait-01.jpg`, `assets/portrait-02.jpg` — cropped working copies (black screenshot borders removed)
- `assets/original-upload-01.jpg`, `assets/original-upload-02.jpg` — original uploads retained
- `assets/A_Study_in_Presence_Cinematic.mp4` — 20-second vertical film (silent)

## Preview locally
Open `index.html` in a modern browser. For best results, use a local server:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Publish free with GitHub Pages
1. Sign in to GitHub and create a new **Public** repository, e.g. `a-study-in-presence`.
2. Upload the contents of this folder (not the parent folder) to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your site URL will appear on that Pages screen.

## Put it online using GitHub from a computer
```bash
git init
git add .
git commit -m "Create A Study in Presence"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/a-study-in-presence.git
git push -u origin main
```
Then enable GitHub Pages as described above.

## Video notes
The MP4 is intentionally silent so you can choose music without licensing surprises. Add a licensed instrumental track in CapCut, VN, or another editor before posting. Suggested mood: restrained cinematic jazz, dark ambient, or soft orchestral. Keep the music low and avoid lyrics so the typography remains the focus.

## Editing
- Change text and section copy in `index.html`.
- Replace the two `portrait-*.jpg` files in `assets/` to change the gallery imagery.
- Replace the MP4 in `assets/` to update the embedded film.
- Keep file names unchanged unless you also update the paths in `index.html`.

## Privacy
The site is static. It does not collect form submissions, run analytics, or require a backend. Anyone with the published link can view the images and video, so publish only if you are comfortable making these portraits public.
