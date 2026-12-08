# Movies

A movie search app built on the OMDb API.

## Overview

Movies searches films and series by title through the OMDb API. Results appear as poster cards, and each card links to a detail page with expanded metadata fetched by IMDb ID.

## Features

- Title search for movies and TV series
- Results with poster, title, year and media type
- Detail page with full metadata
- Client-side routing between the home, results and detail pages
- Themed UI with custom CSS

## Tech Stack

- **Language:** TypeScript
- **Framework:** React, React Router
- **Tools:** Vite, Axios, OMDb API, Wrangler (Cloudflare)

## Architecture

A Vite single-page app. `HomePage` takes the search, `DisplayPage` shows results and details, and `MovieCard` renders each result. Axios calls the OMDb API directly from the browser.

## Getting Started

### Prerequisites

- Node.js and npm
- An OMDb API key

### Installation

```sh
git clone https://github.com/aprameyak/Movies.git
cd Movies
npm install
```

### Usage

Set `VITE_OMDB_API_KEY` in a `.env` file, then run:

```sh
npm run dev
```

Live site: https://movies.aprameyakannan.com

## License

MIT. See [LICENSE](LICENSE).
