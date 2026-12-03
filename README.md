# My Notes

A lightweight, dark-themed note-taking web application built with vanilla HTML, CSS, and JavaScript using `localStorage` for client-side persistence.

## Tech Stack

- **HTML5** — Page structure and note input form
- **CSS3** — Dark theme (`#282b35`) and responsive flex-wrap card layout
- **JavaScript (ES6)** — DOM manipulation, event handling, and `localStorage` persistence

## Features

- **Create Notes:** Add a note with an optional title and body text.
- **Default Title Fallback:** Automatically labels untitled notes as **Note**.
- **Input Validation:** Alerts `"Add your note"` if you try to save a note with an empty body.
- **Persistent Storage:** Saves all notes in browser `localStorage` under the `"notes"` key so they persist across page reloads.
- **Delete Notes:** Remove any note card individually using its **Delete** button.

## Project Structure

```text
My-notes/
├── index.html    # App markup, title/note inputs, and notes container
├── style.css     # Dark theme styling and note card layout
├── script.js     # Note creation, rendering, deletion, and localStorage logic
├── .gitignore    # Ignored environment and OS/editor files
└── README.md     # Project documentation
```

## Getting Started

No build tools or package dependencies are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/DheerajKumar6647/My-notes.git
   cd My-notes
   ```
2. Run the app:
   - Open `index.html` directly in your browser, **or**
   - Serve the directory locally:
     ```bash
     npx serve .
     ```
     (or use the **Live Server** extension in VS Code).
