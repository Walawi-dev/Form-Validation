# Form Validation

A simple front-end form validation demo built with HTML, CSS, and JavaScript.

## Overview

This repository contains a contact-style form with real-time validation feedback. The form includes fields for:

- Full Name
- Phone Number
- Email Address
- Message

The UI is styled for a clean, centered card layout and is designed to work on mobile and desktop devices.

## Features

- Responsive centered form layout
- Inline validation messages for each field
- Custom validation behavior using JavaScript
- Visual success indicator using Font Awesome icons

## Files

- `index.html` — main HTML form markup
- `style.css` — styling for the form and layout
- `script.js` — validation logic for name, phone, email, and message fields

## Usage

1. Open `index.html` in a web browser.
2. Fill in the form fields.
3. Validation messages appear as you type and when submitting.

## Validation Rules

- `Full Name` should contain a first and last name
- `Phone No.` should contain 10 digits
- `Email Id` should follow a valid email format
- `Your Message` should meet a minimum character requirement

## How to Run

No build tools are required. This is a static front-end project.

- Option 1: Open `index.html` directly in a browser
- Option 2: Serve the folder with a local server, for example using VS Code Live Server

## Notes

- The current validation logic is implemented in `script.js`.
- Some validation patterns may need refinement for production use, particularly the regular expressions and error handling.

## Recommended Improvements

- Fix validation logic and function names in `script.js`
- Add `type="submit"` handling to prevent default form submission only when the form is valid
- Improve accessibility by linking labels and error messages with `aria-describedby`
- Add success/failure states for the submit button

## License

This project is released under the MIT License.
