# Static Site Generator

A Python-based command-line tool that transforms Markdown files into a full HTML website using Jinja-style templating.

## Features

- **Markdown to HTML**: Recursively processes a directory of Markdown files and converts them to HTML.
- **Template Integration**: Injects content into a base HTML template.
- **Static Asset Management**: Automatically syncs images and CSS from a static directory to the public build folder.
- **Internal Linking**: Handles extraction of titles and link verification.

## How it Works

The program follows a specific build pipeline:
1. Deletes everything in the `docs` directory to ensure a clean build.
2. Copies all static assets (images, styles) from `static` to `docs`.
3. Starting at `content/`, it crawls every `.md` file.
4. Converts Markdown blocks (headers, lists, code blocks) into HTML tags.
5. Wraps the generated HTML in the `template.html` and writes the result to the destination.

## Getting Started

### Prerequisites
- Python 3.x installed on your machine.

### Usage
1. Place your Markdown files in the `/content` folder.
2. To preview locally, run:
   ```bash
   bash main.sh
   ```
   Then open `http://localhost:8888`.

3. Before publishing this project site on GitHub Pages, generate the output with:
   ```bash
   bash build.sh
   ```
   This sets the `/Static-Site-Generator/` base path required by the repository's Pages URL. Configure GitHub Pages to publish the `docs` directory, and include the regenerated `docs` output when deploying. Do not use `main.sh` to generate the published output; it is for local preview, where the site is served from the domain root.