# How to Write and Publish New Posts

This document explains how to create, preview, and publish new posts to your Hugo-based blog hosted on Cloudflare Pages. Follow these steps whenever you want to add new content.

---

## 1. Go to the project directory

From Terminal:

    cd /Users/hhoffman/Projects/BLOG/my-blog

(Optional) Make sure you're up to date:

    git status
    git pull

---

## 2. Create a new post

Use Hugo’s built-in tool:

    hugo new posts/my-new-post.md

This creates:

    content/posts/my-new-post.md

You can also manually create files in `content/posts/` if you prefer full control.

---

## 3. Edit the post

Open the post in your editor, for example:

    code content/posts/my-new-post.md

or:

    nano content/posts/my-new-post.md

Update the front matter and content, for example:

    ---
    title: "Why Governance Fails Quietly"
    date: 2025-11-23T10:00:00-05:00
    draft: false
    tags: ["higher ed", "governance"]
    ---

    Opening paragraph here.

    Rest of the essay goes here…

Important notes:

- `draft: false` is required for the post to appear in production.
- `title` and `tags` help with navigation and grouping.
- Body content is standard Markdown (headings, links, lists, blockquotes, etc.).

---

## 4. Preview locally (optional but recommended)

Run a local server:

    hugo server -D

Then open in a browser:

    http://localhost:1313

Check that:

- The new post appears on the home page or posts list.
- The layout and formatting look correct.

Stop the server when finished:

    Ctrl + C

---

## 5. Commit the changes

Stage the new/updated files:

    git status
    git add content/posts/my-new-post.md

If you changed other files (images, config, etc.), add them as well, for example:

    git add .

Create a commit:

    git commit -m "Add post: Why Governance Fails Quietly"

---

## 6. Push to GitHub (this triggers a deploy)

Push to the main branch:

    git push
    # or explicitly:
    # git push origin main

Cloudflare Pages will automatically:

1. Pull the latest code from GitHub.  
2. Run `hugo`.  
3. Deploy the updated static site to your custom domain and the `*.pages.dev` URL.

Within a minute or two, the new post should be live.

---

## 7. Updating or unpublishing a post

### Edit an existing post

1. Open the file under `content/posts/`.
2. Make your changes.
3. Optionally preview with:

       hugo server -D

4. Commit and push:

       git add content/posts/the-post.md
       git commit -m "Update post: <short description>"
       git push

### Unpublish a post without deleting it

Set `draft: true` in the front matter, for example:

    ---
    title: "Old Post"
    date: 2024-05-10T09:00:00-05:00
    draft: true
    ---

Then:

    git add content/posts/the-post.md
    git commit -m "Unpublish post: Old Post"
    git push

Hugo will exclude it from the generated site.

---

## 8. Quick reference

From the project root:

- Create a new post:

      hugo new posts/<slug>.md

- Preview locally:

      hugo server -D

- Publish changes:

      git add .
      git commit -m "Message"
      git push

Use this flow every time you want to add or update an essay.

