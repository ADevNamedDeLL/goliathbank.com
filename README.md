![Goliath National Bank — Website](assets/site.png)

# Goliath National Bank

A preservation-focused reconstruction of the archived Goliath National Bank website associated with the television series *How I Met Your Mother*.

**Click <a href="[https://example.com](https://adevnameddell.github.io/goliathbank.com/)" target="_blank" rel="noopener noreferrer">here</a> to see the site online**

This project preserves the November 1, 2020 version of the website as a static site. The aim is to retain the original presentation, content, imagery, navigation, and overall layout while keeping recovered assets available locally where possible.

## Project files

- `index.html` — Preserved homepage, including the Open Account section
- `assets/application.css` — Recovered site stylesheet
- `assets/logo_small.png` — Recovered Goliath National Bank logo
- `assets/barney.png` — Recovered background image
- `favicon.ico` — Recovered favicon
- `preservation/original-extraction/` — Original extracted pages, stylesheets, images, and supporting archive records

## Or Run locally

No build tools or package manager are required. Serve the project with Python's built-in HTTP server:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000> in a browser.

## Preservation and ownership notice

This is an independent, unofficial preservation project created for historical, archival, and educational purposes. It is not an official *How I Met Your Mother* website and is not affiliated with, endorsed by, or sponsored by the series' creators, production companies, studios, networks, broadcasters, or the operators of the original website.

*How I Met Your Mother*, Goliath National Bank, and all associated names, characters, dialogue, logos, artwork, photographs, and other original material remain the property of their respective rights holders. No ownership of, or claim to, those materials is made by this project. The reconstructed website is provided to document and preserve the historical presentation of the archived site; it does not imply permission, endorsement, or transfer of rights.

If you are a rights holder and have a concern about material included in this preservation project, please contact the project maintainer.

## Notes

- The main page is based on the November 1, 2020 capture at `00:46:17 UTC`.
- The original Bootstrap 3.1.1 stylesheet, jQuery 1.11.0, Google Fonts, advertising scripts, and analytics scripts were referenced from external services in the archived HTML. Those external dependencies remain referenced as in the original page; they may be unavailable or change over time.
- The recovered site stylesheet and image assets are stored locally.
- The original extraction contains captures from multiple dates. Later captures and alternate versions are retained under `preservation/original-extraction/` for reference and are not substituted into the 2020 homepage.
- The Open Account form is an archived front-end demonstration. Its original third-party analytics integration and submission behavior are not a functioning banking service.
