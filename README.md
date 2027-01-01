# Social Media App

A social feed built with the Next.js app router and TypeScript.

## Features

- Registration and sign-in
- Feed of posts
- Profile page
- Single-post page at `/single/[id]`

## Built with

Next.js 14, TypeScript, Redux Toolkit, Material UI, Formik, Axios

The posts API is provided by Route Academy (`linked-posts.routemisr.com`).

## Run it

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## What is inside

| File | What it does |
|---|---|
| `src/app/(pages)` | Login, register, profile and single post |
| `src/app/page.tsx` | The feed |
| `src/app/_components` | Navbar and post details |
| `src/redux/store.ts` | Redux store |
| `src/redux/slices` | State and requests for login and posts |
| `src/interfaces` | TypeScript types |
