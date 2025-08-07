# Partner Page

A simple Vue 3 + Vite app for simulating S2S and probabilistic postback requests.

## Features

- Reads `sub3` and `sub6` from the URL query string (with sensible defaults).
- Fetches and displays your public IP and browser User Agent.
- Simulates postback requests with or without click ID.
- Shows the generated postback URL.
- Handles and logs network errors.

## How it works

- On page load, the app reads `sub3` and `sub6` from the URL query string.
  - If `sub3` is missing, a random UUID is generated.
  - If `sub6` is missing, it defaults to `test_user_id`.
- The app fetches your public IP using `https://api.ipify.org`.
- User Agent is taken from your browser.
- When you click a button, a postback request is sent and the URL is shown on the page.

## Getting Started

### Install dependencies

## Project Setup

```sh
yarn
```

### Compile and Hot-Reload for Development

```sh
yarn dev
```


## Quick Start

After starting the app, open the following URL in your browser:

[http://localhost:5173/?sub3=abc123&sub6=testdata](http://localhost:5173/?sub3=abc123&sub6=testdata)