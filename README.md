# Credit Card Form

Responsive credit card registration form built with HTML, CSS and JavaScript. Front-end study project from April 2023.

**[Live demo](https://guilhermehenn.github.io/credit-card/)**

![Credit card form with the card preview, the card number, cardholder, validity and CVV fields, and the Add Card button](assets/screenshot.png)

## What it does

- Shows a card preview above the form, with the number, name and validity placeholders.
- Masks each field as you type, with [IMask](https://imask.js.org/): the card number in groups of four digits, the validity as `MM/YY` (months 01 to 12, years from now to ten years ahead) and the CVV with up to four digits.
- Warns that the cardholder name is required when the field is focused and empty, using only CSS (`:invalid`).
- Keeps the layout centered and readable on narrow screens with Flexbox.

## Built with

- HTML and CSS (Flexbox)
- JavaScript with IMask, loaded from a CDN
- Google Fonts (Source Sans Pro)

## Run locally

Clone the repository and open `index.html` in your browser. There is nothing to install.

## License

[MIT](LICENSE.md)
