# Panagiotis Rigas — academic homepage

A lightweight static site for `https://prigas96.github.io/`. It uses plain HTML and CSS, so GitHub Pages can publish it directly without a build step.

## Publish

In the repository settings, open **Pages**, select **Deploy from a branch**, and choose the `main` branch with the `/ (root)` folder. After pushing, GitHub normally publishes the site within a few minutes.

## Update the site

- Edit biography, links, and publications in `index.html`.
- Put site images in `images/` and use relative paths such as `images/profile.jpg`.
- Add a publication by copying one `<article class="publication">…</article>` block and keeping the list in reverse chronological order.
- Link a project page only when it is public and complete.

Project pages should use one unique URL per paper, show the complete abstract in the HTML, and include Google Scholar citation metadata (`citation_title`, one `citation_author` tag per author, and `citation_publication_date`). If the PDF is hosted here, keep it in the same project subdirectory as the abstract page and add `citation_pdf_url`.
