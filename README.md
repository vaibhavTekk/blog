# Vaibhav's Movie Blog

A personal blog built with Hugo, Tailwind CSS, and the Bear Blog theme. Film pages use TMDB for movie details and display image galleries.

## Requirements

- Hugo Extended 0.171.0 or later
- Node.js and npm
- A TMDB API key

## Setup

Initialize the theme submodules and install dependencies:

```sh
git submodule update --init --recursive
npm install
```

In fish, create `.env.local` with:

```fish
set -gx HUGO_TMDB_API_KEY 'your-tmdb-api-key'
```

Load it and start the development server:

```fish
source .env.local
hugo server
```

Do not commit `.env.local`. Set the same environment variable in your deployment environment.

## Film pages

Create a page bundle under `content/film/` with a TMDB movie ID:

```toml
+++
title = 'Film title'
date = 2026-12-14T20:42:09+05:30
draft = false

[params]
  id = 1317288
+++
```

Add images under the page bundle’s `images/` directory and use the gallery shortcode:

```text
{{< gallery match="images/*" >}}
```

To add a lightbox title for an image, create a matching sidecar file, such as `image.png.meta`:

```json
{
  "Title": "A note about this shot"
}
```

## Build

With `HUGO_TMDB_API_KEY` set:

```sh
hugo
```

The generated site is written to `public/`. Tailwind CSS is built through Hugo.