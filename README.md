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

Each page is one HTML file with its styles and script inside it. The pictures are shared files in `assets/`, so the browser downloads them once for the whole site. The site works on any static host (GitHub Pages, Netlify) with no build step.

- Picture names include a fingerprint of their content (for example `logo.3db7837637.png`). A changed picture gets a new name, so browsers never show an old copy.
- Moving between pages fades smoothly in Chrome, Edge and Safari, and Chrome/Edge get the next page ready when a link is hovered or touched.
- Contact email: ba9matkm@gmail.com.
- Each page carries a Content-Security-Policy that allows only its own inline style and script, by hash. **Editing a page's `<style>` or `<script>` changes the hash**, so the policy must be updated too or the page stops working.
- `.gitattributes` keeps files byte-for-byte (no line-ending changes) so those hashes stay valid.
- `_headers` sets extra security headers on Netlify, and tells it to cache `assets/` for a year. GitHub Pages ignores it.
- Add `?lang=ar` to any address for the Arabic version.
