# tiziran.com

Source of the Tiziran business website: <https://www.tiziran.com>.

Tiziran — computer vision, edge AI and deep learning consulting, deployment and training from Berlin, Germany. Led by Dr. Farshid Pirahansiah.

## Deployment

Static site served by GitHub Pages from the `main` branch root.

- Custom domain: `tiziran.com` (apex) with `www.tiziran.com` as alias — configured in `CNAME`.
- DNS is managed at Joker.com:
  - `A @` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - `CNAME www` → `pirahansiah.github.io`
- HTTPS is enforced via GitHub Pages.
- Edit `index.html` and `styles.css`, commit, push to `main`; Pages deploys automatically.
