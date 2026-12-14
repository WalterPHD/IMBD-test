# IMBD-test

A small movie search page that lists films from the CollectAPI IMDb search.

## Setup

1. Copy `config.example.js` to `config.js`.
2. Put your CollectAPI key in `config.js` (the key only, without the word "apikey" in front).
3. Open `index.html` in a browser.

`config.js` is ignored by git, so the key is not committed. The page runs in the browser, so anyone who visits a deployed copy can still see the key in their browser. Use a key with a low limit, or call the API through a small server-side proxy if that matters.
