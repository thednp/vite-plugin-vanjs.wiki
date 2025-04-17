## Hydration

The **vite-plugin-vanjs** plugin enhances VanJS's hydration capabilities. As explained in [this discussion](https://github.com/vanjs-org/van/discussions/435), we needed to identify ways to improve the very basic hydration implementation in VanJS so that the first page load is not influenced by any major layout shift.


### How Hydration Works

VanJS [hydrate](https://vanjs.org/ssr#hydration) usually targets a single server-rendered HTMLElement and replaces it with a client side rendered one. You are expected to know before hand which elements have events or state attached and create a special function to be executed on hydration. For a complex application this isn't very practical, but can be workable hydrating the entire app at the cost of some layout shifts.

To solve this issue, our plugin will break hydration in two distinct phases:

1. **Initial Hydration**
   - During the first page load, a server-rendered target is "hydrated" with event listeners and reactive bindings.
   - A hydration target is now root element like `document.body` or `<div id="app" />` instead of a particular button or form.
   - Interactive elements use a special `data-hk` attribute to signal their need for state, context or events.
   - The `data-h` attribute is used to track hydrated targets, after the initial hydration, all targets get this attribute.
   - A diffing algorithm matches the client-side virtual DOM with server-rendered DOM. The server-rendered target is compared with the client-rendered counterpart to identify DOM trees that need to be updated. This is to make sure we capture not only small pieces of state or events, but also any relevant application context.
   - Metadata tags state is initialized in this phase. This is to make sure that subsequent updates don't produce duplicate tags or other inconsistencies.

2. **Subsequent Updates**
   - After initial hydration, updates replace children directly with no diffing, basically what VanJS does its own way.
   - The `data-h` attribute helps distinguish between initial and subsequent hydrations.
   - New meta tags from new pages override the existing ones effortlessly.


### Special Head Handling

The hydration process includes special handling for `<head>` elements:

1. **Style/Link Tags**
   - Preserves existing styles to prevent FOUC (Flash of Unstyled Content)
   - Manages stylesheets loading with proper fallbacks
   - Handles both `<style>` and `<link>` elements distinctly

2. **Meta Tags**
   - Non-style/link tags are processed separately
   - Maintains document metadata without disrupting styles


### Async Content

The hydration system supports Promise-based content. More details soon.


### Technical Details

The plugin creates proxies for both server and client environments to ensure consistent behavior:

```ts
// Server-side component with event
import van from '@vanjs/van'

function Button() {
  const { button } = van.tags
  // The proxy automatically adds data-hk
  return button({ onclick: () => console.log("click") }, 
    "Click me"
  )
}

// Manual data-hk for pure DOM events
function PureButton() {
  const { button } = van.tags
  return button({ 
    "data-hk": "",  // manual attribute for DOM events
    onclick: (e) => e.target.addEventListener("click", () => console.log("click")) 
  }, "Click me")
}
```

**Key implementation details**:
* Proxies wrap both `mini-van` (server) and `vanjs-core` (client) objects
* The `data-hk` attribute is automatically added to elements with:
  - Event handlers (`onclick`, etc.)
  - State bindings
  - Context dependencies
* Manual `data-hk` is needed only for pure DOM event listeners
* Simple attribute-based hydration instead of complex keys
