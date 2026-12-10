# Maintainer's Manual

How to edit, extend, publish and fork the California Water Quality Monitoring Atlas.

This manual is written for program staff, not web developers. You do not need to install anything to make most edits. If you can edit a Word document and follow a pattern, you can maintain this site.

- **Live site:** https://ggearheart.github.io/CA_WQ_Monitoring_Atlas/
- **Repository:** https://github.com/ggearheart/CA_WQ_Monitoring_Atlas

## Contents

1. [How the site works](#1-how-the-site-works)
2. [What is in the repository](#2-what-is-in-the-repository)
3. [Two ways to edit](#3-two-ways-to-edit)
4. [Common tasks](#4-common-tasks)
5. [Content rules](#5-content-rules)
6. [Publishing](#6-publishing)
7. [Forking: making your own copy](#7-forking-making-your-own-copy)
8. [Handing the atlas to a new owner](#8-handing-the-atlas-to-a-new-owner)
9. [Routine upkeep](#9-routine-upkeep)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. How the site works

The atlas is a set of plain web pages. There is no database, no build step and no software to run. Each page is one file. When a file changes on the `main` branch of the repository, GitHub Pages republishes the site within a minute or two.

Three shared files do the work that would otherwise be repeated on every page:

| File | What it does |
|---|---|
| `assets/atlas.css` | Colors, fonts and layout for every page, including dark mode. |
| `assets/atlas.js` | Builds the top navigation, the previous/next links and the footer on every page. Also draws the bar charts. |
| `assets/refs.js` | The single list of every reference the atlas cites. Pages point to a reference by a short key. |

Because of this, you never copy a navigation bar or a citation from page to page. You change it once and every page picks it up.

## 2. What is in the repository

```
index.html            The landing page (plate cards, data links, five-sentence summary)
plates/
  why.html            Plate I    Why Monitor
  council.html        Plate II   The Council (SB 1070)
  swamp.html          Plate III  SWAMP (AB 982)
  budget.html         Plate IV   Budget
  who-pays.html       Plate V    Who Pays
  benefits.html       Plate VI   Benefits
  risks.html          Plate VII  Risks
  priorities.html     Plate VIII Next Five Years
  sources.html        Reference list (built automatically from assets/refs.js)
assets/               The three shared files described above
sources/              Copies of the public documents the atlas was checked against
README.md             Short description of the project
MAINTAINING.md        This manual
.nojekyll             Tells GitHub Pages to serve the files as they are. Do not delete.
```

The `sources/` folder is an archive, not part of the website's pages. It holds the statutes, bill analyses, budget documents and reports that the statute and budget plates quote, as PDF plus extracted text. Keep it. When someone asks "where did that number come from," the answer is in there.

## 3. Two ways to edit

### Option A: edit in the browser (no installation)

Best for fixing wording, updating a number, or adding a reference.

1. Sign in to GitHub with an account that has write access to the repository.
2. Open the file you want to change, for example `plates/budget.html`.
3. Click the pencil icon (**Edit this file**) at the top right of the file.
4. Make your change.
5. Click **Commit changes**. Write a short message saying what you changed and why, for example "Update 2026-27 contract budget from enacted Budget Act."
6. Choose **Commit directly to the main branch** to publish at once, or **Create a new branch and start a pull request** if you want someone to review it first.

The live site updates a minute or two after the change reaches `main`.

### Option B: edit on your computer

Best for larger changes, new plates, or anything you want to see before it goes public.

1. Install [GitHub Desktop](https://desktop.github.com/) and a text editor such as [Visual Studio Code](https://code.visualstudio.com/).
2. In GitHub Desktop, choose **File > Clone repository** and pick this repository.
3. Edit the files in your text editor.
4. Preview the site locally. Open a terminal in the repository folder and run:

   ```bash
   python3 -m http.server 8000
   ```

   Then open http://localhost:8000 in a browser. Reload the page after each edit. Press Control-C in the terminal to stop.

   Opening `index.html` by double-clicking also works for a quick look.

5. In GitHub Desktop, review your changes, write a summary, click **Commit to main**, then **Push origin**.

### Which should I use?

| Change | Recommended |
|---|---|
| Fix a typo or reword a sentence | Browser |
| Update a dollar figure or date | Browser |
| Add or correct a reference | Browser |
| Update chart data | Either; preview locally if you can |
| Add a new plate | Computer, with local preview |
| Change colors or layout | Computer, with local preview |

## 4. Common tasks

### 4.1 Change text on a page

Open the plate's file and find the sentence. Text sits between tags such as `<p>` and `</p>`. Change the words and leave the tags alone.

A few characters must be typed in a special way inside these files:

| To show | Type |
|---|---|
| & | `&amp;` |
| < | `&lt;` |
| > | `&gt;` |

Section signs (§), dashes and curly quotes can be typed normally.

### 4.2 Update a number

Numbers often appear in more than one place: in a headline card, in a sentence, in a chart, and on the landing page. Before you commit, search the whole repository for the old value so you catch every copy.

- In the browser: press `/` on the repository page and type the number.
- In Visual Studio Code: **Edit > Find in Files**.

The figures most likely to change, and where they live:

| Figure | Where |
|---|---|
| SWAMP contract budget ($5.8 million, $2.2 million) | `plates/budget.html`, `plates/swamp.html`, `plates/who-pays.html`, `plates/priorities.html`, `plates/risks.html`, `index.html` |
| Inflation figures (66 percent, "about $10 million", "about one-fifth") | `plates/budget.html`, `index.html` |
| Fee fund size and fee revenue | `plates/budget.html`, `plates/who-pays.html` |
| Number of Monitoring Council workgroups and meeting status | `plates/council.html` |
| Project counts in the five-year priorities | `plates/priorities.html`, `index.html` |

### 4.3 Add or correct a reference

All references are in `assets/refs.js`. Each one looks like this:

```js
koski2020: { g: "Value of monitoring", s: "Koski et al. 2020", chk: "v", u: doi("10.1016/j.scitotenv.2020.138396"),
  f: "Koski V, Kotamäki N, ... (2020). The value of perfect and imperfect information in lake monitoring and management. <i>Science of the Total Environment</i> 726:138396." },
```

| Part | Meaning |
|---|---|
| `koski2020` | The key. Short, unique, no spaces. Pages use this to cite the reference. |
| `g` | The group heading it appears under on the Sources page. Use an existing group name exactly. |
| `s` | The short form shown in the text, such as "Koski et al. 2020". |
| `chk` | How it was checked. `"v"` means the finding was read in the source. `"p"` means the citation is confirmed but the finding was not read directly. See [Content rules](#5-content-rules). |
| `u` | The link. Use `doi("...")` for a DOI, or a full web address in quotes. Use `""` if there is no public link. |
| `f` | The full citation. Put the journal or report title inside `<i>` and `</i>`. |

To add one, copy an existing entry, paste it below, and change each part. Keep the comma at the end of the entry.

The Sources page rebuilds itself from this file. You do not edit `plates/sources.html` to add a reference.

If you create a new group name in `g`, also add it to the `order` list near the bottom of `plates/sources.html`, or the group will not appear.

### 4.4 Cite a reference in a plate

Put this where the citation should appear:

```html
<a data-ref="koski2020"></a>
```

Leave it empty. The page fills in the short form and links it to the Sources page. If the key is misspelled or missing, the page shows **[missing reference: key]** in red so the error is easy to spot.

### 4.5 Update a chart

Charts are drawn from short lists of numbers at the bottom of the plate, inside the `<script>` section.

**Budget buying power** (`plates/budget.html`). Two things to maintain each year:

- `cpi` is the list of U.S. Consumer Price Index annual averages. Add the new year and its value. The source is the Bureau of Labor Statistics, series CUUR0000SA0 (linked on the Sources page).
- The line beginning `const nominal =` sets the budget for each year. It currently reads: $2.2 million from 2025 on, $5.8 million before. If the budget changes again, this line needs a new condition. Ask for help if the pattern is not clear.

**Site visits** (`plates/budget.html`). `sv` is the list of SWAMP site visits per fiscal year, starting with 2012-13. Add the new year's count to the end. The source is the Water Boards Performance Report.

**Comparison bars** (`plates/budget.html` and `plates/swamp.html`). Each bar is one line:

```js
{ k: "SWAMP contract budget", sub: "2025-26", v: 2.2, lab: "$2.2 million", c: "var(--critical)" },
```

`k` is the label, `sub` is the smaller line under it, `v` is the number that sets the bar's length, `lab` is the text printed beside the bar, and `c` is an optional color. Change `v` and `lab` together.

### 4.6 Edit a table

Each table row is one `<tr>` line with a `<td>` for each column:

```html
<tr><td>8 · Santa Ana</td><td>What was lost in this region.</td></tr>
```

To add a row, copy an existing row and change the text. Keep the same number of `<td>` cells as the other rows in that table.

### 4.7 Add a new plate

1. **Copy an existing plate.** Duplicate the plate closest to what you need, for example `plates/priorities.html`, and give it a new short name such as `plates/groundwater.html`.
2. **Edit the new file.** Change the `<title>`, the plate number line (`<div class="plate-no">`), the `<h1>` heading and the content.
3. **Add it to the navigation.** In `assets/atlas.js`, add one line to the `PLATES` list at the top, in the position where it should appear:

   ```js
   ["plates/groundwater.html", "IX · Groundwater"],
   ```

   This adds it to the top navigation and to the previous/next links on every page.
4. **Add a card to the landing page.** In `index.html`, copy one of the `<a class="card" ...>` lines and change the link, plate number, title and description.
5. **Update the plate count.** In `index.html`, change "An atlas in eight plates".
6. **Add its sources** to `assets/refs.js` and cite them in the plate.
7. **Preview locally** before pushing.

To remove a plate, reverse these steps: delete the file, remove its line from `PLATES`, remove its card, and fix the count. Then search the other plates for links to it.

### 4.8 Use the page building blocks

Every plate is assembled from a small set of blocks. Copy the pattern you need from an existing plate.

| Block | What it looks like | Pattern to search for |
|---|---|---|
| Lede | The large introductory paragraph under the title | `class="lede"` |
| Headline numbers | A row of cards with one big number each | `class="card stat"` |
| Cards side by side | Two or more boxed panels | `class="two"` or `class="grid"` |
| Statute quote | Indented serif text with a citation line | `class="law"` |
| Table | Bordered table that scrolls sideways on phones | `class="tbl-scroll card"` |
| Source line | Small gray line under a section | `class="src"` |
| Callout | Paragraph with a colored bar on the left | `class="callout"` |
| Takeaway | The shaded box that closes each plate | `class="takeaway"` |
| Open items | Dashed box for figures still to be confirmed | `class="pending"` |

Every plate ends with a takeaway. Keep that habit: it is what a busy reader will remember.

### 4.9 Add a source document to the archive

When you cite a new public document, save a copy in `sources/` with a descriptive lowercase name, for example `swamp_review_2030.pdf`. If you can, save a text version beside it with the same name and a `.txt` ending, so the document can be searched.

Only public documents go in `sources/`. See the next section.

## 5. Content rules

These rules are what make the atlas trustworthy. Please keep them.

### Every figure has a source

Any number, date or quotation must be followed by a source line or an inline citation. If you cannot source it, do not publish it. If you believe it but cannot yet confirm it, put it in a dashed "open items" box and say so.

### Be honest about how each source was checked

The Sources page shows a green or amber dot beside each reference.

- **Green (`chk: "v"`):** someone read the specific finding in the paper's abstract or in the document itself.
- **Amber (`chk: "p"`):** the publication is real and correctly cited, but the finding was not read directly. Refer to these only in general terms. Do not attach a number to them.

Before adding a research paper, confirm it exists by opening its DOI or publisher page. Do not add a citation from memory or from another document's reference list without checking it.

### Quote statutes exactly

Text inside quotation marks or a statute quote block must match the source word for word. If you are summarizing, do not use quotation marks. The statute text is in `sources/`.

### This is a public website

Everything in the repository is visible to anyone, including the full history of every past version. Deleting something later does not remove it from the history.

- **Do not include** budget change proposals, the amount of any pending budget request, or the fact that a request is pending. The underlying history and data are public; the request is not.
- **Do not include** internal emails, draft documents, or anything marked confidential or deliberative.
- **Do not name individual staff.** Use roles and organizations: "Regional Water Board SWAMP coordinators," not a person's name. The same goes for email addresses and phone numbers.
- **Label drafts as drafts.** If a plate rests on a draft document or unconfirmed figures, say so in the plate header, as Plates IV and VIII do.

When in doubt, leave it out and ask.

### Say whose view it is

Where the atlas interprets instead of reporting, it says so, for example "This is the atlas's reading of the principles above, not adopted policy." Keep that distinction clear. The footer on every page states that the atlas is not an official State publication.

### Write for a decision maker

The audience is executives and board members who are not scientists.

- Short sentences. Plain words. Spell out an acronym the first time on each plate.
- Lead with the conclusion, then the evidence.
- Prefer a simple table or a single bar chart to a complex graphic.
- Give dollar figures in the dollars of their year, and say which year.

## 6. Publishing

GitHub Pages publishes the `main` branch automatically. There is no separate publish step.

| You do this | The site does this |
|---|---|
| Commit to `main` (browser or desktop) | Updates in one to two minutes |
| Commit to another branch | Nothing, until the branch is merged into `main` |
| Open a pull request | Nothing, until it is merged |

**To check that an update went through:** open the repository on GitHub and click the **Actions** tab. Each publish appears as a "pages build and deployment" run with a green check when it has finished. Then reload the live page. If you still see the old version, do a hard reload (Shift-reload) to clear your browser's saved copy.

**To review before publishing:** make the change on a branch, open a pull request, and ask a colleague to look at it. Merge when you both agree. This is the recommended path for anything beyond small corrections.

**To undo a change:** on GitHub, open the commit and choose **Revert**. This creates a new change that puts the files back. The site republishes automatically.

The Pages setting itself is under **Settings > Pages**: source "Deploy from a branch," branch `main`, folder `/ (root)`. It should not need to change.

## 7. Forking: making your own copy

A fork is your own copy of the repository under your own GitHub account or organization. Use one if you want to:

- adapt the atlas for another program, region or state,
- propose changes without having write access to this repository, or
- keep an independent version you control.

> **Check the license first.** This repository does not yet include a license file. Without one, others may view and fork it on GitHub, but they do not have clear permission to reuse or republish the content. If you plan to reuse it, ask the repository owner. Owners: see [section 8](#8-handing-the-atlas-to-a-new-owner).
>
> The files in `sources/` are public documents from their original publishers (the Legislature, the Water Boards, U.S. EPA and others). They are included for reference and remain subject to their original terms.

### 7.1 Make the fork

1. Sign in to GitHub.
2. Open https://github.com/ggearheart/CA_WQ_Monitoring_Atlas.
3. Click **Fork** at the top right.
4. Choose the account or organization that will own the copy. Keep or change the repository name.
5. Click **Create fork**.

### 7.2 Turn on the website for your fork

A fork does not publish a website until you enable it.

1. In your fork, go to **Settings > Pages**.
2. Under **Build and deployment**, set **Source** to "Deploy from a branch."
3. Set **Branch** to `main` and the folder to `/ (root)`. Click **Save**.
4. After a minute or two, your copy is live at `https://YOUR-ACCOUNT.github.io/YOUR-REPO-NAME/`.

All links inside the atlas are relative, so the pages work at the new address without changes.

### 7.3 Make it your own

If your fork will be a separate publication, change these so readers know whose it is:

| What | Where |
|---|---|
| Site name in the top bar | `assets/atlas.js`, the line containing `class="brand"` |
| Footer statement | `assets/atlas.js`, the line containing `footer class="site"` |
| Page titles | The `<title>` line near the top of each page |
| Landing page title, introduction and summary | `index.html` |
| Project description and links | `README.md` and the links at the top of this manual |

Please keep a line crediting the original atlas and linking back to it.

### 7.4 Keep your fork up to date

When the original repository changes, your fork does not change automatically.

- **In the browser:** open your fork. If it is behind, GitHub shows "This branch is N commits behind." Click **Sync fork**, then **Update branch**.
- **In GitHub Desktop:** choose **Branch > Merge into current branch**, pick `upstream/main`, then push.

If you and the original both changed the same lines, GitHub will report a conflict and ask you to choose which version to keep. Syncing often keeps conflicts small.

### 7.5 Send a change back

If you have corrected an error or added something the original atlas should have:

1. Make the change in your fork and commit it.
2. On your fork's page, click **Contribute > Open pull request**.
3. Describe what you changed and give the source for any new figure.
4. The atlas maintainers will review it and either merge it, ask a question, or explain why not.

If you only want to report a problem, you do not need a fork. Open an **Issue** on the original repository and describe it.

## 8. Handing the atlas to a new owner

The repository currently lives under a personal GitHub account. To keep it maintained over time, the owner has three options.

| Option | What happens | Effect on the web address |
|---|---|---|
| **Add collaborators** (Settings > Collaborators) | Named people can edit and publish. The owner's account still holds the repository. | No change |
| **Transfer the repository** (Settings > General > Danger Zone > Transfer) | Another account or organization becomes the owner. History, issues and settings move with it. | The address changes to the new owner's. GitHub redirects the repository page, but not the published website. Update any links you have shared. |
| **Let the new maintainers fork it** | They get an independent copy. The original stays where it is. | The fork has its own address. Two copies now exist. |

For a program that wants one lasting home, transferring to an organization account is the cleanest. After a transfer, check **Settings > Pages** in the new location and confirm the site is publishing.

Before handing over, the owner should also:

- **Decide on a license** and add a `LICENSE` file, so others know what they may reuse.
- **Review the open items** on Plate IV (Budget) and either resolve them or pass them on.
- **Introduce the new maintainers to this manual** and walk through one small edit together.

## 9. Routine upkeep

A short checklist. Once a year is enough for most of it; the budget items are worth doing when the state budget is enacted each summer.

**Each year**

- [ ] Update SWAMP's contract budget and staffing on Plate IV from the enacted Budget Act and program records.
- [ ] Add the new year's inflation figure to the `cpi` list and re-check the "buying power" statements.
- [ ] Add the new fiscal year's site visits from the Water Boards Performance Report.
- [ ] Update fee fund and fee revenue figures on Plates IV and V from the latest Water Quality Fees Report.
- [ ] Check the Monitoring Council's meeting status and workgroup count on Plate II.
- [ ] Review progress against the five-year priorities on Plate VIII.

**When something changes**

- [ ] A statute is amended: update the quotation, the summary table, and the copy in `sources/`.
- [ ] A new review or audit of SWAMP or the Council is published: add it to Plates II or III.
- [ ] A draft document the atlas cites is finalized: replace the draft reference and remove the "draft" label.
- [ ] An open item on Plate IV is resolved: move the figure into the plate and delete it from the dashed box.

**Twice a year**

- [ ] Click through the Sources page and confirm the links still open. Government web addresses change often. When one breaks, look for the document's new address or point to the copy in `sources/`.
- [ ] Read each plate once on a phone. Tables and charts should scroll or shrink, never spill off the screen.

## 10. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| My change is not on the live site | Publishing takes a minute or two, or your browser is showing a saved copy | Wait, then hard reload (Shift-reload). Check the **Actions** tab for a green check. |
| The Actions tab shows a red X | The publish failed | Click the run to read the message. Usually re-running it works. If not, check that `.nojekyll` still exists. |
| The top navigation and footer disappeared from every page | A typing error in `assets/atlas.js`, often a missing comma or quotation mark | Compare your edit with the lines around it. Revert the commit if you cannot find it. |
| Citations are blank, or the Sources page is empty | A typing error in `assets/refs.js`, often a missing comma at the end of an entry or an unclosed quotation mark | Check the entry you just added against its neighbors. |
| A citation shows **[missing reference: ...]** in red | The key in the plate does not match any key in `assets/refs.js` | Fix the spelling, or add the reference. |
| A new reference does not appear on the Sources page | Its group name (`g`) is new or misspelled | Use an existing group name exactly, or add the new one to the `order` list in `plates/sources.html`. |
| A chart is blank | A typing error in the numbers list at the bottom of that plate | Check for a missing comma or bracket in the list you edited. |
| A new plate is not in the navigation | It was not added to the `PLATES` list | Add its line in `assets/atlas.js`. |
| The page looks unstyled | The link to `atlas.css` is wrong, usually on a new page | Plates need `../assets/atlas.css` and `data-root="../"`. The landing page needs `assets/atlas.css` and `data-root=""`. |
| Odd characters such as â€" appear | The file was saved in the wrong text encoding | Re-save as UTF-8. Editing in the browser avoids this. |

**To see the exact error:** open the page in a browser, right-click, choose **Inspect**, and click the **Console** tab. A red message names the file and line with the problem.

**If you are stuck:** revert your last commit (section 6), which restores the working site, and then ask for help with the change.
