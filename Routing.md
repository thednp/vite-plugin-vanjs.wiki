The **vite-plugin-vanjs** plugin provides file system routing, configurable route load and/or preload, code splitting and lazy loading, all via the exported `@vanjs/router` module. This functionality is still under development, but it manages to work with both Server Side Rendering (SSR - when using an appropriate starter template), as well as Client Side Rendering (CSR/SPA - your classic VanJS app), as we'll see in the examples below.


## Router

The `Router()` is an outlet that returns a `<main id="main" />` element which usually renders page contents, but also acts as a Suspense and ErrorBoundary for your application. It can work with props like any other `van.tags` instance, will handle your file system routing and should work with JSX as well.

Assuming you are using the basic setup described in the [quick start](/thednp/vite-plugin-vanjs/wiki/Quick-Start) guide, here's a basic example, let's create an `app.ts`:

```ts
// src/app.ts
import van from "vanjs-core";
import { Router } from "@vanjs/router";

function App() {
  // the Router is the main application outlet
  return Router();
}

// render the app
van.add(document.getElementById("app"), App());
```
This won't do anything yet, your app will only show that no route was found. We need to create a specific file structure and define routes.

Notes:
* the `data-h` and `data-root` are reserved attributes for `Router` and are internally used for hydration and other functionality;
* you don't need to use a separate outlet component for [file system routing](#filesystem-routing);
* the Router initializes head metadata before matching routes or executing lifecycle methods, ensuring proper tag management from the start.


## Route

The `Route()` allows you to register new routes, checks if you have duplicates and is also used internally by the file system routing functionality.

Here's an updated `src/app.ts` with routes definitions:

```ts
// src/app.ts
import van from "vanjs-core";
import { Router, Route } from "@vanjs/router";

// define routes
Route({ path: '/', component: () => van.tags.div('Hello VanJS') });
Route({ path: '*', component: () => van.tags.div('404 - Page Not Found') });

function App() {
  return Router();
}

// render the app
van.add(document.getElementById("app"), App());
```
Notes:
* if you have a complex structure, you can define your routes in a `src/routes.ts` file and `import "./routes"` in your `src/app.ts`;
* in this example we've showcased some static components, but there are other ways to register routes for your page components, as well as a certain level of opinionated implementations, so continue on this guide to learn more.


## Page Component

Just like any other VanJS component, you can define page components in the `src/pages` folder, so let's create it and add your first page. Here's how a page component usually looks like, pay attention to the comments:

```ts
// src/pages/home.ts
import van from "vanjs-core";

export const route = {
  preload: async (params: Record<string, string>) => {
    // in most cases you may want to enforce user access control
    console.log('Home preload triggered', params);
  },
  load: async (params: Record<string, string>) => {
    // Load data if needed
    // you might want to cache this data
    console.log('Home load triggered', params);
  }
}

export const Page = () => {
  const { div, h1, p } = van.tags;

  return [
    div({ class: "flex h-screen" },
      div({ class: "p-4 m-auto text-center" },
        h1({ class: "text-5xl font-bold my-8" }, "Hello World!"),
        p({ class: "my-8" }, "This is a simple VanJS component page."),
      ),
    ),
  ];
};
```

