# A.W. CleanPro Services — Website

Production website for **A.W. CleanPro Services Pte Ltd**, served by GitHub Pages at:

**https://awcleanpro.com.sg**

The customer dashboard portal is a separate application:

**https://awcleanpro-portal.vercel.app**

## Repository structure

```text
.
├── index.html          # Production website (current v3 design)
├── v3.html             # Named copy of the current production design
├── admin.html          # Portal preview / fallback entry
├── CNAME               # GitHub Pages custom domain — do not remove
├── archive/
│   ├── v1.html         # Archived first design
│   └── v2.html         # Archived second design
├── assets/             # Future shared static assets
└── docs/
    ├── DEPLOYMENT.md
    └── OPERATIONS.md
```

`v1.html` and `v2.html` in the repository root are small redirect pages kept for
backward compatibility with older links. The archived designs live under
`archive/`.

## Production notes

- `index.html` and `v3.html` are intentionally identical.
- Images are currently embedded in the HTML, so the site has no local asset
  dependencies.
- Booking availability is read from the CleanPro Supabase project; confirmed
  bookings are entered in the portal after payment.
- Customer enquiries continue through WhatsApp.
- HTTPS is enforced through GitHub Pages.

## Making changes

1. Update `index.html` and `v3.html` together when changing the production
   design.
2. Do not rename or remove `CNAME`.
3. Verify the apex domain, `www`, the portal, and a mobile viewport after
   deployment.
4. Keep credentials, customer exports, backups, and private documents out of
   this repository.

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) and
[docs/OPERATIONS.md](docs/OPERATIONS.md).
