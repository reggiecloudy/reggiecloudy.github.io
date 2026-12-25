# DevDan — static technical blog

A plain HTML/CSS/JavaScript website. There is no WordPress installation, database, dependency installation, or application build step. GitHub Pages serves the files directly.

## Local development

1. Work in the `redesign` branch until you are ready to publish.
2. Open the repository in VS Code: `code .`
3. Serve the repository root (do not open pages with `file://` as links are rooted at the website):

   ```powershell
   python -m http.server 8000
   ```

4. Visit http://localhost:8000/ and http://localhost:8000/blog/. Stop the server with Ctrl+C.

## Write a new article

The only authoring requirement is PowerShell (built into Windows). Run this from the repository root:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\new-article.ps1 -Title "Understanding Azure Networking" -Category "Cloud" -Summary "An introduction to Azure virtual networks."
```

Optional cover image: copy an image into `assets/images/` and add `-Image "assets/images/azure-networking.png"` to the command. Use `-Slug` to choose the URL or `-Date yyyy-MM-dd` to use a particular publication date.

The script creates `understanding-azure-networking/index.html`, adds the article to `articles.json`, updates the homepage and archive cards, legacy category pages, sitemap and RSS feed, and opens the HTML in VS Code if available. Edit the page between `ARTICLE CONTENT START` and `ARTICLE CONTENT END`. Write paragraphs, headings, links, lists, images, code snippets, and other ordinary HTML. Do not publish placeholders. Example:

```html
<p>Today I explored Azure virtual networks.</p>
<h2>What is a virtual network?</h2>
<p>Write the explanation here.</p>
<figure>
  <img src="/assets/images/azure-networking.png" alt="Network diagram" loading="lazy">
  <figcaption>Describe the diagram.</figcaption>
</figure>
```

To update the title, summary, date, category or cover for an existing article, edit its HTML and corresponding entry in `articles.json`, then run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\update-index.ps1
```

This only refreshes article listing cards and metadata feeds; it never converts or overwrites your article content. You can also edit HTML files manually. For a new entry, use the script to maintain the catalog and indexes automatically.

## Version control and deployment

GitHub repository: https://github.com/reggiecloudy/reggiecloudy.github.io

Production branch: main

Test all changes locally before publishing.

    git add -A
    git commit -m "Update website"
    git push origin main

GitHub Pages automatically publishes changes from main.


## Structure

- `index.html`, `blog/index.html`, `about/index.html`: site pages
- Article slug folders: original article URLs, each containing readable HTML
- `assets/css/site.css`: shared site styling
- `assets/js/site.js`: optional blog search and category filtering (no JavaScript required to read posts)
- `assets/images/`: new article images
- `wp-content/uploads/`: referenced original media only (no WordPress code), keeping existing image URLs working
- `articles.json`: editable article catalog
- `templates/article.html`: reusable article scaffold
- `scripts/`: two local PowerShell helpers
- `category/`, `page/2/`, `feed/`: old navigation endpoints retained for compatibility

All 11 source articles were migrated; existing text, dates, inline images, image captions, and links preserved. The original About text was retained. WordPress sharing widgets, theme assets, plugins, JavaScript libraries, and API exports were removed. Unreferenced media files are not included, but remain recoverable from Git history and the source backup. Old pagination now leads to the complete archive. The category label “Beginning-in-Networking” is displayed with spaces and “CCNA-Prep” as “CCNA Prep”.

