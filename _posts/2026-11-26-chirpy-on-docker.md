---
title: Chirpy on Docker
description: A Simpler Way to Run a Chirpy Blog
date: 2026-11-26 9:00:00 -0600
categories: [Projects]
tags: [Projects, Docker]
image:
  path: /assets/img/projects/chirpy.webp
  lqip: data:image/webp;base64,UklGRooAAABXRUJQVlA4IH4AAAAwBACdASoUABQAPzl+ulQvJyWjMBgMAeAnCUAAfGYYIdc9/63xhXdhEgAA/uqSMf15pgGpigILDY1ZX0a8conO3ch+V8580Od612yxlF37FAj2XFGHO2vVd1pObHrGgHYMifmJLfm5plHmUkSxMz2gmfN/H5Jtqpye8XAAAAA=
  width: 190
  height: 190
---

Getting a Jekyll blog running should not require turning your computer into a Ruby workstation. This 
project wraps Jekyll and the Chirpy theme in a Docker image, so the tools live in a container and the 
site files stay in a regular directory on your machine.

## Start writing

With Docker Engine and Docker Compose installed, start the service from the project directory:

```sh
docker compose up -d
```

The site is available at [http://localhost:4000](http://localhost:4000). The project directory `site/` 
is mounted into the container, which means posts, configuration, and other changes are saved on the 
host. Jekyll watches for edits and refreshes the local site, with LiveReload available on port `35729`.

If `site/` does not contain a `Gemfile` yet, the container initializes it with the bundled Chirpy files
and installs the site's Ruby dependencies. No local Ruby or Bundler setup is needed.

## Keep file ownership predictable

The container accepts `PUID` and `PGID` settings and runs the Jekyll process as the matching user. The 
Compose file defaults both to `1000`, a common user and group ID on Linux. If your IDs differ, update 
those values in `docker-compose.yaml` so files created by Jekyll remain convenient to edit.

When you're finished, stop the service with:

```sh
docker compose down
```

The goal is a small one: spend less time setting up a development environment and more time writing. Start 
the container, open the site in your browser, and work on the files in `site/` as usual.
