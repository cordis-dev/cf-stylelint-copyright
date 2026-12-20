# cf-stylelint-copyright

Checks that Stylelint downloads and runs `stylelint-copyright`, a plugin the image does not ship.

Expected issues:

- `styles/missing-header.css`: `docusaurus/copyright-header`
- `styles/bad-hex.css`: `color-no-invalid-hex`
- `styles/with-header.css`: none
