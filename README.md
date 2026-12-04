# Lead HR – company directory

The Lead HR app reads `tenants.json` from this repository to turn the company code an employee types
into that company's Odoo server.

To add a customer, add one line to `tenants`:

```json
{"code": "CODE", "name": "Company name", "url": "https://their-odoo.example.com", "db": "their_database"}
```

- `code`: what employees type (upper case, no spaces).
- `url`: the Odoo address, https only.
- `db`: the Odoo database name.

The change works at once in every installed copy of the app. Nothing secret belongs here: this repository is public.
