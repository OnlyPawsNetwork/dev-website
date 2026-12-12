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
3. For a custom domain, add a `CNAME` file containing the domain and set the DNS records GitHub shows.
