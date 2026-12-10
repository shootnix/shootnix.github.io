# Alexander Ponomarev

Personal site built with Jekyll and hosted on GitHub Pages.

## Publish an article

Copy `_drafts/example.md` to `_posts/YYYY-MM-DD-slug.md`. Update the title, summary, and text. Once the commit reaches main, GitHub Pages builds the site and includes the article on the homepage, in the archive, and in the Atom feed. Files left in `_drafts` aren’t included in the public build.

## Add a project

Add a name, URL, and short description to `_data/projects.yml`. The homepage displays entries in the order listed there.

## Site settings

The draft is public by URL, with a `noindex` directive. Change `draft_site` to false in `_config.yml` when it’s ready for indexing.

GitHub Pages publishes from the root of main. To use a custom domain, add it under Settings → Pages, configure DNS, enable HTTPS, and update `url` in `_config.yml`. See the [GitHub Pages custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
