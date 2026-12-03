# Advanced To-Do List

A single-page task manager built with HTML, CSS, JavaScript, and Bootstrap 5. The project is a frontend practice exercise demonstrating DOM updates, event handling, filtering, and browser storage.

## Features

- Add tasks with basic empty-input validation.
- Mark tasks as completed and undo completion.
- Filter the list to show all, completed, or pending tasks.
- Edit a task by double-clicking its text.
- Delete individual tasks or clear the full list after confirmation.
- Save task data in the browser's `localStorage`, so it remains available in the same browser.
- Toggle a simple dark-mode style.
- Display the current date and time.

## Technologies

- HTML5
- CSS3
- JavaScript (vanilla)
- Bootstrap 5.3 via CDN
- Browser `localStorage`

## Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Shreya051104/Advanced-todo-list.git
   ```
2. Open `ToD0.html` in a modern browser.

An internet connection is required to load the Bootstrap stylesheet from its CDN. No build step or package installation is required.

## Notes and possible improvements

This is a client-side learning project. Tasks are stored only in the browser where the page is used; they are not synchronized across devices or users. For a production-ready version, consider adding keyboard-accessible editing, safer DOM rendering for user-entered task text, improved dark-mode contrast, and automated tests.

## Author

**Shreya Tripathi**

- GitHub: [@Shreya051104](https://github.com/Shreya051104)
- LinkedIn: [Shreya Tripathi](https://www.linkedin.com/in/shreya-tripathi-570468358)
- Portfolio: [shreya-tripathi.vercel.app](https://shreya-tripathi.vercel.app)
