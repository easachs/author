# Author website template

A Jekyll site for a book catalogue, author biography, journal, press links, and contact information. The Hemingway content is a demonstration.

## Personalize the site

1. Set the title, author, description, `url`, and `baseurl` in `_config.yml`. For a site hosted at the domain root, set `baseurl: ""`.
2. Add a Markdown file in `_books` for each title. Copy an existing entry for the fields. Set `featured_book` to the filename without `.md`. Retailer links are optional and use `name` and `url` fields.
3. Replace the sample biography, press links, journal entries, and images with your own. Set `demo: false` when the site is ready to use your details.
4. Set `author.email` for a public email link, or `contact_form_url` for a provider that accepts POST fields named `email` and `message`. Both are optional. Add a separate analytics ID if desired.

Run `bundle install` and `bundle exec jekyll serve` to preview. With the demo configuration, open `http://localhost:4000/author/`.
