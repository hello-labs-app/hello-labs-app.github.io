# Hello Labs

Official public introduction website for Hello Labs, Hello Korea and Hello Korea Flight, two Android apps available on Google Play.

## Local preview

Run `python3 -m http.server 8080` in this directory and open http://localhost:8080.
No build step or third-party runtime dependencies are required.

## GitHub Pages

Publish the `main` branch, root folder, through GitHub Pages. Expected URL: https://hello-labs-app.github.io/.

## Content notes

- The app descriptions reflect the current public Google Play listings. Do not describe test builds as published releases.
- The introduction pages use app captures and screenshots from the public listings. Images retain their original aspect ratios. Example flight and travel data is not live.
- `privacy.html` describes this static website only, not the mobile app.
- No analytics, tracking cookies, external fonts or contact-form service is configured.
- Google Search Console verification is separate from publishing this site. Add only the exact verification file or meta tag supplied by the account owner. Website publication does not complete Google Play organization verification.
- Contact: contact.hello.labs@gmail.com.

## Motion dependency
Anime.js 4.2.2 (MIT), self-hosted under assets/vendor; license retained. npm tarball integrity verified against registry SHA-512. No third-party runtime CDN requests. The December 2026 introduction pages do not require JavaScript; their FAQ uses native details elements. The existing motion code and vendor files are retained for reuse.
