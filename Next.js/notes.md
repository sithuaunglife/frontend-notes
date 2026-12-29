# Next.js

## Facts
- Next.js is a React framework for building web applications.
- Next.js is one of the most popular React frameworks in the world.
- Next.js can be used for frontend-only applications.
- Next.js can also be used for full-stack web applications.
- Next.js supports Server-Side Rendering (SSR), Static Site Generation (SSG), and API routes.
- ```layout.tsx``` applies persistent UI only to its folder and children (downward), and it unmounts completely when you leave that route segment.
- Next.js relies on the app/ routes. features/ is just imported by routes. Anything outside app/ is invisible to Next.js routing.
- Next.js routing automatically passes the output of ```page.tsx``` as children to its nearest ```layout.tsx```.
- In Next.js App Router, ```layout.tsx``` and ```page.tsx``` are Server Components by default (often SSR), and interactivity is added by nesting Client Components using "use client".
- In the Next.js App Router, Keep ```layout.tsx``` and ```page.tsx``` as Server Components (SSR by default) without "use client", and put all interactivity inside Client Components under features/.
- Without ```"use client"``` a component cannot have interactivity (state, effects, event handlers).
- If you want to use children inside a feature layout component, then you must explicitly wrap the child content with that layout component.
- The Next.js App Router automatically injects children, while in normal React components you must manually wrap and pass children.
- In Next.js App Router, if the page changes based on data use dynamic route, if the page never changes use normal route.
- A dynamic route defines a variable URL; the page receives params.id and, if no matching data exists for that value, it returns a real 404.
- ```<Link> </Link>``` is for navigating (hopping) to another route when the user clicks that link.
- Next.js route files use lowercase file names (e.g. page.jsx), while the exported function inside the file must use PascalCase (e.g. export default function Page()).
- ```"use client"``` does NOT block data fetching. Client Components can fetch data normally.
- In Next.js App Router, route files (page.jsx) should live under app/. Feature folders should contain reusable UI and logic, not route files.
- Modern routers (Next.js App Router, TanStack Router) separate routing files from feature/UI files. Routes define navigation; features define behavior and UI.
- When fetching API data from Client Component ("use client") ```useEffect``` is needed if you want an API call to run automatically without user interaction, with user interaction you don't need ```useEffect```. When fetching API data from Server Component (no "use client") you don't need to use ```useEffect```.
- Frontend development mainly focuses on client-side behavior and UI, while still interacting with server-side logic for data and rendering when needed.
- Layouts can be composed either feature-first (components with children) or route-first (route layouts combining components), depending on whether structure or reuse is the priority.
- In feature-first composition, parent components must be reused manually, while in route-first (Next.js App Router), layouts automatically provide `children` at the route level.
- Hydration errors usually happen when interactive shadcn components (dialogs, dropdowns, comboboxes) are rendered on the server, so the page or section must be a Client Component.
- In Next.js, files named page.tsx must export a Page() component to register the route.
- API connection requires .env.local because NEXT_PUBLIC_* variables (e.g. NEXT_PUBLIC_BASE_URL=<API_URL>) are injected at build time and are unavailable without explicit definition.
- In edit or detail routes, a dynamic parameter such as an ID or slug ```[id]``` is required to uniquely identify which resource should be displayed or modified.
- If you want ```useParams()``` to return something, you must have a dynamic segment wrapped in [] in your route when using Next.js.
- useSearchParams() reads query string values from the URL (the part after ?).
- If using ```href``` in Link you don't need to ```router.push()``` manually Next.js handles client-side navigation automatically for you.
- All values coming from the URL (query strings or route params) are always strings. Convert them to the correct type in your application if needed.
- Next.js app deployment: Node.js → runs the app, npm → already included out of the box with Node.js, pnpm → if you want to use pnpm you need to install pnpm, MySQL and MongoDB → databases, Nginx → web server, Redis → in-memory database used for caching and fast data access, PM2 → process manager to keep Node.js app running, Supervisor → process control system to monitor and restart processes, Certbot → used to generate SSL certificate for HTTPS, Cloudflare → used for DNS, CDN, and SSL protection.
- Route navigation usually causes the current page component to unmount and the next page to mount. However in Next.js shared layouts persist and do not unmount during navigation.
- ```searchParams``` limit controls how many items (and matching skeleton loaders) should be displayed per page so the loading UI stays consistent with the expected paginated content.
- When using filters with API data fetching, backend pagination can limit the returned dataset. Use things like ```limit=100``` to fetch full dataset so filter can work correctly.
- Never bind filter option fetching to searchParams.
- Next.js image optimization sometimes fails when fetching images from MinIO. Use `unoptimized` to load the image directly from the source URL.
- If all dynamic `[id]` routes suddenly return 404 after code changes, restart the Next.js dev server first, as the issue may be caused by stale route caching rather than broken code.
- Next.js Build with Bun. `bun run build` executes the `build` script in `package.json` (e.g. `next build`). `bun build` uses Bun's bundler directly and requires an entry file. For Next.js projects, use `bun run build` instead of `bun build`.
- You can use URL query parameters to control frontend functionality, such as filtering, searching, and sorting, based on parameters defined or supported by the backend.
- `<Suspense>` is used to display fallback UI while asynchronous components or data are loading, such as a table skeleton.
- When encountering persistent Next.js build or development issues, try deleting the `.next` cache folder and restarting the development server. If dependency-related issues persist, reinstall `node_modules`.

