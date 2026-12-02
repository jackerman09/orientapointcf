# orientapointcf.org

Static one-page site for Orienta Point Charitable Foundation Inc. Plain HTML and CSS, no build step.

## Publish on GitHub Pages

1. Push this repo to GitHub.
2. Repo Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Under Custom domain enter `orientapointcf.org` (the `CNAME` file already says this) and turn on "Enforce HTTPS" once it is available.

## Namecheap DNS (Domain List > Manage > Advanced DNS)

Delete any parking-page records, then add:

| Type  | Host | Value                |
|-------|------|----------------------|
| A     | @    | 185.199.108.153      |
| A     | @    | 185.199.109.153      |
| A     | @    | 185.199.110.153      |
| A     | @    | 185.199.111.153      |
| CNAME | www  | `<github-username>.github.io.` |

DNS can take from a few minutes to a few hours. Confirm the A record IPs against GitHub's current docs before entering them.

## Editing

Text lives in `index.html`, styling in `style.css`, the photo in `images/`.
