## Tech Stack

| Area | Choice | What is it |
| --- | --- | --- |
| Monorepo | [Turborepo](https://turborepo.org) | High-performance build system that allows you to break a repo into multiple smaller packages |
| Language | [TypeScript](https://www.typescriptlang.org/) | Statically typed JavaScript |
| View | [React](https://reactjs.org) | Most popular UI library |
| App Framework | [Next.js](https://nextjs.org) | React meta framework that has multiple ways of rendering |
| Styling | [Tailwind CSS](https://tailwindcss.com) | Rapidly build modern websites without ever leaving your HTML |
| Data Fetching | [React Query](https://tanstack.com/query) | A pretty sophisticated data fetching library |
| Auth | [NextAuth.js](https://next-auth.js.org) | Authentication for Next.js, supports many OAuth options |
| Type Safety | [tRPC](https://trpc.io/) | End-to-end typesafe APIs made easy |
| ORM | [Prisma](https://prisma.io) | Next-generation Node.js and TypeScript ORM |
| Database | [PostgreSQL](https://www.postgresql.org/) | Popular open source relational database |

## Development

### Git

- `main` is release branch and should remain stable at all times
- Create feature branches for your in-progress features and using the format `<username>/my-feature` (doesn't have to be your GitHub username, just use something identifiable and be consistent about it)
- Commit messages should follow the [Conventional Commits](https://www.conventionalcommits.org/) specification as much as possible
- Squash commits into a single commit before merging into `main`
- Delete your branch after merging into `main`

### Editor

- VS Code is the recommended IDE due to it's superb support for TypeScript
- Install the following extensions for VS Code, or find the equivalents for your IDE:
  - [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
  - [TypeScript Importer](https://marketplace.visualstudio.com/items?itemName=pmneo.tsimporter)
  - [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
  - [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
  - [Prisma](https://marketplace.visualstudio.com/items?itemName=prisma.prisma)
  - [Stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint)
  - [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)
  - [Optional: Tailwind Docs](https://marketplace.visualstudio.com/items?itemName=austenc.tailwind-docs)
- Use Workspace settings as source of truth for VS Code

### Directory Structure

TBD

## Front End

### Next.js

- For most imports, use `~/` which is an alias for the `apps/portal/src` instead of relative paths.

### React

- `Props` should be `Readonly`
- `Props` should be sorted alphabetically
- `Props` should be destructured in the component function declaration

### Data Querying Library

React Query.

### Form Library

TBD

## Back End

### Data Model: Prisma

We use [Prisma](https://www.prisma.io/docs), which is an ORM for JavaScript/TypeScript applications. Make sure you have the [Prisma VS Code extension](https://marketplace.visualstudio.com/items?itemName=prisma.prisma) installed, which gives you autocompletion and formatting of the `.prisma` files.

- Naming
  - Namespace/Prefix your models per project (e.g. `ResumeSomething`, `OfferSomething`, `QuestionSomething`).
  - `enum` values should be written using UPPER_SNAKE_CASE.
  - Look around and see the existing schema fields and try to be consistent about field naming, even across projects.
- Fields
  - Use camelCase for fields in `schema.prisma`. If you see some snake_case fields in `Account`, that's because of the requirements of NextAuth.js, and they are exceptions.
  - Use `cuid()` for ids, don't use `autoincrement()`. We don't want to reveal how many rows there are in a table.

#### Prisma Studio

In case you want to have an admin view of your database, run `yarn prisma studio` which will run an admin web app on http://localhost:5555.

### Server API calls: tRPC

- userIds for creator fields should always come from the session, not from a parameter.
- Prisma doesn’t have ACL (access control list), so we need to manually implement permissioning in tRPC routing code.

### Database

Set up your own local PostgreSQL database and update the `DATABASE_URL` field within the `.env` file.

#### Setting up

Run `prisma migrate dev` if it's your first time. 

#### Changing schema

1. After you change `schema.prisma`, run `prisma migrate`. Prisma will generate migration files for you and make the changes in your local database.
1. Ping @yangshun to productionize any changes.

## Auth

We're using [NextAuth.js](https://next-auth.js.org) which has integrations with many auth providers for Next.js and is super handy. Most of the time you won't need to mess with authentication since it's already done. But if you need to, here's [NextAuth.js' official demo site](https://next-auth-example.vercel.app/) and the [source code on GitHub](https://github.com/nextauthjs/next-auth-example).