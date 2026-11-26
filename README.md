# Khondoker Ittehadul Islam's Website (based on Haritz Puerto's Website, which is based on Martin Saveski's template)

## Updates guide
Change one of the files in `_data`, unless you are changing the look of the website.

### Adding a project
Create a Markdown file in `_projects/` (copy an existing one). The front matter feeds the
homepage card (`title`, `summary`, `thumbnail`, `topics`, `stack`, `order`) and the project
page header (`authors`, `affiliation`, `venue`, `context`, `links`, `bibtex`); the Markdown body
becomes the project page. Optional: `teaser` / `teaser_caption` to replace the top image, and
`figures` (a list of `src` + `caption`) to add paper figures below the text. Pages are generated
at `/projects/<file-name>/` with `_layouts/project.html`; styles live in `assets/css/projects.css`.

Test changes with:
```
jekyll serve
```

Push to the ML web directory:
```
rm -rf public_html
mkdir public_html
```
```
./__deploy.sh
```

More info on the [Media Lab wiki](http://wiki.media.mit.edu/view/Necsys/WebPagePersonal).


## External Libraries
- Framework: [Jekyll](http://jekyllrb.com/)
- CSS
  - [Skeleton](getskeleton.com)
  - Tabs: [Skeleton Tabs](https://github.com/nathancahill/skeleton-tabs)
  - Experience: [Timeline](https://codepen.io/NilsWe/pen/FemfK)
  - Icons: [Font Awesome](http://fontawesome.io/)
- JS
  - [Jquery (3.1.1)](https://jquery.com/)
# website-staging
