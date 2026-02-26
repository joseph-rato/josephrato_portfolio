# Joseph Rato – Portfolio

A minimal GitHub Pages portfolio featuring my resume.

## Launch locally

### Option 1: Python (built-in)

```bash
# Python 3
python3 -m http.server 8000

# Then open http://localhost:8000 in your browser
```

### Option 2: Node.js (npx)

```bash
npx serve .

# Then open http://localhost:3000
```

### Option 3: VS Code / Cursor

1. Install the **Live Server** extension.
2. Right-click `index.html` → **Open with Live Server**.

---

## Deploy to GitHub Pages

1. **Push this repo to GitHub** (if not already):
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/josephrato_portfolio.git
   git add .
   git commit -m "Initial portfolio"
   git push -u origin main
   ```

2. **Enable GitHub Pages**:
   - Go to your repo on GitHub → **Settings** → **Pages**
   - Under **Source**, choose **Deploy from a branch**
   - Branch: `main` (or `master`), folder: `/ (root)`
   - Click **Save**

3. Your site will be live at:
   - `https://YOUR_USERNAME.github.io/josephrato_portfolio/`

---

## Adding more sections

Sections for About, Projects, and Contact are already in `index.html` as commented blocks. To add them:

1. Open `index.html`
2. Find the `<!-- Future sections -->` comment
3. Uncomment the sections you want (remove `<!--` and `-->` around each block)
4. Edit the content inside each section

Example – uncomment the About section:

```html
<section id="about">
  <h2>About</h2>
  <p>Your bio here.</p>
</section>
```

---

## Updating your resume

Replace `resume.pdf` in the project root with your new file. The links on the site will automatically use the updated PDF.

---

## Project structure

```
josephrato_portfolio/
├── index.html      # Main page
├── styles.css      # Styles
├── resume.pdf      # Your resume
├── .nojekyll       # Tells GitHub Pages to serve files as-is
└── README.md       # This file
```