**route**
The exported `route` object allows you to register two preloaders: `preload` and `load`; these functions run before rendering the `Page()` component in both server and client.
* `preload` - is supposed to be used for authentication, access controls;
* `load` - is supposed to be used to load data for the `Page()` component to consume, more on that in the [Data](#data) section.

**Notes**
* **important**: the router [unwraps](#unwrap) page content to help simplify the document structure; that is why we wrapped all elements in an array (`[]`) closure so the router outlet won't unwrap; if we didn't do that, the `<div class="flex h-screen">` would be removed from the markup and only its children will be rendered; 
* the page component must export *route* and *Page* when you need to set preloaders, otherwise you can export the component as *default*; this is to make sure the router renders what it expects, but also vite won't warn you about unusual exports during development, build or any other runtime.


## Layout Component

Each layout file should export a **Layout** component, for instance as in the examples above:

```ts
// src/routes/admin.ts
// applies to all routes in the src/routes/admin/ folder
import van from "vanjs-core";

export const Layout = ({ children }) => {
  const { div, header, footer, nav } = van.tags;
  return div(
    header(
      nav(
        // navigation items
      )
    ),
    div({ class: "content" },
      children
    )
    footer("Copyright © YourBrand")
  );
};
```

When using file [system routing](#filesystem-routing), your routes are created automatically at build or vite dev server start time, but you can also create them manually to use the layout with your page components:

```ts
import { Route, lazy } from "@vanjs/router";
import { Layout } from "./components/layout";
import { Page } from "./pages/home";

Route({
  path: "/",
  component: () => Layout({ children: Page() }),
});
```


## Lazy Loading

The `lazy()` allows you to register lazy components and enables code splitting for a great boost to your app load performance. If your main JS bundle goes over the 20Kb mark, page load metrics usually go down, and this is the solution to go for.

In the `src/pages` folder we create a new file `src/about.ts` that we can register as a lazy component:

```ts
// src/pages/about.ts
import van from "vanjs-core";

export const route = {
  preload: async (params: Record<string, string>) => {
    console.log('About preload triggered', params);
  },
  load: async (params: Record<string, string>) => {
    console.log('About load triggered', params);
  }
}

export function Page() {
  const { div, h1, p } = van.tags;
  return div(
    h1('About page'),
    p('This is the about page'),
  )
}
```

Now let's update the `src/app.ts` to register this as a lazy component.

```ts
// src/app.ts
import van from "vanjs-core";
import { Router, Route, lazy } from "@vanjs/router";

// * A lazy route for the / (index) page
Route({ path: '/', component: lazy(() => import('./pages/index')) });

// * A lazy route for the /about page
Route({ path: '/about', component: lazy(() => import('./pages/about')) });

// * A lazy route for the /not-found page with custom layout
Route({
  path: "*",
  component: lazy(() => {
    return async () => {
      const IndexModule = await import("./pages/index");
      const LayoutModule = await import("./components/layout");
      const { Page, route } = IndexModule;
      const { Layout } = LayoutModule;
      return Promise.resolve({
        route,
        Page: () => Layout({ children: Page() })
      })
    }
  })
});

function App() {
  return Router();
}

// render the app
van.add(document.getElementById("app"), App());
```


## routerState

The `routerState` is an object with a `van.state` instance for each of its main properties:
* **pathname**: a state of the current path,
* **searchParams**: a state which consists of an `URLSearchParams` instance,
* **params**: a state with parameters of the current page.
* **loading**: a loading state boolean to indicate whether the router is executing the route preloaders. It's also used internally to protect the data fetching lifecycle from repeated `pathname` and / or `searchParams` changes and have the hydration follow naturally and patiently untill the data is available.

This state is internally used by the router outlet, the route preloaders and other utilities like [navigate](#navigate) and soon to come "redirect".

Access parameters in your page components and its preloaders:
```ts
// src/routes/blog/[id].ts
import van from "vanjs-core";

export const route = {
  preload: async (params: Record<string, string>) => {
    console.log("Preload params:", params.id)
  },
  load: async (params: Record<string, string>) => {
    console.log("Load params:", params.id)
  }
};

export const Page = () => {
  const { div } = van.tags;
  const params = routerState.params;
  return div(`Blog post ${params.id}`);
};
```


## Anchor

The `A()` is a VanJS component which extends the `van.tags.a` and enables client side routing. In other words, when using the `van.tags.a` instance, your app will work like a classic multi page app (MPA).  As a quick note, we call it "A" to be different from "Link" from [@vanjs/meta](/thednp/vite-plugin-vanjs/wiki/Metadata).

**What it actually does**
* When clicked, it will modify the `routerState` to trigger rendering another page content into the router outlet.
* When hovered, if it points to a lazy component, it will preload that component; this is to store the component in the browser cache to have it ready to render when used clicks that particular `A` component.
* It uses an ARIA compliant attribute `aria-current="page"` to enable easy active styling and to highlight the fact that the user is currently on that particular page.
* **preventDefault()** is invoked by default.

**Example**
```ts
// src/pages/about.ts
import van from "vanjs-core";
import { A } from "@vanjs/router";

export function Page() {
  const { div, h1, p } = van.tags;
  return div(
    h1('About page'),
    p('This is the about page'),
    A({ href: "/" }, "Home"),
  )
}
```


## navigate

The `navigate()` allows you to change the router state programmatically. This is mostly used by client side scripting and has no effect during the server side rendering.

**Example**
```ts
// src/pages/about.ts
import van from "vanjs-core";
import { navigate } from "@vanjs/router";

export function Page() {
  const { div, h1, p, button } = van.tags;
  return div(
    h1('About page'),
    p('This is the about page'),
    button({ onclick: navigate("/", { replace: true }) }, "Home"),
  )
}
```
When the "replace" option is `true`, it will clear the browser navigation history and is `false` by default.


## Data
The `@vanjs/router` provides a thin data layer via the [Page Component](#page-component) `route` property. On the other hand [Layout Component](#layout-component) only executes its `route.preload` and `route.load` but the router expects no data from it. Let's look at an example:

```ts
// src/routes/blog/[id].ts
import van from "vanjs-core";
import { useRouteData, routerState, dataCache } from "@vanjs/router";

export const route = {
  preload: async (params: Record<string, string>) => {
    // Tip: usually this should check for authentication
    console.log("Preload params:", params.id)
  },
  load: async (params: Record<string, string>) => {
    // Optional: clear the cache and load new data
    // dataCache.delete(routerState.pathname)
    return await fetch(`/api/posts/${params.id}`)
      .then(res => res.json());
  }
};

type Post = {
  title: string;
  content: string;
}

export const Page = () => {
  const { div, h1, p } = van.tags;
  const data = useRouteData<Post>()!;
  return div(
    h1(data.title),
    p(data.content)
  );
};
```
The `load` **must** return a value in order for the router to pick the data, cache it and provide it to be consumed by `useRouteDate()`.

In SSR mode this value is cached on the server and provided to the client for hydration to eliminate the "double-data problem".
See [create-vanjs](https://github.com/thednp/create-vanjs/) SSR examples.


## unwrap

The `unwrap()` utility is internally used to help in two main cases:

1. **Match the hydration root** to easily invoke a `root.replaceChildren(...newChildren)` (root is a `<main />` element returned by the `Router()`).
2. **Match the `van.add` or `van.hydrate`** expected arguments.

Your page components may return various types of content structures, some return an `Array`, others return a single HTMLElement. The `unwrap` utility makes sure to always provide `van.add` with the exact same type of arguments every time.

**Example component returning `HTMLElement`**
```ts
import van from "vanjs-core";

// Returns a HTMLDivElement
const Component1 = () => {
  const { div, p } = van.tags;
  return div(
    p("Hello"),
    p("World")
  );
};

// Removes the parent div in the markup structure
const component1Result = unwrap(Component1());
// => { children: [p, p] }

const root = document.getElementById("main");

// we add 2 paragraphs to the root
van.add(root, ...component1Result.children);
```

**Example component returning `Array<HTMLElement>`**
```ts
import van from "vanjs-core";

// Returns an Array<HTMLDivElement>
const Component2 = () => {
  const { div, p } = van.tags;
  return [
    div(
      p("Hello"),
      p("World")
    )
  ];
};

// Keeps the parent div in the markup structure
const component2Result = unwrap(Component2());
// => { children: [div] }

const root = document.getElementById("main");

// we add the entire structure to the root
van.add(root, ...component2Result.children);
```


## Helper Functions

### isCurrentPage

The `isCurrentPage()` helper checks if the current route exactly matches the provided page name, including pathname and search parameters.

```ts
import { isCurrentPage } from '@vanjs/router'

// Returns true only if pathname AND search params match exactly
const isActive = isCurrentPage('/blog/post-1?page=2')
```

### isCurrentLocation

The `isCurrentLocation()` helper checks if the current route is related to the provided page name. It returns true if the current pathname includes the page name or if the page name includes the current search parameters.

```ts
import { isCurrentLocation } from '@vanjs/router'

// Returns true if pathname includes the page name OR page name includes current search params
const isRelated = isCurrentLocation('/blog') // matches /blog, /blog/post-1, etc.
```

## FileSystem Routing

Our latest addition to the pack is file-system routing. It can do everything explained above just by using the proper file structure. Here's how it works: on development server start, it will scan a designated folder for page components and layouts and register your routes automatically; on any change in the structure of that folder, it will be re-scanned and your routes updated via hot module replacement.

**Note**: The plugin also exports `FileSystemRouter` alongside `Router` for advanced use cases.

### Directory Structure

By default, the plugin looks for routes in the `src/routes` folder. You can configure this in your `vite.config.ts`:

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import vanjs from 'vite-plugin-vanjs';

export default defineConfig({
  plugins: [
    vanjs({
      routesDir: "src/routes",                    // (default)
      extensions: ['.tsx', '.jsx', '.ts', '.js'], // (default)
      excludeRoutes: [],                          // (default)
      excludeRoutesProd: [],                      // (default)
    })
  ],
});
```
* **routesDir**: the "src/pages" and "src/routes" are preferable since most starter templates and other frameworks alike use them, but more importantly our prerenderer is configured with these;
* **extensions**: the option is intended to optimize heavily complex apps, for instance when you only use `.js` files in your `routesDir`, there is no point in checking other extensions;
* **excludeRoutes**: routes to be excluded in all environments
* **excludeRoutesProd**: routes to be excluded in "production" only (`process.env.NODE_ENV`);


### Route Patterns

1) **Basic Routes**
```
src/routes/
├── index.ts         # / (home page)
├── about.ts         # /about
└── contact.ts       # /contact
```

2) **Nested Routes**
```
src/routes/
├── blog/
│   ├── index.ts     # /blog
│   ├── [id].ts      # /blog/:id (dynamic route)
│   └── draft.ts     # /blog/draft
└── index.ts         # /
```

3) **Layout Routes**
```
src/routes/
├── admin/
│   ├── index.ts     # /admin
│   ├── users.ts     # /admin/users
│   └── [...all].ts  # /admin/* (catch all in /admin)
├── admin.ts         # layout for /admin/*
└── index.ts         # /
```

4) **Grouped Routes**
```
src/routes/
│── (root)/          # grouped routes with shared layout
│   ├── index.ts     # /
│   ├── about.ts     # /about
│   └── [...all].ts  # /* (catch all)
└── (root).ts        # layout for grouped routes
```

5) **Dynamic Routes**
```
src/routes/
├── blog/
│   ├── [id].ts           # /blog/:id
│   └── [...all].ts       # /blog/* (catch-all)
└── users/
    └── [userId]/
        └── [postId].ts   # /users/:userId/:postId
```

