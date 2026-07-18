# Contact Form

A responsive, single-file contact form built with vanilla HTML, CSS, and JavaScript — no frameworks, no build step. Built as **Task 1** for the Front-End Web Developer Internship at **Elevvo Pathways**.

## Features

- Full Name, Email, Subject, and Message fields in a two-panel "letterhead" layout
- Fully responsive — desktop, tablet, and mobile, down to small phone widths
- **Bonus: client-side validation** — required-field checks and email format validation, inline error messages, and a shake animation on invalid submit
- Accessible — proper label associations, visible keyboard focus states, `aria-invalid` and `role="alert"` on field errors
- Respects `prefers-reduced-motion` for users who've disabled animations
- Animated "stamped" success state shown after a valid submission

## Preview

_Add a screenshot or GIF of the form here._

## Built With

- HTML5
- CSS3 (custom properties, CSS Grid, media queries)
- Vanilla JavaScript — no libraries or frameworks
- [Google Fonts](https://fonts.google.com/) — Fraunces, IBM Plex Sans, IBM Plex Mono

## Getting Started

No installation or build tools required.

1. Clone the repo
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Open `contact-form.html` directly in your browser

   Or serve it locally with any static server, for example:
   ```bash
   npx serve .
   ```

> Note: fonts load from Google Fonts over the network. Without an internet connection, the form still works fully — it just falls back to your system font.

## Project Structure

```
contact-form.html   # single self-contained file — HTML, CSS, and JS
README.md
```

## Validation Rules

| Field     | Rule                                       |
|-----------|---------------------------------------------|
| Full Name | Required                                     |
| Email     | Required, must match a valid email format    |
| Subject   | Required                                     |
| Message   | Required                                     |

Errors clear automatically as each field is corrected, and the form focuses the first invalid field on a failed submit attempt.

## About This Project

Part of a series of front-end tasks completed during the Front-End Web Developer Internship at Elevvo Pathways, covering HTML forms, CSS styling, responsive design, and layout fundamentals.

## License

Open for learning purposes — feel free to fork and adapt.
