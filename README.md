# Mark Rainiel G. Laguilles — CIT 240 Portfolio

A responsive personal developer portfolio built with **HTML5, CSS3, and vanilla JavaScript**. It is designed for static hosting with GitHub Pages.

## Project structure

```text
cit240-portfolio/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    ├── profile-placeholder.svg
    └── project-placeholder.svg
```

## Features

- Semantic HTML5 sections and accessible navigation
- Responsive layouts using CSS Grid, Flexbox, and media queries
- Mobile navigation toggle with Escape-key support
- Smooth in-page scrolling and active-section navigation state
- Dark/light theme toggle (saved in local browser storage)
- Project category filters
- Reduced-motion preference support
- No framework or build step required

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local development server, you can use the **Live Server** extension in Visual Studio Code.

## Personalize before submission

Search for `TODO` in `index.html` and make these changes:

1. Replace `assets/profile-placeholder.svg` with your own photo. Update the `<img>` path and alt text.
2. Replace the three starter project cards with your **actual projects**. Add each project's title, purpose, your contribution, technologies, and results.
3. Replace the project screenshot placeholders with real screenshots saved in `assets/`.
4. Add a working GitHub repository URL and live demo URL for every project. Do not leave the starter links in your submitted version.
5. Replace `your.email@example.com` with your real contact email.
6. Replace the `#` GitHub and LinkedIn links with your real profile URLs. If you do not have a profile, remove that link.
7. Review the skills list. Remove optional skills marked with `*` unless they accurately describe your experience.
8. Update the CIT 240 learning milestones with your real coursework, open-source contributions, or capstone deliverables.

## Deploy with GitHub Pages

### 1. Create a public GitHub repository

Create a repository named `portfolio` (or `<your-github-username>.github.io` for a user site).

### 2. Push this project

Open a terminal in this project folder and run:

```bash
git init
git add .
git commit -m "feat: initial portfolio build"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
git push -u origin main
```

Replace `YOUR-USERNAME` and the repository URL with your own GitHub details.

### 3. Enable GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**.
5. Click **Save**.

### 4. Verify the website

Wait for the Pages deployment to finish. Your site will be available at:

- Project site: `https://YOUR-USERNAME.github.io/portfolio/`
- User site: `https://YOUR-USERNAME.github.io/`

Check the live page on desktop and mobile. Confirm that images, navigation, theme toggle, project filters, and all external links work.

## Suggested Git commit history

Use small, meaningful commits as you work. For example:

```bash
git add index.html
git commit -m "feat: add semantic portfolio structure"

git add style.css
git commit -m "style: build responsive dark portfolio layout"

git add script.js
git commit -m "feat: add navigation theme and project filters"

git add assets README.md
git commit -m "docs: add portfolio assets and deployment guide"
```

## Assignment checklist

- [x] Semantic HTML5: `header`, `nav`, `main`, `section`, `article`, `footer`
- [x] CSS Flexbox/Grid and responsive media queries
- [x] Vanilla JavaScript mobile menu
- [x] Smooth scrolling
- [x] Interactive theme toggle
- [x] Interactive project filter
- [x] Three project card templates
- [x] README and GitHub Pages instructions
- [ ] Replace starter screenshots with real profile and project media
- [ ] Add the public GitHub repository and live demo URLs for all projects
- [ ] Add real GitHub and LinkedIn profile URLs
- [ ] Push to a public GitHub repository
- [ ] Enable and verify GitHub Pages deployment

**Important:** The portfolio source is ready for GitHub Pages, but it is not yet fully submission-ready until you replace the clearly marked personal, project, screenshot, and URL placeholders with your real information.
