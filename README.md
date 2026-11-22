# Sn0wBaall

Personal blog at [sn0wbaall.github.io](https://sn0wbaall.github.io), using the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) Jekyll theme.

## Preview locally

Install Ruby 3.4 and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000>. Posts live in `_posts/`, the profile is in `_tabs/about.md`, and site settings are in `_config.yml`.

## Publish

In the repository's GitHub **Settings → Pages**, choose **GitHub Actions** as the build and deployment source. Push to `main`; `.github/workflows/pages-deploy.yml` builds and deploys the site. The old post URLs and media paths are kept.

The original site content is released under [CC0 1.0](license.md). Chirpy is licensed separately under [MIT](https://github.com/cotes2020/jekyll-theme-chirpy/blob/master/LICENSE).
