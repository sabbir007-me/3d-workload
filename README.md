# 3D Workfold

A Next.js site with a full-screen video hero, an animated 3D image corridor and a 3D works wheel that opens landing pages for programming languages.

**Live:** [itzsabbir.me](https://itzsabbir.me)

## Features

- Landing page with a video hero, feature bento grid and pure-CSS 3D image corridor
- Sign-in and sign-up pages with server-side validation
- Dashboard with a 3D works wheel over a Data Rain background
- Language pages with particle logos and a box-loader transition
- Light/dark theme toggle and reduced-motion support

## Tech stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, shadcn/ui and Framer Motion.

## Getting started

Requires Node.js 20.9 or newer.

```bash
git clone https://github.com/sabbir007-me/3d-workfold.git
cd 3d-workfold
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

| Script          | What it does             |
| --------------- | ------------------------ |
| `npm run dev`   | Start the dev server     |
| `npm run build` | Build for production     |
| `npm start`     | Run the production build |
| `npm run lint`  | Lint the code            |

## Routes

| Route           | Page                  |
| --------------- | --------------------- |
| `/`             | Landing page          |
| `/login`        | Sign in               |
| `/signup`       | Create an account     |
| `/dashboard`    | Works wheel           |
| `/works/[slug]` | Language landing page |

## Project structure

- `app/`: routes, layout and global styles
- `components/`: UI, landing, auth, dashboard and works components
- `lib/`: data, validation and server actions
- `scripts/generate-code-art.mjs`: generates the code artwork

## Current limitations

- Authentication is a placeholder. Any well-formed email and password are accepted, and the dashboard is not protected.
- Work stats (views, saves, status) are sample data.
