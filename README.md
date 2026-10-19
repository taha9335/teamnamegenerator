# Team Name Generator

An interactive browser tool for generating team names across sports, gaming, technology, business, and other themes. Built in one HTML file with CSS and vanilla JavaScript.

## Features

- Select from 25 categories and combine multiple themes.
- Choose a naming style and optionally add a keyword.
- Generate batches of names from curated word lists.
- Copy names to the clipboard.
- Save favourites in browser local storage.
- Responsive layout with animated results.

## Run locally

Download or clone the repository, then open `teamnamgenerator.html` in a modern browser. No build step or backend is required.

For local HTTP serving with Python installed:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/teamnamgenerator.html`.

## How it works

The generator combines category-specific prefixes and nouns with style modifiers. It uses random selection and deduplicates each batch. Favourites are saved under the `tng_favs` local-storage key and remain specific to that browser and origin.

## Project structure

`teamnamgenerator.html` contains the interface, styling, category data, generation logic, clipboard handling, and favourites management.

## Limitations

Names are generated from word lists, not an AI service. Results may repeat across batches, and a batch can contain fewer names when the generation attempt limit is reached. Clipboard behavior depends on browser permissions and context. Clearing browser storage removes saved favourites.
