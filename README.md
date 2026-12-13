This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/pages/api-reference/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `pages/index.tsx`. The page auto-updates as you edit the file.

[API routes](https://nextjs.org/docs/pages/building-your-application/routing/api-routes) can be accessed on [http://localhost:3000/api/hello](http://localhost:3000/api/hello). This endpoint can be edited in `pages/api/hello.ts`.

The `pages/api` directory is mapped to `/api/*`. Files in this directory are treated as [API routes](https://nextjs.org/docs/pages/building-your-application/routing/api-routes) instead of React pages.

This project uses [`next/font`](https://nextjs.org/docs/pages/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## API

The API is a FastAPI application that uses the Gemini API to generate a new business idea for AI Agents.

## Authentication via Clerk

The API is authenticated via Clerk. The Clerk API key is stored in the `.env` file.

to install clerk, run:
```bash
npm install @clerk/nextjs
```
to install auth middleware, run: ```npm install @microsoft/fetch-event-source```

```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_publishable_key_here
CLERK_SECRET_KEY=your_secret_key_here
```

For the /api endpoint if you are getting 500 error
check if the correct requirements are installed or not
I got the error because i forgot to import Depend from fastapi module but once i traced the error was /api call on versel i checked the logs and then checked if the correct package fastapi-clerk-auth was installed or not. if installed then check if the jwt token is added in the header request by the frontend or not. After going through the process i realized i missed to import the dpeends and pushed everything to vercel prod 
## Database via Supabase

The database is a Supabase database. The Supabase URL and API key are stored in the `.env` file.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn-pages-router) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/pages/building-your-application/deploying) for more details.

""
vercel --prod

""
example to add env variables to vercel
""
vercel add env CLERK_JWKS_URL
""

""
vercel dev
""

""
vercel logs --prod
""

""
vercel status --prod
""

""
vercel link --prod
""

""
vercel unlink --prod
""

""
vercel delete --prod
""

Now to change the application to the health ai application

install the following packages:
npm install react-datepicker
npm install --save-dev @types/react-datepicker

