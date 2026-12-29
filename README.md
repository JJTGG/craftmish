# Craftmish

Craftmish connects technology, concepts, skills, learning paths and practice into a developer-learning workspace.

[Live project](https://craftmish.vercel.app)

![craftmish public homepage](docs/portfolio/craftmish-portfolio-2026-12-29.jpg)

*Public interface captured 29 December 2026.*

## What it explores

- Discover technical knowledge through connected technology and concept pages.
- Follow learning paths and practice-oriented content.
- Develop a learning-record foundation backed by a PostgreSQL schema and Drizzle migrations.

## Development

Next.js, React, TypeScript, Tailwind CSS, Drizzle ORM and PostgreSQL.

```bash
npm install
npm run dev
npm run lint
npm run build
```

For database-backed development, copy `.env.example` into a local environment file, supply your own development database and branch-specific authentication configuration, and run `npm run db:migrate` against that development database only. Never commit credentials.

This is a developing platform; a public interface does not establish that every proposed learning or account feature is complete.

[License](LICENSE)
