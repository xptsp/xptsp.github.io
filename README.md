# Doug's Blog

My personal blog about customizing Ubuntu and OpenWrt, documenting my home hardware projects, and keeping an archive of my retired Windows XP projects.

Visit the site at [xptsp.github.io](https://xptsp.github.io/).

## What's here

- Posts about my OpenWrt router, NAS, and Raspberry Pi setups
- Notes on software builds, packages, and system customization
- An archive of my Windows XP themes, boot screens, and other retired projects

## Running the site locally

The site uses Jekyll with the [Chirpy theme](https://github.com/cotes2020/jekyll-theme-chirpy). Install Ruby and Bundler, then run the following from the repository directory.

```sh
git submodule update --init --recursive
bundle install
bash tools/run.sh
```

Open the local URL printed by Jekyll. To build and check the site, run `bash tools/test.sh`.

## Repository layout

- `_posts/` contains the blog posts.
- `_tabs/` contains the sidebar pages and category listings.
- `_config.yml` holds the site settings.
- `assets/` contains site assets.
- `tools/` contains scripts for local development and testing.

The GitHub Actions workflow builds and deploys the site to GitHub Pages.

## License

The repository includes an [MIT license](LICENSE).
