# My Notes

A lightweight browser-based note-taking web application built with vanilla HTML, CSS, and JavaScript using `localStorage` for client-side persistence.

> **Note:** This repository is initialized from an existing upstream project template for further development.

---

## Features

- **Create Notes:** Enter a note title and body text, then click **Add** to save.
- **Default Title Fallback:** Leaves the title blank? It automatically displays as **Note**.
- **Empty-Note Validation:** Prevents saving an empty note body with an alert prompt (`"Add your note"`).
- **Persistent Client-Side Storage:** Saves notes in browser `localStorage` under the `"notes"` key so notes remain after refreshing or reopening the page.
- **Delete Notes:** Remove individual notes with the **Delete** button on each card.

---

## Project Structure

```text
My-notes/
├── index.html    # Page markup and note input/list containers
├── style.css     # Dark-themed layout and note card styling
├── script.js     # Note creation, deletion, and localStorage rendering
├── .gitignore    # Ignores environment and OS/editor files
└── README.md
```

---

## Setup & Running Locally

No build tools or package dependencies are required.

1. Clone or open the `My-notes` directory.
2. Open `index.html` directly in any modern web browser, **or** serve the folder locally:
   ```bash
   npx serve .
   ```
   (or use the VS Code Live Server extension).
