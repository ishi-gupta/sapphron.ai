# sapphron.ai

Landing page for Sapphron. Static: `index.html` + `favicon.svg`, no build step.

## Contact form

Submissions go through [FormSubmit](https://formsubmit.co) to the inbox set in
`CONTACT_EMAIL` near the bottom of `index.html`. The first submission sends a
one-time activation email to that address; confirm it and later ones arrive normally.

## Run locally

Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000
