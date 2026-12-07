# MkDocs

MkDocs turns a folder of Markdown files into a website. You write the pages in plain text, and it takes care of the menus, the search box and the styling. This site is built with it, using the [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme: that's where the purple look and the tabs along the top come from.

The full documentation is at [mkdocs.org](https://www.mkdocs.org).

## Installing

```shell
pip install mkdocs-material
```

This installs MkDocs itself along with the theme.

> **Heads-up:** Material for MkDocs reaches end of life on May 5, 2027. It keeps getting critical fixes and security updates until then. Its successor, [Zensical](https://zensical.org/), comes from the same team and works with an existing `mkdocs.yml`; see their [migration guide](https://zensical.org/docs/compatibility/mkdocs/migration/).

## Commands

| Command | What it does |
|---------|--------------|
| `mkdocs serve` | Starts a local preview at `http://127.0.0.1:8000`. Every time you save a file, the page in the browser reloads by itself. |
| `mkdocs build` | Builds the finished site, as plain HTML, into `site/`. |
| `mkdocs build --strict` | Same, but stops on any warning, like a link to a page that doesn't exist. Worth running before publishing. |
| `mkdocs gh-deploy` | Builds the site and pushes it to the `gh-pages` branch, which GitHub Pages serves to the world. |
| `mkdocs new my-project` | Creates a new project with a starter `mkdocs.yml` and `docs/index.md`. |
| `mkdocs -h` | Prints the help. |

## Project layout

This is how this repository is laid out:

```text
mkdocs.yml        # the configuration: site name, theme, and the menu (nav)
docs/
    index.md      # the home page
    Git.md        # every other .md file becomes a page...
    SysAdmin/     # ...and folders group pages together
    images/       # pictures, the logo and the favicon
site/             # the built site, made by mkdocs build (never edit it by hand)
```

## Adding a page

Create a Markdown file in `docs/`, for example `docs/SysAdmin/zsh.md`, and start it with a `# Title` heading: that heading becomes the page's name in the menu.

Then add it to the `nav:` list in `mkdocs.yml`, where you want it to appear:

```yaml
nav:
  - SysAdmin:
      - SysAdmin/Arch.md
      - SysAdmin/zsh.md
```

Skip this step and the page still gets built, but it won't show up in the menu, which is easy to miss.

To link from one page to another, point at the `.md` file with a relative path, like `[the Git page](Git.md)`, or at a heading on it, like `[Remotes](Git.md#remotes)`. MkDocs turns these into the right URLs, and warns you when the target doesn't exist. A heading's anchor is its text in lowercase, with spaces turned into hyphens.

## Extras worth switching on

Material comes with a set of Markdown extensions that this site doesn't use yet. Three of them are worth adding to `mkdocs.yml`:

```yaml
markdown_extensions:
  - admonition             # coloured note and warning boxes
  - pymdownx.highlight     # syntax highlighting in code blocks
  - pymdownx.superfences   # code blocks inside lists and notes
```

The last one fixes a quirk of plain MkDocs: without it, a code block placed inside a numbered list or a quote doesn't render properly.

With `admonition` switched on, this:

```markdown
!!! warning "Careful"
    This wipes the whole disk.
```

turns into a proper orange warning box, instead of the plain quotes these pages use for now.
