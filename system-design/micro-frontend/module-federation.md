I've read the Webpack 5 [Module Federation documentation](https://webpack.js.org/concepts/module-federation/?utm_source=chatgpt.com), including its motivation, low-level architecture, shared dependencies, dynamic remotes, public paths, and troubleshooting sections.

The article is particularly relevant for senior frontend system-design interviews because it explains not just _what_ Module Federation does, but _how multiple independently built applications work together at runtime_.

I'll explain it using a React-based enterprise application, similar to a system containing Quoting, Order Management, RFQ, and other independent business modules.

# **1. What problem does Module Federation solve?**

Imagine your company has an enterprise application with four major modules:

- Quoting
- Order Management
- RFQ Management
- Customer Management

Initially, all four modules belong to a single React application.

Traditional monolithic frontend

**React Application**

Quoting

Order Management

RFQ

Customer Management

One build pipeline • One deployment unit

Suppose the RFQ team changes its UI.

In a tightly coupled monolithic setup, the usual process might be:

1. Rebuild the application.
2. Run tests for the complete application.
3. Deploy the complete application.
4. Potentially coordinate with other teams.

As the application grows, build times and deployment coordination can become expensive.

**Module Federation solves the build-time coupling problem by allowing independently compiled applications to share and consume JavaScript modules at runtime.**

Micro-frontend architecture using Module Federation

**Host Application (Shell)**

Navigation • Authentication • Routing

Quoting Remote

Independent build + deployment

Orders Remote

Independent build + deployment

RFQ Remote

Independent build + deployment

Customers Remote

Independent build + deployment

Now the RFQ team can build and deploy its own frontend independently, assuming the change remains compatible with the host and other modules.

The host dynamically loads the RFQ module when needed.

This is the article's central idea:

> Multiple separately compiled builds can work together as one application.

One important distinction: **Micro-frontends are an architectural pattern; Module Federation is a mechanism for implementing that pattern.**

# **2. Understanding Host, Remote, Local and Shared Modules**

These four terms are fundamental.

| Term          | Simple meaning                                      | Example                   |
| ------------- | --------------------------------------------------- | ------------------------- |
| Host          | Application consuming another application's modules | Main enterprise dashboard |
| Remote        | Application exposing modules for other builds       | RFQ frontend              |
| Local module  | Code compiled as part of the current build          | Host's Sidebar component  |
| Shared module | Dependency made available across builds             | React, React DOM          |

A remote can also be a host. For example, your Quoting application could consume an independently deployed Pricing component.

The roles aren't mutually exclusive.

## **Example: Host loading a Remote**

Suppose these applications exist:

```
host-app/
  src/App.jsx

rfq-app/
  src/RFQDashboard.jsx
```

The RFQ application exposes its component:

```
// rfq-app/webpack.config.js

new ModuleFederationPlugin({
  name: "rfq",
  filename: "remoteEntry.js",
  exposes: {
    "./RFQDashboard": "./src/RFQDashboard",
  },
});
```

The host declares the remote:

```
// host-app/webpack.config.js

new ModuleFederationPlugin({
  name: "host",
  remotes: {
    rfq: "rfq@https://rfq.example.com/remoteEntry.js",
  },
});
```

Now the host can consume it:

```
import React, { Suspense } from "react";

const RFQDashboard = React.lazy(
  () => import("rfq/RFQDashboard")
);

function App() {
  return (
    <Suspense fallback={<p>Loading RFQ...</p>}>
      <RFQDashboard />
    </Suspense>
  );
}
```

Notice something interesting:

```
import("rfq/RFQDashboard");
```

**The RFQ component does not exist in the host's source code or build output.**

Webpack knows how to locate it because we configured `remotes`.

At runtime, the browser fetches the remote's JavaScript, and React renders it as part of the host application.

This is the core power of Module Federation.

# **3. What is&#x20;**`remoteEntry.js`**&#x20;and how does it work?**

This is one of the most important concepts to understand for interviews.

Think of `remoteEntry.js` as the **entry point and runtime interface for a remote application**.

It is not necessarily the bundle containing all the remote application's code.

Instead, it exposes a container interface that Webpack uses to locate and load the requested modules.

Simplified runtime loading sequence

Host: import("rfq/RFQDashboard")

Fetch remoteEntry.js

