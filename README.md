Fiverr Portfolio Site
A single-page, bilingual (English/German) portfolio site — showcasing IT support & networking, web/software development, AI solutions, and AI film/video production. Dark, AI-themed design. Everything lives in one index.html file, no build tools needed.

This guide walks through setting it up from scratch on GitHub and publishing it with GitHub Pages, plus how to push updates afterward.
1. Get a local folder with the files
Put index.html and this README.md in a folder on your computer, e.g. portfolio/.
2. Turn it into a git repository
Open a terminal (PowerShell, Git Bash, etc.) in that folder and run:

git init

git add .

git commit -m "Initial commit"

git branch -M main

If this is your first time using git on this machine, set your identity first:

git config --global user.name "Your Name"

git config --global user.email "you@example.com"
3. Create the repository on GitHub
Go to github.com/new.
Pick a name — use <your-username>.github.io if you want the site at the root of your GitHub domain, or any other name (e.g. portfolio) if you're fine with a /repo-name/ path.
Choose Public, don't add a README/gitignore (you already have files locally), then Create repository.
4. Connect and push
GitHub shows you a remote URL after creating the repo. Connect it and push:

git remote add origin https://github.com/<your-username>/<repo-name>.git

git push -u origin main

(If a remote called origin already exists — e.g. you cloned instead of running git init — use git remote set-url origin <url> instead of add.)
5. Enable GitHub Pages
In the repo, go to Settings → Pages.
Under "Build and deployment", set Source to Deploy from a branch, branch main, folder / (root).
Save. Check the Actions tab for the build; once it's green, the site is live at:
https://<your-username>.github.io/<repo-name>/ (normal repo), or
https://<your-username>.github.io/ (if the repo is named <your-username>.github.io)
6. Update the site later
Any time you edit index.html (or any file), push the change and Pages rebuilds automatically:

git add .

git commit -m "describe what changed"

git push

The live site updates within a minute or two — no need to touch the Pages settings again.
Before you publish — fill these in
Open index.html and search for these placeholders:

href="#" on the "Hire me on Fiverr" and "View Fiverr Profile" buttons → replace with your actual Fiverr gig/profile URL.
href="https://github.com/" in the contact section → replace with your GitHub profile URL.
The Portfolio cards → replace the sample projects with your real ones (add links if you have them).
The contact email → already set; change if you'd rather use a different address.
Customizing
Everything is in one file (index.html) — HTML, CSS, and JS are inline, so there's nothing else to install or build.
Language toggle (EN/DE) is handled with data-lang="en" / data-lang="de" attributes; edit both versions of any text you change so the toggle keeps working.
Colors/theme live in the :root CSS variables near the top of the <style> block (--accent, --accent2, --accent3, --bg, etc.) if you want to adjust the palette later.
Service cards, portfolio cards, and process steps are plain HTML blocks — copy/paste a .card, .pf-card, or .step block to add more.
Formatting the code in VS Code
Open index.html in VS Code and press Shift + Alt + F to auto-format the whole file (built-in formatter, no extension needed). Select a chunk first if you only want to format that part.

