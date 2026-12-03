# Dhirendra Dubey — Portfolio

## Open the portfolio
- Extract the ZIP. `index.html`, `style.css`, `app.js`, `profile.jpg`, `resume.pdf`, icons and `config.js` are all in the extracted main folder.
- Open `index.html` in Chrome, Edge or Firefox. The JavaScript is bundled as a classic script, so it does not depend on ES-module imports.
- For deployment, upload the contents of this folder to a static host (for example, Vercel or GitHub Pages). Keep the files together.

## Files
- `index.html` — portfolio page
- `style.css` — all styles in one file
- `app.js` — all interactive features in one file
- `config.js` — EmailJS browser configuration
- `profile.jpg`, `resume.pdf` — profile photo and resume
- SVG files — icons and institution marks
- `certificates/` — the only subfolder; contains instructions and four placeholder slots

## Contact form
The contact form uses EmailJS. The browser-side public key is not a secret, but restrict allowed origins in the EmailJS dashboard and enable provider-side CAPTCHA/rate limits. The form's honeypot and cooldown are only extra friction, not a substitute for provider-side spam protection.

## Certificates
See `certificates/README.md` for adding your four HP certificates later. The cards remain placeholders until you add real files and titles.