[https://rfq.example.com/remoteEntry.js](https://rfq.example.com/remoteEntry.js?utm_source=chatgpt.com)

Initialize shared dependencies

Connect the host and remote's share scope

Load the requested remote chunk(s)

Download the implementation if needed

Evaluate module and render component

In slightly more detail:

1. The host reaches a code path that needs `RFQDashboard`.
2. Webpack's runtime checks whether the remote container is already loaded.
3. If necessary, it loads `remoteEntry.js`.
4. It initializes the shared dependencies.
5. It requests the exposed module from the remote container.
6. Additional JavaScript chunks are downloaded when required.
7. The module executes, and React can render the component.

This makes independent deployments possible because the host can consume a new compatible remote build without recompiling itself.

**Important caveat:** The remote URL and browser/CDN caching policies determine when the new deployment becomes visible. It isn't guaranteed that every user switches to the latest remote immediately.

# **4. Two stages of remote-module loading**

The article makes a distinction that can be confusing initially.

It says a remote module's loading is split into:

1. Asynchronous loading
2. Synchronous evaluation

Let's understand the difference.

### **Stage 1: Asynchronous loading**

```
const modulePromise = import("rfq/RFQDashboard");
```

Webpack may need to retrieve files from a remote server.

Network operations are asynchronous.

### **Stage 2: Synchronous evaluation**

Once the required code has been fetched, Webpack can execute the module factory:

```
const factory = await container.get("./RFQDashboard");
const module = factory();
```

Here `get()` asynchronously obtains the module factory, while calling `factory()` evaluates the module synchronously.

The important detail is that module evaluation follows JavaScript's normal dependency execution rules.

It doesn't suddenly change the logical evaluation order just because the implementation came from another application.

This allows developers to move a module from a local build to a remote build without fundamentally changing its JavaScript execution semantics.

# **5. Understanding&#x20;**`ModuleFederationPlugin`**&#x20;configuration**

The article introduces three building blocks:

| Plugin                     | Responsibility                              |
| -------------------------- | ------------------------------------------- |
| `ContainerPlugin`          | Exposes modules from a build                |
| `ContainerReferencePlugin` | Allows a build to consume remote containers |
| `ModuleFederationPlugin`   | Combines both capabilities                  |

In most React applications, you'll use `ModuleFederationPlugin` rather than configuring the two lower-level plugins manually.

Consider this configuration:

```
new ModuleFederationPlugin({
  name: "rfq",
  filename: "remoteEntry.js",
  exposes: {
    "./RFQDashboard": "./src/RFQDashboard",
  },
  remotes: {
    orders: "orders@https://orders.example.com/remoteEntry.js",
  },
  shared: {
    react: { singleton: true },
    "react-dom": { singleton: true },
  },
});
```

Here's what each option means:

- `name`: Identifies the remote container.
- `filename`: Names its generated container entry.
- `exposes`: Specifies which local modules other applications may import.
- `remotes`: Declares external containers this application can consume.
- `shared`: Configures libraries that builds can reuse.

Notice that this RFQ application both exposes `RFQDashboard` and consumes the Orders remote.

**That's why the documentation says every build can act as both a container and a consumer.**

# **6. Shared dependencies and Share Scopes**

This is arguably the most important architectural concept in the entire article.

Imagine three independently deployed applications:

- Host — React 18.3.1
- RFQ — React 18.3.1
- Orders — React 18.3.1

Without dependency sharing, each application could download its own React implementation.

Without sharing

Host

React copy

RFQ

React copy

Orders

React copy

Three React copies

With sharing

Host

RFQ

Orders

Shared React

One runtime instance

One React copy when compatible

Why is this important?

First, it can reduce duplicated JavaScript downloads.

Second, some libraries require consistent runtime instances.

For example, React Hooks can break when a component uses one React instance but the renderer uses another incompatible instance.

## **What is a Share Scope?**

A share scope is essentially a **runtime registry of available shared library versions**.

A simplified conceptual representation:

```
const shareScope = {
  react: {
    "18.3.1": {
      get: /* module factory getter */,
      from: "host",
      eager: false,
    },
  },
};
```

The article explains that Webpack uses this registry to coordinate dependencies.

Suppose the host contributes React 18.3.1 to the registry.

When the RFQ remote initializes, it receives the same registry object and can register its own provided dependencies.

When the Orders remote initializes, it joins that same registry.

This means sibling remotes can share dependencies through their common host.

### **What happens when versions differ?**

Suppose the shared registry contains:

```
react:
  18.3.1
  19.0.0
```

If one consumer requires React `^18.0.0`, Webpack can select the highest compatible React 18 version.

If another requires `^19.0.0`, it can select a compatible React 19 version.

However, that doesn't mean two React versions are safe to use within one integrated component tree.

For React applications, we generally want consistent sharing.

A more realistic configuration is:

```
shared: {
  react: {
    singleton: true,
    requiredVersion: "^18.3.1",
  },
  "react-dom": {
    singleton: true,
    requiredVersion: "^18.3.1",
  },
}
```

Here:

- `singleton: true` requests a single selected instance in the relevant share scope.
- `requiredVersion` specifies the compatible version range.

One subtle point: `singleton` does not guarantee version compatibility. You should also align dependency versions and test integrations. With `strictVersion`, incompatible versions can be rejected rather than silently tolerated.

**Interview takeaway:** Dependency sharing is not just a bundle-size optimization. It is also critical to runtime consistency between independently built applications.

# **7. How&#x20;**`init()`**&#x20;and&#x20;**`get()`**&#x20;work internally**

The article introduces two methods on a remote container.

```
container.init(sharedScope);
container.get("./RFQDashboard");
```

These are the foundation of Module Federation's runtime integration.

### `init()`**&#x20;— initialize dependency sharing**

```
await container.init(
  __webpack_share_scopes__.default
);
```

This connects the remote container to the host's share scope.

Think of it as both applications agreeing on which shared libraries are available.

### `get()`**&#x20;— request an exposed module**

```
const factory = await container.get("./RFQDashboard");
const module = factory();
```

The first line retrieves a factory for the exposed module.

The second executes that factory to obtain the module's exports.

For example:

```
const RFQDashboard = module.default;
```

Now you can use the exported React component.

## **Complete low-level example**

```
async function loadRFQ() {
  // 1. Initialize the host's share scope.
  await __webpack_init_sharing__("default");

  // 2. Access the already-loaded remote container.
  const container = window.rfq;

  // 3. Connect shared dependencies.
  await container.init(
    __webpack_share_scopes__.default
  );

  // 4. Retrieve the module factory.
  const factory = await container.get("./RFQDashboard");

  // 5. Execute it.
  return factory();
}
```

This assumes `remoteEntry.js` has already loaded and that the container has not been initialized with a different scope.

In normal static configurations, **Webpack handles these steps automatically**. You don't need to manually call `init()` or `get()`.

Understanding them is still valuable because it explains dynamic loading, dependency negotiation and common runtime errors.

# **8. Static remotes vs dynamic remotes**

The article explains two ways of loading remote applications.

## **A. Static remote configuration**

```
remotes: {
  rfq: "rfq@https://cdn.example.com/rfq/remoteEntry.js",
}
```

Here, the URL is known when Webpack builds the host.

The application imports the remote normally:

```
const RFQ = React.lazy(() => import("rfq/RFQDashboard"));
```

Webpack handles loading the remote container.

**Best suited for:** Applications where the list of micro-frontends and their entry locations are known ahead of time.

## **B. Dynamic remote loading**

Now imagine your platform serves multiple customers or different application versions.

Customer A might need:

```
https://cdn.example.com/rfq/v1/remoteEntry.js
```

Customer B might need:

```
https://cdn.example.com/rfq/v2/remoteEntry.js
```

You don't necessarily want to rebuild the host to switch between these deployments.

Instead, you can determine the remote URL at runtime.

The article demonstrates manual script loading and promise-based remotes.

A simplified manual loader:

```
function loadRemoteEntry(url, scope) {
  return new Promise((resolve, reject) => {
    const script = document.createElement("script");

    script.src = url;

    script.onload = () => resolve(window[scope]);
    script.onerror = reject;

    document.head.appendChild(script);
  });
}
```

Usage:

```
const container = await loadRemoteEntry(
  "https://cdn.example.com/rfq/v2/remoteEntry.js",
  "rfq"
);
```

Once the container is loaded, initialize its share scope and request its exposed modules.

In production, you'd also want to deduplicate concurrent loads, validate remote URLs, handle timeouts and avoid repeatedly initializing a container with different scopes.

### **Why is dynamic loading useful?**

- Canary deployments — expose a new RFQ version to a subset of users.
- A/B testing — compare two implementations.
- Tenant-specific features — different customers load different modules.
- Runtime configuration — select remote URLs without rebuilding the host.
- Rollbacks — redirect traffic to a previously deployed compatible remote.

There's one important limitation: Remote code already loaded and executing in a browser session doesn't automatically get replaced when the server-side URL changes.

# **9. Dynamic Public Path — where remote chunks are downloaded from**

This section is easy to overlook, but extremely useful in real deployments.

Imagine your remote entry is served from:

```
https://cdn.example.com/rfq/remoteEntry.js
```

The remote also has additional chunks:

```
rfq-dashboard.js
vendors.js
```

Webpack needs to know where to download these chunks.

If the public path is incorrect, Webpack might request:

```
https://host.example.com/rfq-dashboard.js
```

instead of:

```
https://cdn.example.com/rfq/rfq-dashboard.js
```

That results in a chunk-loading failure.

The article describes three approaches:

1. Set the public path through an exposed remote API.
2. Infer it from the script's URL.
3. Use Webpack's automatic public path detection.

For many deployments, the third option is convenient:

```
// webpack.config.js

module.exports = {
  output: {
    publicPath: "auto",
  },
};
```

Webpack can derive the appropriate asset base URL at runtime.

**Key distinction:** `remoteEntry.js` tells Webpack how to access the remote container, while `publicPath` helps Webpack determine where the remote's additional assets should be fetched.

This becomes especially important when hosting micro-frontends on different CDNs or serving them under reverse-proxy paths.

# **10. Use cases explained in the article**

The documentation highlights two main architectural use cases.

### **A. Separate builds per page**

Imagine a single-page application with routes:

```
/dashboard
/quotes
/orders
/rfq
```

Instead of compiling every page into the same application build, each business domain can own an independent build.

The host owns routing and application-level responsibilities.

The remote applications own their domain-specific pages.

This allows changes to the Orders page without requiring the Quoting team to rebuild its frontend.

The host still needs updates when routes are added or changed unless routing itself is made dynamically configurable.

### **B. Shared component libraries**

Suppose several applications consume a common component library:

```
Design System
  Button
  Modal
  DataTable
  FormInput
```

You can expose these components through a federated build.

```
exposes: {
  "./Button": "./src/components/Button",
  "./Modal": "./src/components/Modal",
  "./DataTable": "./src/components/DataTable",
}
```

Consumers can import:

```
import Button from "designSystem/Button";
```

The design-system build can be deployed independently.

However, there is an architectural trade-off: a deployment could introduce breaking changes that affect multiple consuming applications immediately.

For stable, low-level UI libraries, versioned npm packages may provide better control. Federation is especially useful when runtime updates are an intentional requirement.

# **11. Important troubleshooting scenarios**

These are the errors from the article that are most worth remembering.

| Error                                                      | Why it occurs                                                                                     | Solution                                     |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| Shared module not available for eager consumption          | Code tries to consume a shared dependency before the asynchronous sharing initialization is ready | Introduce an asynchronous bootstrap boundary |
| Module does not exist in container                         | Incorrect exposed-module key                                                                      | Verify `exposes`, including the `./` prefix  |
| Container already initialized with a different share scope | Same container received different share-scope objects                                             | Reuse the initialized container and scope    |
| `fn is not a function`                                     | Potentially missing or improperly loaded remote container                                         | Verify container loading and configuration   |
| Unexpected runtime collisions                              | Multiple builds have the same `output.uniqueName`                                                 | Give every build a distinct unique name      |

## **The asynchronous bootstrap boundary**

This is the one troubleshooting technique I'd specifically remember.

Instead of directly executing the React application in `index.js`:

```
import App from "./App";
import { createRoot } from "react-dom/client";

createRoot(document.getElementById("root"))
  .render(<App />);
```

Split initialization:

```
// index.js
import("./bootstrap");
```

```
// bootstrap.js
import App from "./App";
import { createRoot } from "react-dom/client";

createRoot(document.getElementById("root"))
  .render(<App />);
```

Why?

Because the dynamic import establishes an asynchronous chunk boundary, giving Webpack an opportunity to initialize shared modules before the application consumes them.

The documentation recommends this approach rather than using `eager: true` indiscriminately, which can increase initial downloaded JavaScript.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://webpack.js.org&sz=32)

webpack+1

# **12. What the article doesn't emphasize enough: Production trade-offs**

For senior frontend interviews, I would extend the discussion beyond the documentation.

| Challenge                                        | Recommended approach                                                                           |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| A remote server becomes unavailable              | Use React error boundaries, loading fallbacks and retry policies                               |
| A remote deployment introduces breaking changes  | Use contract tests, versioned releases and compatibility checks                                |
| Multiple remotes require the same authentication | Centralize authentication contracts and carefully define token access                          |
| Multiple frontend modules need shared state      | Prefer URL state, APIs, events, or carefully designed shared contracts                         |
| Slow remote loading                              | Route-level lazy loading, selective prefetching and CDN caching                                |
| CSS leaks across micro-frontends                 | CSS Modules, scoped styling or explicit design-system conventions                              |
| Difficult debugging across applications          | Correlation IDs, distributed frontend telemetry and release identifiers                        |
| CDN caching and deployments                      | Stable entry URLs with suitable caching, plus immutable hashed chunks                          |
| A compromised remote executes code in the host   | Treat remote hosting and deployment permissions as part of the application's security boundary |

One particularly important point: **Module Federation creates independent build and deployment boundaries, not complete runtime isolation.**

Federated components generally execute within the same browser JavaScript environment and can affect one another through global state, CSS, or shared dependencies.

This is different from an iframe, which provides a stronger browser isolation boundary.

## **Does Module Federation automatically improve performance?**

No. It provides architectural capabilities that _can_ improve performance and build efficiency.

For example:

- Smaller independently compiled applications can improve individual build times.
- Lazy-loaded business modules can reduce initial JavaScript requirements.
- Shared dependencies can reduce duplicated payloads.

But:

- Loading a remote can introduce additional network requests.
- Poorly configured shared dependencies can cause duplication.
- Excessive fragmentation can increase initialization and loading overhead.

Measure build duration, initial JavaScript size, Core Web Vitals, remote-load latency and cache effectiveness rather than assuming federation is automatically faster.

# **13. How I'd explain this architecture in your senior frontend interview**

Considering your work on enterprise frontend modules and Webpack 5 Module Federation, here's a technical explanation you can adapt. The implementation details should reflect what your team actually used.

**Interview answer — 60–90 seconds**

&#x20;Copy

Module Federation is a Webpack 5 capability that allows independently compiled frontend applications to expose and consume modules at runtime.

In our enterprise application, we used the micro-frontend pattern to separate business domains into independently built and deployed modules, while the host application was responsible for common navigation and application-level integration.

Each remote exposed its components through `ModuleFederationPlugin`, and the host dynamically loaded them through a `remoteEntry.js` container.

We configured shared dependencies such as React and React DOM to avoid duplicate runtime instances and reduce unnecessary JavaScript.

A key benefit was that individual teams could make changes, build, and deploy their modules without triggering a complete frontend rebuild, as long as integration contracts remained compatible.

The architecture also required careful handling of dependency versions, remote failures, caching, and cross-module communication.

For your resume claim about reducing build times by 40%, be prepared to explain the actual measurement: whether it was full CI build duration, local development builds, or incremental builds, and what the baseline was. Federation alone doesn't establish that improvement.

# **14. Test your understanding**

These are the five concepts I would want you to be comfortable explaining without referring to notes.

1\. Why do we need remoteEntry.js?

It provides the remote container's runtime interface. The host uses it to initialize sharing and retrieve exposed modules. Additional chunks may contain the actual component implementation.

2\. How does Module Federation prevent duplicate React copies?

3\. Can an application act as both a host and a remote?

4\. How can a remote be deployed without rebuilding the host?

5\. What happens if a remote goes down?

## **Final takeaways**

- Module Federation enables independent builds to expose and consume code at runtime.
- `ModuleFederationPlugin` combines the ability to expose modules and reference remote containers.
- `remoteEntry.js` is the runtime entry point, not necessarily the component implementation itself.
- Remote loading is asynchronous, while invoking the retrieved module factory is synchronous.
- Share scopes enable dependency registration and version negotiation across the host and remote applications.
- `singleton`, `requiredVersion` and `strictVersion` are important options for managing compatibility.
- Dynamic remotes allow runtime selection of deployments, useful for canary releases and A/B testing.
- Public paths control where a remote's additional JavaScript chunks are fetched.
- Module Federation provides deployment independence but requires explicit strategies for runtime failures, contracts, security and observability.

**My suggested learning priority:** Focus most heavily on sections 1–8 and 11. Those explain the core architecture, internal runtime mechanics and operational issues an experienced frontend engineer should understand. Dynamic public paths and low-level plugin internals are useful second-level topics.

Sources: [Webpack — Module Federation concepts](https://webpack.js.org/concepts/module-federation/?utm_source=chatgpt.com) and [Webpack — ModuleFederationPlugin API](https://webpack.js.org/plugins/module-federation-plugin/?utm_source=chatgpt.com).
