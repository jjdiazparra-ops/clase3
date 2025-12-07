# Copilot Instructions

## Overview
This project is a simple HTML and CSS-based application. It is structured as follows:

- `index.html`: The main HTML file that serves as the entry point for the application.
- `css/styles.css`: Contains the styles for the application.

## Key Patterns and Conventions
- **HTML Structure**: The `index.html` file follows a semantic structure. Ensure that any additions maintain semantic HTML practices.
- **CSS Organization**: All styles are centralized in `css/styles.css`. Avoid inline styles in the HTML file to maintain separation of concerns.

## Developer Workflows
- **Live Preview**: Use a live server extension or a simple HTTP server to preview changes in the browser. For example, you can use the following command in PowerShell to start a Python HTTP server:
  ```powershell
  python -m http.server
  ```
  Then, open `http://localhost:8000` in your browser.

## Contribution Guidelines
- **Code Style**: Follow consistent indentation and formatting in both HTML and CSS files.
- **Testing Changes**: After making changes, verify the layout and functionality in multiple browsers to ensure compatibility.

## Examples
- Adding a new section to the HTML:
  ```html
  <section>
    <h2>New Section</h2>
    <p>Content for the new section.</p>
  </section>
  ```
- Adding styles for the new section in `css/styles.css`:
  ```css
  section {
    margin: 20px 0;
    padding: 10px;
    background-color: #f9f9f9;
  }
  ```

## Notes
This project is beginner-friendly and focuses on fundamental web development practices. Keep the codebase simple and easy to understand.