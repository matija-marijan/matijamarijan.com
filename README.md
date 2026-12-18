# matijamarijan.com

Personal academic website, built with Jekyll and hosted on GitHub Pages. Pushing to `master` deploys the site.

## Running locally

The site needs Ruby 3.2 (the `github-pages` gem does not support newer Ruby), so run it in a container.

Build the image once:

```bash
podman build -t jekyll-site .
```

Serve with live rebuild on http://127.0.0.1:4000:

```bash
podman run --rm -it --userns=keep-id -e JEKYLL_ENV=docker -p 4000:4000 \
  -v .:/usr/src/app:z jekyll-site \
  bundle exec jekyll serve -H 0.0.0.0 -w --config _config.yml,_config_docker.yml
```

- `-e JEKYLL_ENV=docker` makes links relative; without it every link points to `http://0.0.0.0:4000`, which some browsers block.
- Use lowercase `:z` (shared SELinux label). Uppercase `:Z` locks the folder to a single container.
- Changes to `_config.yml` need a server restart.

With Docker instead of Podman: `docker compose up`.

## Editing JavaScript

The site loads `assets/js/main.min.js`, not `assets/js/_main.js`. After editing `_main.js`, rebuild the bundle (uses a throwaway Node container, nothing is installed in the repo):

```bash
podman run --rm --userns=keep-id -v .:/w:z -w /w docker.io/library/node:20 \
  sh -c "npm install --no-save --no-package-lock --no-audit --no-fund && npm run build:js && rm -rf node_modules"
```

## Credits

Based on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template, a fork of [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) by Michael Rose. MIT License (see `LICENSE`).
