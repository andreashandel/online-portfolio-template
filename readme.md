# Website and data analysis portfolio

This repository is a template to build a Quarto website that showcases your portfolio of modeling and data analysis exercises and small projects. 

## Where things are

| File or folder | What it contains |
| --- | --- |
| [`index.qmd`](index.qmd) | The portfolio home page. |
| [`aboutme.qmd`](aboutme.qmd) | Your introduction and background. |
| [`starter-analysis-exercise/`](starter-analysis-exercise/) | A placeholder exercise that shows where a portfolio entry goes. |
| [`_quarto.yml`](_quarto.yml) | Site title, navigation, GitHub link, and output settings. |
| [`styles.css`](styles.css) | Optional custom site styling. |
| [`docs/`](docs/) | The generated site that GitHub Pages serves. Edit the source files and render again to update it. |
| [`agents.md`](agents.md) and [`code-guidelines.md`](code-guidelines.md) | Guidance for using AI to learn and for writing readable, reproducible code. |

## Get started

1. On GitHub, choose **Use this template** to create your own repository, then
   clone it and open the repository folder in your editor. Install Quarto and
   the language and packages your exercises use, such as R and its packages.
2. Personalize `index.qmd` and `aboutme.qmd`. In `_quarto.yml`, update the site
   title and replace `URL-TO-THIS-REPOSITORY-HERE` with your repository URL.
3. To add a new portfolio project entry, a simple starting
   point is one folder per exercise, such as
   `example-entry/example-entry.qmd`. Write your explanation and analysis
   in that file, keep any small, shareable inputs with the exercise, and add the
   page under **Projects** in the navbar section of `_quarto.yml`.
4. From the repository root, run `quarto render`. Check the generated home page
   in `docs/index.html`, the navigation links, and the exercise output.
5. To publish, review the source files and generated output for anything you
   cannot share. Commit and push the source changes and the generated files in
   `docs/`. In your repository’s **Settings → Pages**, choose **Deploy from a
   branch**, then select `main` and `/docs`. Once the site is live, add its URL
   to your `readme.md` so visitors can find it from the repository.

For a walkthrough, see the course _Creating an online portfolio_ on the [MDS Tools website](https://andreashandel.github.io/mds-tools/).