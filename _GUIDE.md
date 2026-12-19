# Website Manual: Workflow, Editing and Git

This is the complete manual for your Quarto personal website. Keep it open in VS Code
as a reference. To read it formatted, open this file and press **Cmd+Shift+V**.

- Live site: <https://noahnguyen0704.github.io/personal-website/>
- Repository: <https://github.com/noahnguyen0704/personal-website>
- On your Mac: `~/Documents/Personal Website/personal-website`

---

## Contents

1. [Quick reference card](#1-quick-reference-card)
2. [One-time setup](#2-one-time-setup)
3. [The everyday workflow](#3-the-everyday-workflow)
4. [What each file does](#4-what-each-file-does)
5. [How to change things](#5-how-to-change-things)
6. [Markdown cheat sheet](#6-markdown-cheat-sheet)
7. [Git explained](#7-git-explained)
8. [Merge conflicts, step by step](#8-merge-conflicts-step-by-step)
9. [Undoing mistakes](#9-undoing-mistakes)
10. [Publishing the website](#10-publishing-the-website)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Quick reference card

Every editing session, in this order:

```bash
cd ~/Documents/"Personal Website"/personal-website   # 1. go to the project
git pull                                              # 2. get the latest version
quarto preview                                        # 3. edit + watch live (Ctrl+C to stop)
git status                                            # 4. see what changed
git add .                                             # 5. stage all changes
git commit -m "Describe what you changed"             # 6. save a snapshot
git push                                              # 7. upload code to GitHub
quarto publish gh-pages                               # 8. update the live website
```

Steps 7 and 8 do different things:

- `git push` uploads your **source code** (the `.qmd` files) to the `main` branch.
- `quarto publish gh-pages` builds the **finished website** and uploads it to the
  `gh-pages` branch, which is what visitors see.

If you only push, the live site doesn't change. If you only publish, your code isn't
backed up. Do both.

---

## 2. One-time setup

You've done most of this already. It's listed here in case you set up a new computer.

1. Install **Git** (git-scm.com), **VS Code** (code.visualstudio.com) and **Quarto**
   (quarto.org/docs/get-started).
2. In VS Code, install the **Quarto** extension (Extensions icon → search "Quarto").
3. Tell Git who you are:

   ```bash
   git config --global user.name "Khanh Nam Nguyen"
   git config --global user.email "your-github-email@example.com"
   ```

4. Make Git easier to use. **Run these once; they prevent the problems you hit before:**

   ```bash
   git config --global core.editor "code --wait"   # commit messages open in VS Code, not vim
   git config --global pull.rebase false           # `git pull` merges (simpler than rebase)
   ```

   If `code` isn't found: open VS Code → **Cmd+Shift+P** →
   "Shell Command: Install 'code' command in PATH".

5. Clone the project (only if it isn't on your computer yet):

   ```bash
   cd ~/Documents
   git clone https://github.com/noahnguyen0704/personal-website.git
   ```

---

## 3. The everyday workflow

### Step 1: Open the project

In VS Code: **File → Open Folder… → `personal-website`**. Open the built-in terminal
with **Ctrl+`** (or **Terminal → New Terminal**). It starts in the project folder.

Check you're in the right folder: `ls` should show `_quarto.yml`. If it doesn't, Quarto
says *"is not a project"*.

### Step 2: Pull first

```bash
git pull
```

This downloads any changes made elsewhere (on GitHub's website, another computer, or
by Claude). **Always pull before you start editing.** It prevents most conflicts.

- `Already up to date.` → nothing new, carry on.
- `Fast-forward ...` → new changes downloaded, carry on.
- `CONFLICT ...` → see [section 8](#8-merge-conflicts-step-by-step).

### Step 3: Edit and preview

```bash
quarto preview
```

A browser tab opens at `http://localhost:XXXX`. Only you can see it. Every time you
save a file (**Cmd+S**), the page reloads. Stop the preview with **Ctrl+C** in the
terminal.

### Step 4: Review your changes

```bash
git status          # which files changed
git diff            # exactly which lines changed (press q to exit)
```

In VS Code, the **Source Control** icon (left sidebar, the branch symbol) shows the
same thing. Click a file to see before/after side by side.

### Step 5: Commit

```bash
git add .
git commit -m "Add internship at Company X"
```

Write messages that say **what** changed: "Update bio", "Add ML project",
"Fix typo in education". Avoid "Small change" or "stuff".

You can commit many times before pushing. Each commit is a save point you can go
back to.

### Step 6: Push

```bash
git push
```

If it says **rejected (fetch first)**, someone changed GitHub since you pulled.
Run `git pull`, then `git push` again.

### Step 7: Publish

```bash
quarto publish gh-pages
```

Wait 1–3 minutes, then reload the live site (**Cmd+Shift+R** to skip the cache).

---

## 4. What each file does

```
personal-website/
├── _quarto.yml            ← site settings: title, menu, links, footer, theme
├── styles.scss            ← colours, fonts, timeline & card design
├── index.qmd              ← Home page (About me)
├── projects.qmd           ← Projects page (auto-builds a grid from projects/)
├── projects/
│   ├── ml-classifier.qmd  ← one file = one project page + one card
│   └── ml-classifier.svg  ← that project's card picture
├── education.qmd          ← Education page
├── experience.qmd         ← Experience page
├── images/
│   └── profile.svg        ← your profile photo
├── README.md              ← short description of the repo (shown on GitHub)
├── _GUIDE.md              ← this manual (the _ keeps it off the website)
├── .gitignore             ← files Git should ignore (_site, .quarto)
└── _site/                 ← BUILT website (auto-generated, never edit, not in Git)
```

Rules worth knowing:

- Files and folders starting with `_` or `.` are **not** turned into pages.
- `.qmd` files become pages. The address is the file name: `education.qmd` →
  `.../education.html`.
- `_site/` is regenerated every time you preview or publish. Edits there are lost.
- File names are **case-sensitive** on the live site: `Me.JPG` ≠ `me.jpg`.
  Use lowercase names with dashes, no spaces: `my-photo.jpg`.

---

## 5. How to change things

After any change: save → check in `quarto preview` → commit → push → publish.

### 5.1 Your name, links and email (`_quarto.yml`)

```yaml
website:
  title: "Khanh Nam Nguyen"                 # top-left of every page
  navbar:
    right:
      - icon: github
        href: https://github.com/noahnguyen0704
      - icon: linkedin
        href: https://www.linkedin.com/in/YOUR-LINKEDIN
      - icon: envelope
        href: mailto:YOUR-EMAIL@example.com
  page-footer:
    left: "© 2026 Khanh Nam Nguyen"
```

Icon names come from **Bootstrap Icons** (icons.getbootstrap.com): for example
`github`, `linkedin`, `envelope`, `twitter-x`, `instagram`, `facebook`, `youtube`,
`file-earmark-pdf`. Use the name without the `bi-` prefix.

**YAML rules** (the format of `_quarto.yml` and the `---` blocks):

- Indentation uses **spaces, never tabs**, and must line up exactly.
- Always put a space after the colon: `title: "X"`, not `title:"X"`.
- Put text in quotes if it contains `:` or `#`.
- An error like `YAML Parse Error ... (_quarto.yml, 8:13)` means line 8, column 13.

### 5.2 Home page (`index.qmd`)

The top block (between `---`) controls the header area:

```yaml
---
title: "Khanh Nam Nguyen"
subtitle: "Statistics student · Data enthusiast"
image: images/profile.jpg
about:
  template: trestles          # layout; also try: jolla, solana, marquee, broadside
  image-shape: round          # round, rounded, rectangle
  links:
    - icon: github
      text: GitHub
      href: https://github.com/noahnguyen0704
---
```

Everything below the second `---` is normal Markdown: write your bio, interests and
skills there.

### 5.3 Profile photo

1. Copy your photo into the `images/` folder, named in lowercase like `profile.jpg`.
   A square photo looks best.
2. In `index.qmd`, change `image: images/profile.svg` to `image: images/profile.jpg`.
3. Optional: delete `images/profile.svg`.

### 5.4 CV button

Put your CV in the project's main folder named exactly `cv.pdf`. The CV button on the
Home page already links to it. To use another name, change `href: cv.pdf` in
`index.qmd`.

### 5.5 Add a project

1. Copy an existing project file in VS Code's file list (right-click → Copy, then
   Paste in the `projects/` folder) and rename it, for example
   `projects/weather-app.qmd`.
2. Edit its top block:

   ```yaml
   ---
   title: "Weather App"
   description: "One sentence shown on the card."
   date: "2026-10-01"                 # YYYY-MM-DD; cards are sorted newest first
   categories: [Python, Web]          # appear as tags + in the filter list
   image: "weather-app.png"           # card picture, in the same projects/ folder
   ---
   ```

3. Put a picture (a screenshot is ideal, roughly 16:9) at `projects/weather-app.png`.
   With no image, delete the `image:` line.
4. Write the body: overview, what you did, tech stack, links.

The card shows up on the Projects page automatically. You don't need to edit
`projects.qmd`.

**Remove a project:** delete its `.qmd` file (and its image).

**Link straight to GitHub instead of a project page:** in the project's top block, add

```yaml
href: https://github.com/noahnguyen0704/weather-app
```

### 5.6 Add an Education or Experience entry

Each entry is one block. Copy a whole block, from `::: {.timeline-item}` to its
matching `:::`, paste it where you want it (newest at the top), and edit:

```markdown
::: {.timeline-item}
[Jun 2026 – Present]{.date}

### Data Analyst Intern

[Company Name · Hanoi, Vietnam]{.meta}

- Built a dashboard that ...
- Automated a report, saving 5 hours a week

[Python]{.tag} [SQL]{.tag} [Tableau]{.tag}
:::
```

| Piece | What it does |
|---|---|
| `[...]{.date}` | blue date pill |
| `### ...` | job title or degree |
| `[...]{.meta}` | grey line (company/school, place) |
| `- ...` | bullet points |
| `[...]{.tag}` | small rounded skill tags (optional) |

**Keep the structure:** all entries must sit **inside** the outer
`::: {.timeline}` ... `:::` block, with a blank line between pieces. A missing or
extra `:::` breaks the layout.

**Certifications table** (`education.qmd`): add one row per line.

```markdown
| Certificate | Issuer | Year |
|---|---|---|
| Google Data Analytics | Coursera | 2025 |
```

### 5.7 Add a new page (for example "Blog" or "Contact")

1. Create `contact.qmd`:

   ```markdown
   ---
   title: "Contact"
   ---

   Email me at ...
   ```

2. Add it to the menu in `_quarto.yml` under `navbar: left:`:

   ```yaml
       - text: Contact
         href: contact.qmd
   ```

### 5.8 Change colours and fonts (`styles.scss`)

```scss
$primary: #2a6f97;   // main colour: navbar, links, timeline dots
```

Pick any colour code (search "color picker" online) and save. The theme is set in
`_quarto.yml`:

```yaml
format:
  html:
    theme:
      light: [cosmo, styles.scss]   # try: flatly, litera, lux, minty, journal
      dark: [darkly, styles.scss]   # the dark-mode toggle uses this
```

You can preview the themes at bootswatch.com.

### 5.9 Add an image or a link inside any page

```markdown
![A caption](images/my-picture.jpg){width=60%}

[Link text](https://example.com)
[Link to another page](projects.qmd)
```

---

## 6. Markdown cheat sheet

| You type | You get |
|---|---|
| `## Heading` / `### Smaller heading` | headings |
| `**bold**` / `*italic*` | **bold** / *italic* |
| `- item` | bullet list |
| `1. item` | numbered list |
| `[text](https://url)` | link |
| `![caption](images/pic.jpg)` | image |
| `` `code` `` | `code` |
| `> quote` | quotation |
| `---` on its own line (in the body) | horizontal line |
| two spaces at the end of a line | line break without a new paragraph |
| a blank line | new paragraph |

---

## 7. Git explained

### The big picture

```
 Your files ──git add──► Staging ──git commit──► Local history ──git push──► GitHub
 (editing)               (chosen               (saved snapshots           (online backup,
                          changes)              on your Mac)               shared copy)

 GitHub ──git pull──► your Mac   (download others' changes and combine them with yours)
```

- **Repository (repo):** the project folder plus its full history (hidden `.git` folder).
- **Commit:** a saved snapshot with a message. Your history is a chain of commits.
- **Branch:** a line of commits. You work on **`main`**. **`gh-pages`** holds the
  built website. Don't edit it by hand; `quarto publish` manages it.
- **Remote / origin:** the copy on GitHub.
- **Push:** send your commits to GitHub. **Pull:** fetch GitHub's commits and merge them
  into yours.

### Commands you'll use

| Command | What it does |
|---|---|
| `git status` | Shows the current branch, changed files, and ahead/behind GitHub. **Run it whenever you're unsure.** |
| `git pull` | Download and merge changes from GitHub |
| `git add .` | Stage all changed files |
| `git add index.qmd` | Stage one file only |
| `git commit -m "message"` | Save staged changes as a commit |
| `git push` | Upload commits to GitHub |
| `git diff` | Show unstaged line changes (`q` to quit) |
| `git log --oneline` | List commits, newest first (`q` to quit) |
| `git restore index.qmd` | Throw away unsaved edits to a file (see section 9) |

### Reading `git status`

| It says | Meaning | Do |
|---|---|---|
| `On branch main ... up to date` + `nothing to commit` | All good | Nothing |
| `Changes not staged for commit` | You edited files | `git add .` then commit |
| `Changes to be committed` | Staged, not committed yet | `git commit -m "..."` |
| `Your branch is ahead of 'origin/main' by N commits` | Commits not on GitHub yet | `git push` |
| `Your branch is behind ...` | GitHub has newer commits | `git pull` |
| `have diverged` | Both sides have new commits | `git pull`, then `git push` |
| `You have unmerged paths` | Conflict in progress | [Section 8](#8-merge-conflicts-step-by-step) |
| `rebase in progress` / `HEAD detached` | A rebase is paused | [Section 11](#11-troubleshooting) |

### Doing it in VS Code instead of the terminal

**Source Control** panel (left sidebar):

1. Changed files are listed. Click one to compare.
2. Type a message in the box at the top.
3. Click **Commit** (if it asks to stage all changes, click **Yes**/**Always**).
4. Click **Sync Changes**. This pulls and then pushes.

Publishing still needs the terminal: `quarto publish gh-pages`.

### Editing on GitHub's website

You can edit a file directly on github.com (open the file → pencil icon → **Commit
changes**). If you do, run `git pull` on your Mac **before** editing there again.

---

## 8. Merge conflicts, step by step

A conflict happens when the **same lines** were changed in two places (for example on
GitHub and on your Mac). Git can't guess which version to keep, so it asks you.

With `pull.rebase false` set (section 2), the steps are:

**1. Pull and see the conflict**

```bash
git pull
# CONFLICT (content): Merge conflict in _quarto.yml
```

**2. Open the file.** You'll see:

```
<<<<<<< HEAD
  title: "Your Mac's version"
=======
  title: "GitHub's version"
>>>>>>> 1a2b3c4
```

- Between `<<<<<<<` and `=======`: **your** version (Current).
- Between `=======` and `>>>>>>>`: **the incoming** version.

**3. Decide the final text.** Either click **Accept Current**, **Accept Incoming** or
**Accept Both** above the block in VS Code, or edit it by hand. **The result must
contain no `<<<<<<<`, `=======` or `>>>>>>>` lines.** Often you want parts of both:
type the correct final lines yourself and delete the rest.

**4. Check every marker is gone.** Press **Cmd+Shift+F** in VS Code and search for
`<<<<<<<`. You should get zero results. Then make sure the site still builds:

```bash
quarto preview
```

**5. Finish:**

```bash
git add .
git commit --no-edit        # completes the merge with the default message
git push
```

**Want to give up and go back to before the pull?**

```bash
git merge --abort
```

---

## 9. Undoing mistakes

| Situation | Command |
|---|---|
| I edited a file and want the last committed version back | `git restore index.qmd` (one file) or `git restore .` (everything). Your unsaved edits are **lost**. |
| I staged a file by accident (`git add`) | `git restore --staged index.qmd` |
| Typo in my last commit message (not pushed yet) | `git commit --amend -m "Better message"` |
| I forgot a file in my last commit (not pushed yet) | `git add file` then `git commit --amend --no-edit` |
| I pushed a commit and want to undo it | `git log --oneline` → copy its ID → `git revert <ID>` → `git push`. This adds a new commit that reverses the old one, which is safe. |
| I deleted a file by accident (not committed) | `git restore deleted-file.qmd` |
| A pull/merge went wrong | `git merge --abort` |
| A rebase went wrong | `git rebase --abort` |

**Don't use** `git push --force` or `git reset --hard` unless you understand exactly
what they do. They can permanently delete work.

---

## 10. Publishing the website

### How it works

```bash
quarto publish gh-pages
```

1. Builds the whole site into `_site/`.
2. Uploads `_site/` to the **`gh-pages`** branch on GitHub.
3. GitHub Pages serves that branch at
   <https://noahnguyen0704.github.io/personal-website/>.

The first time, Quarto may ask questions. Answer **Y**. It may also create
`_publish.yml`; commit that file.

### GitHub settings (one time, already done if your site loads)

- The repository must be **public** on a free GitHub plan
  (Settings → General → Danger Zone → Change visibility).
- **Settings → Pages:** Source **Deploy from a branch**, Branch **`gh-pages`**,
  folder **`/ (root)`**.

### Checking a deploy

- The repo's **Actions** tab shows "pages build and deployment". A green tick means
  it's live.
- Changes not showing? Wait 2–3 minutes and hard-refresh with **Cmd+Shift+R**.

### Optional: a shorter address

Rename the repo to `noahnguyen0704.github.io` (Settings → General). Then:

1. Set `site-url: "https://noahnguyen0704.github.io"` in `_quarto.yml`.
2. Update your local remote:
   `git remote set-url origin https://github.com/noahnguyen0704/noahnguyen0704.github.io.git`
3. Publish again. The site is then at `https://noahnguyen0704.github.io/`.

---

## 11. Troubleshooting

| Error / symptom | Cause | Fix |
|---|---|---|
| `ERROR: ... is not a project` | Terminal is in the wrong folder | `cd` into the folder that contains `_quarto.yml` (`ls` to check) |
| Preview shows "This is a Quarto website" with `1 + 1` | You're previewing a different (starter) project | Same as above |
| `YAML Parse Error ... (file, line:col)` | Bad indentation, tab, missing space after `:`, or leftover conflict markers | Go to that line and fix it; search for `<<<<<<<` |
| `! [rejected] main -> main (fetch first)` | GitHub has commits you don't have | `git pull`, then `git push` |
| `fatal: You are not currently on a branch` / `HEAD detached` | A rebase is paused or half-finished | `git rebase --abort` (or `git merge --abort`), then `git status` should say `On branch main` |
| `git pull` says `need to specify how to reconcile divergent branches` | Pull mode not set | `git config --global pull.rebase false`, then `git pull` |
| You're stuck in a black screen with `~` lines (vim) | Git opened the vim editor | Press **Esc**, type `:wq` and press Enter to save and exit (`:q!` exits without saving) |
| vim says `E45: 'readonly' option is set` | Leftover swap file | Esc → `:wq!` Enter. Afterwards: `rm -f .git/.COMMIT_EDITMSG.swp` |
| `nothing to commit, working tree clean` | Nothing changed since the last commit | Did you save the file (Cmd+S)? |
| Image doesn't show | Wrong path or wrong upper/lower case | Check the path from the page's folder, e.g. `images/me.jpg` |
| New page isn't in the menu | Not added to `navbar` | Add it in `_quarto.yml` (section 5.7) |
| Live site shows 404 | Pages not enabled, repo private, or deploy still running | Section 10 settings; check the Actions tab |
| Live site shows old content | You pushed but didn't publish, or browser cache | `quarto publish gh-pages`; Cmd+Shift+R |
| `Terminating existing preview server` | Another preview was still running | Harmless. The old one was closed. |

**When in doubt:** run `git status`, read what it says, and do what it suggests.
