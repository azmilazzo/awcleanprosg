# Operations

## Daily workflow

1. Customer sends a booking request through the website/WhatsApp.
2. Admin confirms availability and payment outside the portal.
3. Admin enters the confirmed booking in the portal and assigns cleaner(s).
4. The website availability updates from confirmed, assigned bookings.
5. Cleaner accounts see only their own schedule and next job.

## Access

- Admin and Super Admin have the same access level.
- Cleaner accounts are restricted to their own schedule.
- Temporary passwords must be changed at first login.
- Never store passwords or service-role keys in this repository.

## Backups

- Use the portal backup reminder and download CSV backups manually.
- Store backups outside GitHub.
- Review records older than six months only after a backup has been taken.

## Change control

- Confirm scope and price before customer-requested changes.
- Keep production paths stable: `/`, `/v3.html`, and `/admin.html`.
- Archive superseded designs under `archive/` instead of deleting history.
