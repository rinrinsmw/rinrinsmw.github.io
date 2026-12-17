# Publishing blog posts

The blog runs on [Jekyll](https://jekyllrb.com/), which GitHub Pages builds when you push to `main`. There is no public “write post” form on the site.

## Who can post

Only people with **write access** to [rinrinsmw/rinrinsmw.github.io](https://github.com/rinrinsmw/rinrinsmw.github.io) can add or edit posts (your GitHub account, unless you add collaborators). Visitors can read posts; they cannot publish.

## Add a post on GitHub (no local setup)

1. Open the repo on GitHub and go to **Add file → Create new file**.
2. Name the file:

   `_posts/YYYY-MM-DD-short-slug.md`

   Example: `_posts/2026-12-17-measuring-annotator-agreement.md`

3. Paste this at the top, then write your post in Markdown below:

   ```markdown
   ---
   title: Your post title
   slug: short-slug
   description: One sentence for search and link previews.
   ---

   Your first paragraph…
   ```

   `slug` becomes the URL: `https://rinrinsmw.github.io/blog/short-slug/`

4. **Commit directly to `main`**. The site usually updates within a few minutes.

## Add a post on your computer

```bash
cd /Users/rin/Downloads/portfolio-site
# create _posts/YYYY-MM-DD-slug.md as above
git add _posts/
git commit -m "Add post: your title"
git push
```

### Optional: preview before push

If you have Ruby:

```bash
bundle install
bundle exec jekyll serve
```

Open http://127.0.0.1:4000/blog/

## Drafts

Files in `_drafts/` are not published until moved into `_posts/` with a date in the filename.