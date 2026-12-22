# New Covenant Tabernacle — Church Website

Public site for New Covenant Tabernacle of Waxahachie, live at https://newcovenanttabernacle.com

## How it works
- The site is in the `site/` folder: `index.html` (the page) plus `logo.webp` and `logo-sm.webp` (the logo, large and small).
- Hosting: Netlify (free plan). Netlify watches this repository and republishes automatically whenever `main` changes. Settings live in `netlify.toml`.
- Domain and DNS: Porkbun. The A record (`75.2.60.5`) and `www` CNAME point to Netlify. The MX and SPF records belong to email; leave them alone.

## Making a change
1. Edit `site/index.html` (on GitHub: open the file, click the pencil icon, then "Commit changes").
2. Netlify publishes within about a minute.
3. To undo a change, revert the commit, or roll back to a previous deploy in Netlify.

## Accounts (all owned by the church, not individuals)
- GitHub organization: `newcovenanttabernacle`
- Netlify account: info@newcovenanttabernacle.com
- Porkbun (domain): keep the registrant as New Covenant Tabernacle
