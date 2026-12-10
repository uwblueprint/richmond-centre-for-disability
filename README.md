# Richmond Centre for Disability

[Richmond Centre for Disability's (RCD)](https://www.rcdrichmond.org/) platform for people with
disabilities to apply for accessible parking permits (APP) in Richmond, BC. The app consists of an
applicant-facing application portal and an internal user/APP management portal.

## General Architecture

1. [NodeJS](https://nodejs.org/en/) application powered by the [NextJS](https://nextjs.org/)
   framework.
2. [Apollo](https://www.apollographql.com/) for [GraphQL](https://graphql.org/) server and client.
3. [Chakra UI](https://chakra-ui.com/) for building accessible and responsive frontend components.
4. [Prisma](https://www.prisma.io/) ORM for [PostgreSQL](https://www.postgresql.org/).
5. [i18next](https://www.i18next.com/) for internationalization and app translations.
6. Service: [Amazon SES](https://aws.amazon.com/ses/) for outbound email service.
7. Service: [Railway](https://railway.app/) for application and database deploys.

## Project structure

```bash
.
├── components # Project components
│   └── Layout.tsx
├── containers # State containers
├── lib # Library
│   ├── graphql # Global GraphQL setup
│   └── scripts # Scripts
├── pages # Pages
│   ├── _app.tsx
│   ├── api # API routes
│   └── index.tsx
├── prisma # Prisma ORM
│   └── schema.prisma # Prisma Schema
├── public
│   ├── assets # Assets
│   └── locales # Translations
├── tools # Tools that are not central to an app module (more frontend-heavy)
│   ├── pages # Tools for pages
│   └── components # Tools for components
# Misc individual files
├── .env.sample # Sample .env file
├── README.md
├── apollo.config.js
├── codegen.yml
├── next-env.d.ts
├── next-i18next.config.js
├── next.config.js
├── package.json
├── tsconfig.json
└── yarn.lock
```

## Run locally

1. Start database

```bash
docker-compose up --build
```

2. Run the application

```bash
yarn install
npx prisma generate
yarn dev
```

3. Deploy prisma schema

```bash
npx prisma migrate deploy
```

4. Reset and seed database (ensure node is v16.20.2 or else it will stall)

```bash
npx prisma migrate reset
```

5. Verify database

```bash
docker exec -it rcd_db bash -c "psql -U postgres -d rcd"
```

## Migrations

To create a new migration (after making changes to the Prisma schema):

```bash
npx prisma migrate dev --name <migration-name> --create-only
```

## Run locally (Heroku)

Duplicate `.env.sample` to `.env` and configure environment variables.

To deploy your database schema, run:

```bash
yarn reset-db YOUR_APP_NAME
```

or if that doesn't work, run the steps manually:

```bash
# Drop all tables from current Heroku Postgres database
heroku pg:reset -a YOUR_APP_NAME

# Deploy schema.sql to Heroku Postgres
heroku pg:psql -a YOUR_APP_NAME -f prisma/schema.sql

# Regenerate Prisma schema and client
npx prisma db pull && npx prisma format && npx prisma generate

# Seeding the database with sample data
npx prisma db seed --preview-feature
```

To run the application:

```bash
# Install dependencies
yarn

# Run locally
yarn dev
```

## Development

After making changes to GraphQL schema, automatically generate the TypeScript types:

```bash
yarn generate-graphql-types
```

[Railway](https://railway.app/) provides deploys for every PR!

## Deploy

Heroku deploys automatically on every push: `staging` to the staging app and `main` to production.

<!-- 1. Master Deploy: []()
2. Staging Deploy: []() -->

### Releasing

`main` only moves forward to commits that are already on `staging`. That way production runs exactly
what was checked on staging, and `main` never has commits that `staging` doesn't.

1. Check the changes on the staging app.
2. An admin fast-forwards `main` to `staging`:

   ```bash
   git fetch origin
   git push origin origin/staging:main
   ```

   To release less, push an earlier `staging` commit instead of `origin/staging`. Git refuses the
   push if it isn't a fast-forward. Don't add `--force`.

3. Create a GitHub release with tag `vX.Y.Z` on `main` and generated release notes.

Don't merge pull requests into `main` or cherry-pick onto it. Squash and rebase merges both create
new commits that `staging` never gets. Hotfixes go into `staging` first and are released the same
way. If `staging` has changes that aren't ready to go out, revert them on `staging` before
releasing. On every push to `main`, the `branches` workflow fails if `main` has commits that
`staging` doesn't.

## License

[MIT](https://github.com/uwblueprint/richmond-centre-for-disability/blob/main/LICENSE)
