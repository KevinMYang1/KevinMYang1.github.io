# Personal website

Plain HTML and CSS. No build step, no Jekyll, no dependencies.

## Files

- `index.html` : the whole site
- `styles.css` : styling (light and dark mode follow the visitor's system setting)
- `.nojekyll` : tells GitHub Pages to serve files as-is
- `CNAME` : contains kmyang.com (keep this file)
- `assets/` : headshot.jpg is in place; add `Kevin_Yang_CV.pdf`

Search `index.html` for `TODO` to find everything that still needs your real info.

## Deploy

1. Copy these files into the root of your repo and push to `main`.
2. Repo **Settings > Pages**: Source = "Deploy from a branch", Branch = `main`, folder = `/ (root)`.
3. Same page: enter your domain under **Custom domain** and save. Do this BEFORE changing DNS.
   GitHub will commit a `CNAME` file to the repo. Pull it so you do not overwrite it later.
4. At your domain registrar, delete any default parking records, then add:

   Apex domain (kmyang.com), four A records with host `@`:

       185.199.108.153
       185.199.109.153
       185.199.110.153
       185.199.111.153

   www subdomain, one CNAME record:

       www  ->  YOUR-GITHUB-USERNAME.github.io

   Do not put the repo name in the CNAME target, and do not create wildcard (`*`) records.
5. Wait for DNS (can take up to 24 hours), then tick **Enforce HTTPS** in Settings > Pages.
6. Recommended: verify the domain under your GitHub account **Settings > Pages** (account level, not repo)
   to prevent domain takeover.

Check DNS from a terminal: `dig kmyang.com +noall +answer` and `dig www.kmyang.com +noall +answer`.
