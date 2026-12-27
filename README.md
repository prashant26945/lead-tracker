# Leads Tracker

A lightweight Chrome extension built with HTML, CSS, and JavaScript to save and manage website leads directly from your browser. Paste URLs manually or capture the active tab in one click, with all leads saved even after you close Chrome.

## Features

- **Save Input** – Type or paste any URL into the input field and save it to your list
- **Save Tab** – Grab the URL of your currently active browser tab in one click using the Chrome Tabs API (`chrome.tabs.query`)
- **Persistent Storage** – Saves leads in `localStorage` so they remain available across page refreshes and browser restarts
- **Clickable Links** – Displays every saved lead as a link (`target="_blank"`) that opens in a new tab
- **Delete All** – Double-click the delete button to clear both `localStorage` and the displayed list cleanly

## Tech Stack

- **HTML5** – Popup structure, input box, action buttons, and leads list
- **CSS3** – Layout and Chrome extension popup styling
- **JavaScript** – DOM manipulation, event listeners, `localStorage`, and Chrome API logic
- **Chrome Extensions API** – `chrome.tabs.query()` to fetch the active tab in the current window
- **Vite** – Project build/development configuration

## What I Practiced

- Storing and reading arrays in `localStorage` with `JSON.stringify()` and `JSON.parse()`
- Handling **truthy and falsy** values (such as `null` when storage is empty)
- Building clickable HTML lists cleanly with **template strings** (backticks)
- Refactoring `renderLeads()` into a reusable `render(leads)` function using **parameters and arguments**
- Querying the active tab via `chrome.tabs.query({ active: true, currentWindow: true }, ...)`
- Handling click and double-click events with `addEventListener()`

## Project Structure

```text
lead-tracker/
├── icon.png         # Extension icon
├── index.css        # Popup styling
├── index.html       # Extension popup markup, input, and buttons
├── index.js         # Leads logic, localStorage, and Chrome Tabs API
├── manifest.json    # Chrome extension configuration and permissions
├── package.json     # Project configuration and metadata
├── vite.config.js   # Vite configuration
└── README.md        # Project documentation
```

## Getting Started

To run this extension locally in Google Chrome:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/prashant26945/lead-tracker.git](https://github.com/prashant26945/lead-tracker.git)
   ```
2. **Navigate into the project folder:**
   ```bash
   cd lead-tracker
   ```
3. **Load it as a Chrome extension:**
   - Open `chrome://extensions/` in Google Chrome
   - Enable **Developer mode** (top-right toggle)
   - Click **Load unpacked** and select the `lead-tracker` folder

_(Tip: When adding URLs manually, include `https://` at the start so the browser treats them as full external links.)_

## Future Improvements

- Automatically prepend `https://` if a saved URL doesn't include a protocol
- Add a delete button next to each individual lead instead of clearing all leads at once
- Add an option to export saved leads as a text or CSV file

## Author

- **Prashant Singh** – [@prashant26945](https://github.com/prashant26945)
