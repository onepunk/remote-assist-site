# remote-assist-site

The website at <https://remote-assist.dev>: one static page in `public/`, no build step and no scripts.

The site is blank for now. The full page is kept in `full/index.html`; to publish it, copy it over `public/index.html` and deploy.

Deploy: `npx wrangler deploy` (Cloudflare Worker `remote-assist-site`, static assets only).

The plugin itself is at <https://github.com/onepunk/remote-assist>.
