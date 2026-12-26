# Sulfire API

Express API for Sulfire products, users, JWT login, and contact email.

## Screenshot

TODO: add a screenshot or API overview image if you want one on the repo page.

## Features

- Product catalog routes for categories, subcategories, products, and variations
- User and user-type routes
- JWT login
- Contact email sending

Mounted paths in `src/index.js`:

- `/usuarios`
- `/tipos_usuarios`
- `/contato`
- `/variacoes-produto`
- `/produtos`
- `/categorias`
- `/subcategorias`

## Tech Stack

- Node.js, Express 5
- Prisma 6 with MySQL
- JWT, bcryptjs, Nodemailer
- Jest and SuperTest

## Getting Started

```bash
npm install
npm start
```

For reload during development:

```bash
npm run dev
```

Create a `.env` file. The code reads `DATABASE_URL`, `PORT`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `EMAIL_SENDER`, `EMAIL_SENDER_PASSWORD`, and `EMAIL_RECEIVER`. If `PORT` is unset, the server uses `3000`.

There is no `.env.example` in the repo. Prisma schema is in `prisma/schema.prisma`.

## Tests

```bash
npm test
```

The product tests call `/products`, while the app mounts `/produtos`.

## Project Status

This API serves `sulfire.com.br`.
