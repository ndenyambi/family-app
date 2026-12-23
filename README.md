## Family App (A Genealogy App)

Author: **Nfor Nde Nyambi**

A small genealogy app for building and viewing a family tree. Users sign up, sign in, and add family members with their relationships, which render as an interactive tree.

### Features

- Email/password authentication (JWT-based sessions)
- Add, edit and relate family members to build out a tree
- Visual family tree view (`family-tree.tsx`)
- Redux Toolkit for client-side auth/app state

### Tools used

- Next.js 14.2 Pages Router
- TypeScript
- Tailwind CSS
- Redux Toolkit
- MySQL
- Prisma to connect to database

### How to run app

- Clone repo `git clone https://github.com/ndenyambi/family-app.git`
- Run `npm install`
- Configure your MySQL database and paste the `DATABASE_URL` in the .env file

  Example: `DATABASE_URL="mysql://user:password@localhost:3306/db_name"`

- Set a `JWT_SECRET` in the same `.env` file (any random string for local development)
- Run `npx prisma migrate dev` to automatically create the database table (users)
- Run `npx prisma generate`
- Finally, run `npm run dev` or build the app with `npm run build` and then run `npm start` to start the application.

#### _ENJOY!!_

---

Developed by Nfor Nde Nyambi — https://nde.ndetek.com
