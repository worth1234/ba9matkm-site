# Ba9matkm · بصمتكم

Website for Ba9matkm: humanitarian initiatives, charitable events and volunteering. English and Arabic.

**Live site:** https://worth1234.github.io/ba9matkm-site/

## Pages

| Page | File |
| --- | --- |
| Home | `index.html` |
| About Us | `about/index.html` |
| Our Impact | `impact/index.html` |
| Events | `events/index.html` |
| Player Registration | `register/index.html` |
| Press Drive | `press/index.html` |
| Contact Us | `contact/index.html` |
| Privacy, Terms, Tournament Terms, Media Consent | `privacy/`, `terms/`, `tournament-terms/`, `media-consent/` |

## How it is built

Each page is one self-contained HTML file: its styles, script and images are all inside it, so the site works on any static host (GitHub Pages, Netlify) with no build step.

- Each page carries a Content-Security-Policy that allows only its own inline style and script, by hash. **Editing a page's `<style>` or `<script>` changes the hash**, so the policy must be updated too or the page stops working.
- `.gitattributes` keeps files byte-for-byte (no line-ending changes) so those hashes stay valid.
- `_headers` sets extra security headers on Netlify. GitHub Pages ignores it.
- Add `?lang=ar` to any address for the Arabic version.
