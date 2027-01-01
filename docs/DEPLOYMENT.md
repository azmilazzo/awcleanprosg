# Deployment

## Website

- Host: GitHub Pages
- Repository: `azmilazzo/awcleanprosg`
- Branch: `main`
- Production file: `index.html`
- Custom domain: `awcleanpro.com.sg`
- HTTPS: enforced

The `CNAME` file contains the custom domain and must remain in the repository
root. Removing and re-adding it was used once to retrigger certificate
provisioning; do not repeat that during normal maintenance.

## DNS

The apex domain uses GitHub Pages A records and `www` is a CNAME to
`azmilazzo.github.io`. DNS is managed by the customer at the registrar.

## Portal

- Host: Vercel
- URL: https://awcleanpro-portal.vercel.app
- Backend: Supabase project for A.W. CleanPro

Portal deployment is separate from this repository. `admin.html` here is a
preview/fallback copy, not the production portal deployment.

## Release checklist

- [ ] `index.html` and `v3.html` match.
- [ ] `CNAME` still contains `awcleanpro.com.sg`.
- [ ] https://awcleanpro.com.sg loads the current design.
- [ ] https://www.awcleanpro.com.sg redirects to the apex domain.
- [ ] http://awcleanpro.com.sg redirects to HTTPS.
- [ ] https://awcleanpro-portal.vercel.app loads.
- [ ] Mobile layout and WhatsApp booking action checked.
