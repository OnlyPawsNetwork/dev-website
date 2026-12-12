# Company website

Static marketing site for our animal-health web development studio. Plain HTML and CSS: no build step.

- `index.html`: page content
- `assets/styles.css`: styles
- `assets/favicon.svg`: paw mark

## Local preview

```sh
python3 -m http.server 8000
```

## Deploying to GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages → Build and deployment**: Source "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Custom domain: the `CNAME` file sets it to **pawhub.dev**. DNS for the apex domain needs:
   - `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - Optional `CNAME` for `www` → `onlypawsnetwork.github.io`
4. Once DNS resolves, turn on **Enforce HTTPS** in Settings → Pages. (`.dev` domains require HTTPS.)
