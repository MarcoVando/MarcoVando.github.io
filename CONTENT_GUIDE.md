# Content Management Guide — MarcoVando.github.io

## Overview

Content on this site is managed through **Markdown files** and **BibTeX**, not by editing JavaScript. Adding a news post, project, or publication only requires copying a template, filling in details, and registering the file path where needed. The site then renders the content automatically.

## Adding a News Post

1. Copy `templates/news-template.md` to `_posts/your-post-name.md`
2. Edit the frontmatter (`title`, `date`, `image`) and body content
3. Add the file path to the `NEWS_FILES` array in `js/data.js`
4. Commit and push

## Adding a Project

1. Copy `templates/project-template.md` to `Projects/your-project.md`
2. Edit the frontmatter and body
3. Add the path to `PROJECTS_FILES` in `js/data.js`
4. Commit and push

## Adding a Publication

1. Copy the BibTeX entry from `templates/publication-template.bib`
2. Paste it into `my-pub.bib`
3. Fill in the fields (add `logo={...}` for a journal logo)
4. No JS changes needed — publications auto-load from `my-pub.bib`
5. Commit and push

## File Structure

```
MarcoVando.github.io/
├── _posts/                 # News posts (Markdown)
├── Projects/               # Project pages (Markdown)
├── templates/              # Content templates
│   ├── news-template.md
│   ├── project-template.md
│   └── publication-template.bib
├── js/
│   └── data.js             # NEWS_FILES / PROJECTS_FILES registries
├── my-pub.bib             # Publications (BibTeX)
├── images/                 # Images referenced by content
├── index.html
└── .nojekyll
```

## Templates

All content templates live in the `templates/` folder. Copy the relevant template before creating new content to ensure consistent frontmatter and formatting.

## Notes

- Paths are case-sensitive (`Projects/` not `projects/`)
- Use relative paths for images
- `.nojekyll` disables Jekyll processing
- News/projects render as carousels (most recent on the left)
- Publications are sorted by year descending
