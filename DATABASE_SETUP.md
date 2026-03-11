# Database Setup — Cloud-Based Online IDE

This project uses **Convex** as the database (backend). There is no MySQL/PostgreSQL connection string. Convex is a hosted backend; you connect by creating a project and setting one environment variable.

---

## 0. Node.js version (required for Convex CLI)

**You need Node.js 20 or newer.** The Convex CLI uses features (e.g. RegExp `v` flag) that are not supported in Node 18.

- If you see: `SyntaxError: Invalid flags supplied to RegExp constructor 'v'` when running `npx convex dev`, upgrade Node:
  - **Windows:** Install [Node.js 20 LTS](https://nodejs.org/) or use `nvm-windows`: `nvm install 20` then `nvm use 20`
  - **macOS/Linux:** `nvm install 20 && nvm use 20` or install Node 20 from nodejs.org
- Check version: `node -v` (should show v20.x or v22.x)

---

## 1. Create a Convex project (database)

1. Go to **[https://dashboard.convex.dev](https://dashboard.convex.dev)** and sign in (or sign up).
2. Click **"New Project"** and give it a name (e.g. `codeforge-ide`).
3. You will see a **Deploy URL** like:  
   `https://your-project-name.convex.cloud`  
   This is your database “connection” — the app talks to Convex over this URL.

---

## 2. Link this codebase to your Convex project

1. Open a terminal and go to the **frontend** folder:
   ```bash
   cd frontend
   ```
2. Run:
   ```bash
   npx convex dev
   ```
3. When asked, log in to Convex and choose the project you created.
4. Convex will:
   - Create/update the file `convex.json` with your project name.
   - Push the schema and functions from `convex/schema.ts` and `convex/*.ts` to the cloud.
   - Print a URL like: `https://your-project-name.convex.cloud`

Keep this terminal open while developing so schema and function changes sync.

---

## 3. Set the database connection in the website

1. In the **frontend** folder, create or edit **`.env.local`** (copy from the existing env template if you have one).
2. Set the Convex URL (this is the only required variable for the database):

   ```env
   NEXT_PUBLIC_CONVEX_URL=https://your-project-name.convex.cloud
   ```

   Replace `your-project-name` with the project name from your Convex dashboard (the same one you see after `npx convex dev`).

3. Restart the Next.js dev server:
   ```bash
   npm run dev
   ```

After this, the website is connected to your Convex database. Users, snippets, execution history, and subscriptions are stored there.

---

## 4. Optional: `convex.json`

After you run `npx convex dev` once, **convex.json** in the `frontend` folder will look like:

```json
{
  "project": "your-actual-project-name"
}
```

Do not manually change the project name unless you are switching to another Convex project. The correct value is set when you run `npx convex dev` and select the project.

---

## How this matches your project definition (e.g. MINI_PROJ_FORM-3.doc)

The Convex schema in **`frontend/convex/schema.ts`** implements the data model for this cloud-based online IDE:

| Concept in project definition | Convex table / usage |
|-------------------------------|------------------------|
| Users / accounts              | `users` (Clerk ID, name, email, premium flag) |
| Subscriptions / plans        | `subscriptions` (free, pro, lifetime) |
| Code snippets                | `snippets` (title, code, language, owner, public, stars, comments) |
| Comments on snippets         | `comments` |
| Stars / likes                | `stars` |
| Code execution history       | `executionHistory` (language, code, output, status, time) |

- **Database** = Convex (tables above).  
- **Connection** = `NEXT_PUBLIC_CONVEX_URL` in `frontend/.env.local`.  
- No separate database server or connection string is needed; Convex hosts everything.

---

## Quick checklist

- [ ] **Node.js 20+** installed (`node -v`). If you see `RegExp constructor 'v'` error when running `npx convex dev`, upgrade Node.
- [ ] Convex project created at [dashboard.convex.dev](https://dashboard.convex.dev)
- [ ] `cd frontend` and run `npx convex dev` (and keep it running while developing)
- [ ] `NEXT_PUBLIC_CONVEX_URL=https://your-project-name.convex.cloud` in `frontend/.env.local`
- [ ] Restart `npm run dev` in the frontend folder

After this, the database connection is set and the **Demo Mode** banner at the top of the app disappears; the project runs on the real backend (snippets, execution history, and user data in Convex).
