# ECE Labs: lab site template

Start a new lab site for [birzeit.me](https://birzeit.me) in an afternoon. This is the same setup
as the existing lab sites ([encs4110](https://encs4110.birzeit.me), [encs4101](https://encs4101.birzeit.me),
[encs5150](https://encs5150.birzeit.me), [encs5101](https://encs5101.birzeit.me)): a VitePress site
that works offline, with code listings that paste cleanly and its own link preview for every page.

You write the pages. The rest is handled for you:

- **Sidebar and Lab Overview**: built from the files in `experiments/` and `setup/`. Add a page and it appears, in order.
- **Link previews**: every experiment gets its own banner (lab code, experiment number and title, in the lab's colour) when the site builds, for WhatsApp, Telegram, Teams and search engines.
- **Favicon, app icons and site banner**: drawn from the lab's colour on the first build.
- **Home page**: filled from `lab.config.mts`.
- **Buttons on every experiment**: *Jump to the procedure* (the first section after Background) and *Lab manual (PDF)* once the manual is set in `lab.config.mts`.
- **Checklists**: a `<Checklist>` after the Activity and the Task turns a markdown list into boxes students tick. Ticks are saved in the browser, and *Clear all* resets the page for the next section on a shared lab PC.
- **Results tables**: wrap a markdown table in `<RecordTable>` and every empty cell becomes a box students type their measurements into. Values are saved in the browser, *Export CSV* downloads the filled table, and *Clear* empties that table only, after asking.
- **Math**: write equations in LaTeX, `$f_s / 2$` inline or a `$$ ... $$` block on its own lines. MathJax renders them at build time, so they work offline. A literal dollar sign in prose needs a backslash: `\$50`.
- **Pre-lab check**: a `<PreLabQuiz>` at the end of Background turns a numbered markdown list into questions students answer before the lab, with instant feedback: mark the right option with `[x]`, or give a number as `= 2500` (`+- 5` for a tolerance). A blockquote under a question explains the answer once it's found. Answers stay in the browser; nothing is graded or sent.
- **Board pinout**: set `pinout` in `lab.config.mts` and every experiment page gets a *Pinout* button, at the top and floating in the corner, that opens the board's pinout over the page, plus a Pinout link in the nav. Each board needs two drawings, `public/images/pinout/<key>-top.svg` and `<key>-bottom.svg`, made from the board's own pin and CAD data, and a full page at `setup/pinout.md`. Leave it `null` and nothing appears.
- **Checks**: every pull request is built and tested by the [shared pipeline](https://github.com/ECE-Birzeit/.github/blob/main/PIPELINE.md).
- **Deploys**: every push to `main` publishes the site with GitHub Pages. For the live check and rollback the other labs have, copy `deploy.yml` and `rollback.yml` from [encs4101](https://github.com/ECE-Birzeit/encs4101/tree/main/.github/workflows) and change the address in both.

## Start a new lab

1. On GitHub, click **Use this template → Create a new repository**. Name it after the course, in
   lower case (`encs3310`), under the **ECE-Birzeit** organisation.
2. Edit **`lab.config.mts`**: course code and name, the subdomain, the platform line, the lab's colour,
   the manual PDF (put it in `public/`), and the Downloads and Documentation links for the sidebar.
3. Replace the example pages:
   - `experiments/exp1-example.md` shows every part of a finished experiment page. Keep it open as a guide.
   - Copy `experiments/exp2-blank.md` for each experiment: `exp1-gpio.md`, `exp2-timers.md`, …
   - Put each tool's install guide in `setup/` and list them in `setup/index.md`.
4. In the repository's **Settings → Pages**, set **Source** to **GitHub Actions**, and set the custom
   domain to `encsXXXX.birzeit.me`. Ask the birzeit.me admin to add the DNS record and the lab's card
   to [birzeit.me](https://github.com/ECE-Birzeit/landing-page).

## Write locally

```bash
npm install
npm run dev        # http://localhost:5173, reloads as you edit
npm run build      # the site as it will be published, in .vitepress/dist
npm run preview    # serve that build
```

## Conventions

These keep every lab site the same, so students know their way around any of them.

| Path | What goes there |
| --- | --- |
| `experiments/expN-short-name.md` | One page per experiment. `N` orders it; the name becomes its address, `/experiments/expN-short-name`. Don't rename a published page: students bookmark and share these links. |
| `experiments/index.md` | The Lab Overview. Its cards are built automatically; write only the intro. |
| `setup/index.md` | The Setup Guide: which tool each experiment needs. |
| `setup/<tool>.md` | One page per tool or project type. `order:` in its front matter sets its place in the sidebar. |
| `snippets/` | Code included into pages with `<<< @/snippets/...`, so each listing is one file to fix. |
| `public/` | Images (`/screenshots/...`), the manual PDF, and your own `favicon.svg` or `og.png` if you don't want the generated ones. |

Front matter on an experiment page:

```yaml
---
title: GPIO and Interrupts          # the page title
short: GPIO and Interrupts          # optional, a shorter name for the sidebar
description: One line for the navigator and link previews
part: "Part 2: The board"           # optional, groups experiments in the sidebar
manual: "/ENCS0000-Manual.pdf#page=12"  # optional, the chapter the Lab manual button opens
---
```

Each experiment has the same sections, in this order: **Objectives**, **Background**, **Activity**
and **Task**. `experiments/exp1-example.md` shows each part:

- **Activity**: one working program, built in `### Step N` sections with all the code given, one
  snippet region per step. It ends with an Activity checklist, then collapsed boxes for *More to try*
  (one table), *The complete program* and *Common problems*.
- **Task**: builds on the Activity. A starter program with its TODO lines marked
  `// [!code highlight]`, a collapsed box with one hint box per TODO, and a Task checklist. It's
  graded by the TA: keep model solutions out of the repository.
- **Code**: name every pin, bit and value with a `#define` (`EQU` in assembly), so the code reads as
  what it does.
- **Keep it short**: anything that isn't needed to finish the Activity or the Task goes in a table
  or a collapsed box.

## How it works

| File | Role |
| --- | --- |
| `lab.config.mts` | Everything specific to this lab |
| `.vitepress/config.mts` | The site config, built from `lab.config.mts`; no need to edit |
| [`lab-core`](https://github.com/ECE-Birzeit/lab-core) | A package with what every lab site shares: the sidebar built from the pages, link-preview banners, offline support, "continue where you left off", the buttons, the Lab Overview cards and the pinout sheet |
| `scripts/brand.mts` | Draws the favicon, app icons and `og.png` before each build, only when they're missing |
| `.vitepress/theme/` | Puts the lab-core pieces on the page; `custom.css` for style changes, and the pre-lab check and results tables |

`package.json` pins the lab-core version, so shared code changes only when you update that line. To
improve something every lab uses, change it in lab-core and publish a release; its README has the
steps. Once a new lab is live, add it to the list in lab-core's `.github/workflows/test.yml`, so
changes there are tested with it.

## License

The written content is [CC BY 4.0](LICENSE); the code is [MIT](LICENSE-CODE).