## Syntax
**Route Groups – ()**
```txt 
src/
 └─ app/
     └─ (dashboard)/
         ├─ layout.tsx        ← dashboard layout
         ├─ dashboard/
         │   └─ page.tsx      ← /dashboard
         └─ example/
             └─ page.tsx      ← /example
```
- () creates a route group that does not appear in the URL
- Used to organize routes and share layouts without changing paths
- All routes inside (dashboard) use layout.tsx
- Folder names inside the group (dashboard, example) become actual routes


**Dynamic Routes - []**
```txt
src/
 └─ app/
     └─ users/
         └─ [id]/
             └─ page.tsx      ← /users/:id
```
- ```[id]``` creates a dynamic route segment
- The folder name inside [] becomes a URL variable
- The URL can be - ```/users/1``` or ```/users/abc```
- The page receives the value through params.id
- The route matches the URL shape, not the data
- The page decides - data exists → render, data missing → return a real 404 (notFound())


**Dynamic Import – Disable SSR (Hydration Fix)**
```js 
import dynamic from "next/dynamic";

const ProfileDropdown = dynamic(
  () => import("@/features/dashboard/components/profileDropdown"),
  { ssr: false }
);
```
- Disables server-side rendering for the component
- Renders the component only on the client
- Use when hydration errors are caused by client-only behavior (e.g. window, document, portals, browser-only UI libraries)


**Interactivity injection into SSR layouts**
```tsx 
// features/dashboard/InteractiveLayout.tsx
"use client";

export default function InteractiveLayout() {
  return <button onClick={() => alert("clicked")}>Click</button>;
}
```
```tsx 
// app/dashboard/layout.tsx (Server Component)
import InteractiveLayout from "@/features/dashboard/InteractiveLayout";

export default function DashboardLayout({ children }) {
  return (
    <>
      <InteractiveLayout />
      {children}
    </>
  );
}
```
- Inject Client Components ```"use client"``` into App Router layouts (Server Components) to enable interactivity.
- Server Components define structure & data
- Client Components inject behavior


**Dynamic route**
```tsx
const examples = {
  "1": { title: "Apple" },
  "2": { title: "Banana" },
  "3": { title: "Cherry" },
};

export default function Page({
  params,
}: {
  params: { id: string };
}) {
  const data = examples[params.id];

  if (!data) {
    return <h1>Not found</h1>;
  }

  return <h1>{data.title}</h1>;
}
```
- Route matches → page renders
- id exists → data shown
- id missing → fallback UI

Let's use this route: 
```bash
app/examples/[id]/page.tsx
```
And this URL:
```bash
/examples/3
```
- What Next.js does:
- Sees /examples/3
- Matches it to /examples/[id]
- Extracts id = "3"
- Renders page.tsx
- Passes { params: { id: "3" } }


**Fetch data from API using async ("use client")**
```jsx
"use client";

import { useEffect } from "react";

const FakeStore = () => {
  useEffect(() => {
    const fetchData = async () => {
      const res = await fetch("https://fakestoreapi.com/products/1");
      const data = await res.json();
      console.log(data);
    };

    fetchData();
  }, []);

  return <div>Fake Store</div>;
};

export default FakeStore;
```
- Fetching data from API using ```useEffect```.
- It is needed if you want an API call to run automatically without user interaction.


**Next.js Server Component fetching data API using async (no "use client")**
```jsx
// app/products/page.tsx
const ProductsPage = async () => {
  const res = await fetch("https://fakestoreapi.com/products/1");
  const product = await res.json();

  return (
    <div>
      <h1>{product.title}</h1>
    </div>
  );
};

export default ProductsPage;
```
- Fetching data from API.


**Next.js Layout Auto Wrapper**
```ts
// app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <>
      <Header />
      {children}
    </>
  )
}
```
- In Next.js App Router, every layout.tsx is a parent wrapper
- You do not manually wrap pages
- It auto wrap pages for you
- ```children``` are automatically injected by Next.js routing system 
- Each route segment can have its own layout
- Layouts nest automatically


**Banner Image URL**
```tsx
src={
  image
    ? `https://minio.teapos.shop/web-pos-api/${image}`
    : "https://upload.wikimedia.org/wikipedia/commons/8/89/Portrait_Placeholder.png"
}
```
- Use this pattern when the backend returns only the image filename (e.g. `abc123.jpg`)
- If the backend already returns a full image URL (e.g. `https://minio.teapos.shop/web-pos-api/abc123.jpg`), use: `src={image}`
- Always check the API response before deciding which approach to use


**Next.js Image Configuration**
```tsx
images: {
  remotePatterns: [
    {
      protocol: "https",
      hostname: "s3.teapos.store",
      pathname: "/**",
    },
  ],
}
```
- `next/image` only allows images from trusted domains.
- If the backend changes the image storage domain (e.g. server migration or new S3/CDN), update `images.remotePatterns` in `next.config.ts`.
- Restart the Next.js dev server after changing `next.config.ts`.

## Terminal Commands
### Terminal tool name 1

**Heading 1**
```bash
 <!-- code here -->
```
- Description


**Heading 2**
```bash
 <!-- code here -->
```
- Description


### Terminal tool name 2

**Heading 1**
```bash
 <!-- code here -->
```
- Description


**Heading 2**
```bash
 <!-- code here -->
```
- Description

## Tools
- Notes

## My Confusion & Understanding

-Confusion:Example note

Understanding:Example note

-Confusion:Example note

Understanding:Example note




