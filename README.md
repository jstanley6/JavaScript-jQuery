# Interactive JavaScript and jQuery UI Coursework

A historical front-end coursework project exploring browser interactions with JavaScript, jQuery, jQuery UI and the Slick carousel.

## What the project demonstrates

- A drag-and-drop movie favorites gallery, including moving items back to the original list.
- Carousel behavior and form controls for a sample vacation-reservation interface.
- DOM event handling, CSS styling and interaction feedback.

The application is a static demonstration, not a booking service. It has no reservation backend or payment functionality.

## Explore locally

From the repository root, serve the existing files using a local HTTP server:

```sh
python -m http.server 8000
```

Open `http://localhost:8000/` in a browser. The HTML references bundled copies of jQuery, jQuery UI and Slick; no build step is expected for the original demonstration.

## Source and status

- `index.html`: page structure and sample controls.
- `scripts/mySlick.js`: application interaction logic.
- `styles/app.css`: custom styles.

This is educational, legacy code. Its bundled dependencies and external links have not been modernized for production deployment; browser interaction tests have not been run for this documentation update. Existing libraries, course assets and their attribution are retained.
