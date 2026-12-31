# xboard.github.io

[![pages-build-deployment](https://github.com/xboard/xboard.github.io/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/xboard/xboard.github.io/actions/workflows/pages/pages-build-deployment)

Personal Blog: https://xboard.github.io

# Installation

- install ruby >= 2.5.0
- install ruby gems
- finally install jekyll bundler

```bash
gem install jekyll bundler
```

# To serve locally:

```
bundle exec jekyll serve --livereload
```

# Preview the NovoLayout theme

The `NovoLayout` branch activates the Daily.dev-inspired theme. GitHub Pages
does not create a separate preview URL for each branch. To publish this branch,
open **Settings → Pages**, choose **Deploy from a branch**, select
`NovoLayout` and `/ (root)`, then save. After the `pages-build-deployment`
workflow succeeds, view the site at https://xboard.github.io/.

GitHub Pages uses the same site URL for the selected publishing branch, so
switching from `master` to `NovoLayout` changes the live site. To preview
without changing the live site, run the local preview command above while on
the `NovoLayout` branch.
