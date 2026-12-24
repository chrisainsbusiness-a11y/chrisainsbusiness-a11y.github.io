# Updating your website

1. Open your website folder on your computer (the one with `chrisainsbusiness-a11y.github.io.Rproj`).
2. Copy everything from this zip into it, replacing `_quarto.yml`, `index.qmd`, `about.qmd` and `styles.css`, and adding the `projects` folder.
3. Open the `.Rproj` file in RStudio. Read through `index.qmd`, `about.qmd` and `projects/llm-heuristics-biases.qmd`, adjust anything you want, and add your email on the About page if you want one.
4. In RStudio's **Terminal** tab, run:

       quarto publish gh-pages

   Answer **Y** when it asks to publish. It renders the site and updates the `gh-pages` branch, which is what your website shows.
5. Wait a minute, then visit https://chrisainsbusiness-a11y.github.io

To keep the source files on GitHub too, upload the changed files to the **main** branch (Add file → Upload files), or commit and push them from RStudio's Git tab.

The project page links to `https://github.com/chrisainsbusiness-a11y/llm-heuristics-biases`, so create that repository too (see GITHUB_SETUP.md in the paper's repository zip), or remove that link.
