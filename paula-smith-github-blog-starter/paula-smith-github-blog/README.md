# Paula Smith — Independent Real Estate Blog

A modern, mobile-friendly starter website for GitHub Pages. It is designed to live independently of any brokerage website provider.

## Before you publish

This is a starter site, not a completed compliance review. Before using it publicly for real estate business:
- Add Paula's approved professional biography and contact details.
- Add current brokerage affiliation, license details, and all disclosures required by Connecticut law and the brokerage.
- Have the brokerage/compliance contact review advertising language, branding, and required fair-housing/equal-opportunity notices.
- Check that you have permission to use every photo, logo, testimonial, and other asset.
- Confirm the Facebook Page Plugin displays as expected. If it does not, the Facebook link remains available.

The sample articles are drafts and should be reviewed and personalized before publication.

## Create the free GitHub Pages site

1. Sign in to GitHub.
2. Create a **public** repository named exactly `YOUR-GITHUB-USERNAME.github.io` (replace the placeholder with your actual GitHub username).
3. Upload all files and folders from this package to the repository's top level. Keep the `_layouts`, `_posts`, and `assets` folders intact.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch **main** and folder **/(root)**, then save.
7. Wait for the Pages build to finish. Your site address will be `https://YOUR-GITHUB-USERNAME.github.io/`.

GitHub's official guide: https://docs.github.com/en/pages/quickstart

## Add a weekly blog post

1. Open the `_posts` folder in your repository.
2. Choose **Add file → Create new file**.
3. Name it using this format: `YYYY-MM-DD-your-article-title.md` (example: `2027-01-06-preparing-your-home-for-spring.md`).
4. Paste this at the top, changing the details:

```yaml
---
layout: post
title: "Your article title"
date: 2027-01-06
category: SELLING A HOME
excerpt: "A short description that appears on the homepage."
---
```

5. Write the article below the second `---` using Markdown headings, paragraphs, and lists.
6. Commit the new file. GitHub Pages will rebuild the site and show the newest article first.

## Facebook

The homepage includes an embedded Facebook Page timeline and a direct link to Paula's Page. Facebook controls whether embeds load and what public content is visible. If the embed is blank or blocked, visitors can still open the Facebook page directly.

## Change the site name or Facebook page

- Edit `_config.yml` to change the site title and description.
- The Facebook URL is currently set to Paula's supplied Page in `index.html` and `_layouts/default.html`.
- Edit the text in `about.md` to add an approved bio and contact details.

## Ownership and portability

Keep a local copy of this repository or use GitHub's repository download/export options periodically. You can move the static site files to another host later. A custom domain can be connected in GitHub Pages settings if you decide to buy one in the future.
