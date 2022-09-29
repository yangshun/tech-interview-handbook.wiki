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
  - [Stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint)
  - [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)
  - [Optional: Tailwind Docs](https://marketplace.visualstudio.com/items?itemName=austenc.tailwind-docs)
- Use Workspace settings as source of truth for VS Code

### Directory Structure

TBD

## Front End

### React

- `Props` should be `Readonly`
- `Props` should be sorted alphabetically
- `Props` should be destructured in the component function declaration

### Form Library

TBD

### Data Querying Library

TBD