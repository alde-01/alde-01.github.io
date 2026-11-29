# Personal Portfolio Website

A responsive personal portfolio created for **CIT 240: Open Source Programming** using the vanilla web stack: HTML5, CSS3, and JavaScript.

## Features

- Semantic HTML5 structure for accessible, organized content
- Responsive layout using CSS Grid, Flexbox, and media queries
- Mobile navigation menu
- Smooth scrolling between page sections
- Light/dark theme toggle
- Interactive project category filter
- About, technical skills, projects, capstone showcase, and contact sections
- Ready for deployment with GitHub Pages

## Folder Structure

```text
portfolio/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    ├── profile.svg
    ├── project1.svg
    ├── project2.svg
    └── project3.svg
```

## Run Locally

1. Download or clone this repository.
2. Open the project folder.
3. Double-click `index.html` to open it in a browser.

No framework, package installation, or build command is required.

## Personalize Before Submission

Open `index.html` and replace the sample information:

- `Your Name` with your full name
- The sample biography, education, and career goal with your own details
- `youremail@example.com` with your email address
- `yourusername` in GitHub and LinkedIn links with your actual usernames
- The sample project titles, descriptions, technology tags, and repository/demo links with your actual projects
- Replace `assets/profile.svg` with your own profile photo if desired

Only list skills and projects that you can explain and demonstrate. If a project does not have a live demo, publish it first or clearly indicate that the demo is not yet available rather than linking to a broken page.

## Git and GitHub Setup

Create a **public** repository on GitHub. The guide recommends either:

- `yourusername.github.io` for a user site, or
- `portfolio` for a project site.

Then, from the portfolio folder, run:

```bash
git init
git add .
git commit -m "feat: initial portfolio build"
git branch -M main
git remote add origin https://github.com/yourusername/portfolio.git
git push -u origin main
```

Replace the remote URL with your own repository URL.

For a clear commit history, make meaningful commits as you work, for example:

```bash
git add index.html
git commit -m "feat: add semantic portfolio sections"

git add style.css
git commit -m "style: add responsive portfolio layout"

git add script.js
git commit -m "feat: add navigation and project filters"

git add README.md assets/
git commit -m "docs: add project documentation and assets"
```

Do not create fake or backdated commits. Make each commit when the corresponding work is completed.

## Deploy with GitHub Pages

1. Push the project files to your public GitHub repository.
2. Open the repository on GitHub.
3. Select **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then click **Save**.
6. Wait for GitHub Pages to finish publishing.
7. Open the URL shown in the Pages settings and test the site on desktop and mobile.

For a project repository named `portfolio`, the URL is usually:

`https://yourusername.github.io/portfolio/`

For a user repository named `yourusername.github.io`, the URL is usually:

`https://yourusername.github.io/`

## Testing Checklist

- [ ] All navigation links go to the correct sections.
- [ ] Mobile menu opens, closes, and works after selecting a link.
- [ ] Theme button switches between light and dark themes.
- [ ] Project filters show the correct cards.
- [ ] All images load.
- [ ] Email, GitHub, LinkedIn, source, and demo links are correct.
- [ ] The layout works on desktop, tablet, and mobile.
- [ ] The live GitHub Pages URL is publicly accessible.

## Technologies

HTML5 · CSS3 · Vanilla JavaScript · Git · GitHub · GitHub Pages
