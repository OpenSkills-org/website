# OpenSkills website

This repository contains the static website for [OpenSkills](https://www.openskills.org/).
It uses plain HTML, CSS and local SVG images. No build step or package installation is required.

## Preview locally

From the repository root, run the following command with Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8000/) and refresh after making changes.
Press Ctrl+C in the terminal to stop the server.

## Files

- `index.html` contains the home page.
- `projects/index.html` lists the projects.
- `projects/skillsbase/index.html` provides a pattern for individual project pages.
- `projects/catalogue/index.html` describes the Catalogue and links to its GitHub repository.
- `projects/smalltalk-webui/index.html` describes how a common object model could support development tools across Smalltalk dialects.
- `projects/codecities/index.html` describes how a three-dimensional city could represent a software system and its evolution.
- `css/style.css` controls layout, typography and printing.
- `images/Logo.svg` and `images/LogoO.svg` contain the original wordmark and favicon artwork.
- `CNAME` sets the GitHub Pages custom domain to `www.openskills.org`.
- The empty `.nojekyll` file disables Jekyll processing on GitHub Pages.
