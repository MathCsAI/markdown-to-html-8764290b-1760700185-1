# Markdown to HTML Converter

This is a single-page web application designed to convert Markdown content into HTML and display it, complete with syntax highlighting for code blocks. It leverages vanilla HTML, CSS, and JavaScript, utilizing popular client-side libraries `marked.js` for Markdown parsing and `highlight.js` for syntax highlighting, both loaded directly from CDNs.

## Features

*   **Markdown to HTML Conversion**: Converts Markdown input into rich HTML output.
*   **Syntax Highlighting**: Automatically highlights code blocks within the Markdown using `highlight.js`.
*   **Vanilla JS**: Built purely with HTML, CSS, and JavaScript, with no build tools required.
*   **Client-Side Only**: Runs entirely in the browser; no server is needed.
*   **Responsive Design**: Adapts to various screen sizes for a professional viewing experience.
*   **Error Handling & Loading States**: Provides visual feedback during content loading and in case of errors.
*   **Data URI Support**: Processes Markdown content embedded directly as a base64-encoded data URI.

## Technologies Used

*   **HTML5**: Structure of the web page.
*   **CSS3**: Styling and responsive design.
*   **JavaScript (ES6+)**: Core logic, DOM manipulation, and integration of libraries.
*   **Marked.js**: A powerful Markdown parser and compiler, loaded via CDN.
    *   CDN: `https://cdn.jsdelivr.net/npm/marked/marked.min.js`
*   **Highlight.js**: A syntax highlighter for the web, loaded via CDN.
    *   CSS CDN: `https://cdn.jsdelivr.net/npm/highlight.js@11/styles/github.min.css`
    *   JS CDN: `https://cdn.jsdelivr.net/npm/highlight.js@11/highlight.min.js`

## Setup and Usage

This application is designed for simplicity. No installation or build steps are required.

1.  **Save the files**: Ensure `index.html`, `README.md`, and `LICENSE` are in the same directory.
2.  **Open `index.html`**: Simply open the `index.html` file in your web browser.

The application will automatically load the Markdown content embedded within its JavaScript as a data URI, convert it to HTML, apply syntax highlighting, and display it on the page.

## Project Structure

*   `index.html`: The main single-page application file, containing all HTML, CSS, and JavaScript.
*   `README.md`: This file, providing project documentation.
*   `LICENSE`: The MIT License file.

## Embedded Markdown Content

The application uses the following Markdown content, embedded as a data URI within `index.html`:

```markdown
# Sample Document
This is a **sample** markdown document with:
- Lists
- Code blocks

```python
def hello():
    print("Hello, World!")
```
```

## Contributing

Feel free to fork the repository, open issues, or submit pull requests.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.