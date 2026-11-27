**Yes, absolutely. A host application and its remote modules can share state in Webpack Module Federation.** However, Module Federation itself does not provide a state-management mechanism.

It allows independently compiled applications to share JavaScript modules at runtime. We can use that capability, along with React props, Context, Zustand, Redux, or event-based communication, to share state.

The important architectural decision is **what state needs to be shared and who should own it.**

# **1. Common approaches for sharing state**

| Approach                   | Best use case                                     | Complexity  |
| -------------------------- | ------------------------------------------------- | ----------- |
| Props and callbacks        | Host-to-remote communication                      | Low         |
| React Context              | Authentication, theme, user preferences           | Low–Medium  |
| Shared Redux/Zustand store | Cross-module state that needs synchronous updates | Medium      |
| Custom events / event bus  | Loosely coupled communication                     | Medium      |
| URL state                  | Search filters, selected tabs, navigation         | Low         |
| Backend as source of truth | Orders, quotations, inventory                     | Medium–High |

Let's understand the three most important approaches using an example.

# **2. Approach 1: Share state using props and callbacks**

Imagine an enterprise application where:

- Host manages the currently selected customer.
- RFQ remote displays RFQs for that customer.
- Changing the customer in the host should update the RFQ remote.

The host can simply pass the selected customer ID as a prop.

```
// Host App
import React, { useState, Suspense } from "react";

const RFQDashboard = React.lazy(
  () => import("rfq/RFQDashboard")
);

function App() {
  const [customerId, setCustomerId] = useState("C101");

  return (
    <>
      <select
        value={customerId}
        onChange={(e) => setCustomerId(e.target.value)}
      >
        <option value="C101">Customer A</option>
        <option value="C102">Customer B</option>
      </select>

      <Suspense fallback={<p>Loading...</p>}>
        <RFQDashboard customerId={customerId} />
      </Suspense>
    </>
  );
}
```

Inside the remote:

```
// RFQ Remote

export default function RFQDashboard({ customerId }) {
  return <h2>Showing RFQs for {customerId}</h2>;
}
```

Even though the components come from independently deployed applications, they execute within the same React component tree.

When the host changes `customerId`, React updates the remote component through its props.

Interactive example: Host to Remote

**Host Application**

Owns state

Selected customer

Customer A (C101)

Customer B (C102)

customerId prop

**RFQ Remote**

Receives state

Showing RFQs for **C101**

The remote automatically responds to the host's state change.

This is the simplest and often the best approach.

You can also pass callbacks such as `onCustomerChange` from the host to the remote to allow communication in the opposite direction.

# **3. Approach 2: Share state through React Context**

Now imagine both the RFQ and Order Management remotes need access to the authenticated user's information.

Instead of passing props through every component, you could use React Context.

The host defines the provider:

```
// Host
import { AuthContext } from "shared/AuthContext";

function App() {
  const user = {
    id: 101,
    name: "John",
    role: "admin",
  };

  return (
    <AuthContext.Provider value={{ user }}>
      <RFQRemote />
      <OrderRemote />
    </AuthContext.Provider>
  );
}
```

Inside the RFQ remote:

```
import { useContext } from "react";
import { AuthContext } from "shared/AuthContext";

export default function RFQDashboard() {
  const { user } = useContext(AuthContext);

  return <h2>Welcome {user.name}</h2>;
}
```

**Critical detail:** Both the host and remote must import the same runtime Context object.

You cannot simply create separate `AuthContext` instances in the host and remote, even if their source code looks identical.

A common solution is to expose a shared authentication module using Module Federation, or distribute the Context through a shared package that is configured to resolve to a single runtime instance.

Also, React and React DOM should be shared compatibly, typically as singletons.

This approach works well for authentication, theme, locale, and other application-wide state.

# **4. Approach 3: Share a Zustand or Redux store**

This is useful when multiple remotes need to both read and modify the same state.

Imagine:

- RFQ remote adds an item to a quotation.
- Order Management remote needs to display the updated item count.
- Host shows the total count in its navigation bar.

We can expose a common Zustand store.

## **Step 1: Create a shared store**

```
// shared-state/src/store.js
import { create } from "zustand";

export const useQuoteStore = create((set) => ({
  items: [],

  addItem: (item) =>
    set((state) => ({
      items: [...state.items, item],
    })),

  clearItems: () => set({ items: [] }),
}));
```

## **Step 2: Expose the store through Module Federation**

```
// shared-state/webpack.config.js
new ModuleFederationPlugin({
  name: "sharedState",
  filename: "remoteEntry.js",
  exposes: {
    "./quoteStore": "./src/store.js",
  },
});
```

Both the host and the RFQ remote configure `sharedState` as a remote and consume the same exposed store.

## **Step 3: Update the store from the RFQ remote**

```
import { useQuoteStore } from "sharedState/quoteStore";

export default function RFQDashboard() {
  const addItem = useQuoteStore((state) => state.addItem);

  return (
    <button
      onClick={() =>
        addItem({ id: 1, name: "Electrical Cable" })
      }
    >
      Add Item
    </button>
  );
}
```

## **Step 4: Read the state in the host**

```
import { useQuoteStore } from "sharedState/quoteStore";

export default function Navbar() {
  const count = useQuoteStore((state) => state.items.length);

  return <div>Quotation Items: {count}</div>;
}
```

Whenever the RFQ remote adds an item, the host's navbar re-renders with the latest item count.

Try the same interaction below.

Shared store demonstration

**Host Navbar**

0 items

Subscribed to the shared store

**RFQ Remote**

Updates the shared store

&#x20;Add itemClear

**Order Management Remote**\
No items yet

Conceptual demonstration: all three views subscribe to the same state.

The most important technical detail is that all consumers must resolve to **the same store instance**. If each independently compiled application creates its own store, their states will not be synchronized.

You can also expose a store from the host, although that creates an explicit dependency on the host. Sharing a single store package or federated module is another option.

# **5. Approach 4: Event-based communication**

What if you don't want the RFQ remote to depend on a global Redux or Zustand store?

Use browser events.

For example, when an RFQ is submitted:

```
// RFQ Remote
window.dispatchEvent(
  new CustomEvent("rfq:submitted", {
    detail: {
      rfqId: "RFQ-101",
      status: "submitted",
    },
  })
);
```

The host can subscribe:

```
useEffect(() => {
  function handleRFQSubmitted(event) {
    console.log("Submitted:", event.detail.rfqId);
  }

  window.addEventListener(
    "rfq:submitted",
    handleRFQSubmitted
  );

  return () => {
    window.removeEventListener(
      "rfq:submitted",
      handleRFQSubmitted
    );
  };
}, []);
```

This establishes a loosely coupled communication contract.

The RFQ remote doesn't need to know whether the host uses Redux, Zustand, Context, or something else.

However, events aren't persistent state. A component that mounts after an event fires won't automatically receive the historical event.

For production applications, consider typed event contracts, event versioning and cleanup of listeners.

# **6. Which approach should you choose in a real micro-frontend architecture?**

My preference is to avoid one giant global store containing every business domain's data.

Instead:

**Host Shell**

Authentication • Navigation • Theme • Current tenant

RFQ Remote

Local Zustand/React state

Draft RFQ, selected attachments, form state

Orders Remote

Local Zustand/React state

Selected order, grid filters, UI state

API requests and cache synchronization

**Backend / Database**

Source of truth for RFQs, orders, prices and inventory

I would separate the state into three categories:

| State category           | Example                           | Preferred approach           |
| ------------------------ | --------------------------------- | ---------------------------- |
| Global application state | Authenticated user, theme, tenant | Context or shared store      |
| Domain-specific UI state | RFQ draft, Order grid selections  | Owned by each remote         |
| Server state             | Orders, quotations, prices        | Backend APIs + query caching |

For server state, libraries like TanStack Query can be used inside individual remotes. If cross-remote cache synchronization is required, you can share a `QueryClient` instance, coordinate invalidation, or use events. Independent query clients do not automatically share cached data.

## **7. The senior-level interview distinction**

An interviewer might ask:

**"If your host and remote are independently deployed, how can they share the same Redux store?"**

A strong answer would be:

> Independent deployment does not necessarily mean runtime isolation. With Module Federation, the host and remote execute in the same JavaScript environment. Therefore, they can access the same store instance if the store module is shared and resolved consistently.
>
> We could expose a Redux or Zustand store through federation, or provide application-level state through React Context and props. However, I would avoid coupling every micro-frontend to a centralized store. Each remote should own its domain-specific state, while shared state should be limited to genuinely cross-cutting concerns such as authentication and tenant selection.
>
> For communication between independent business domains, I would prefer explicit events or backend APIs to preserve loose coupling.

**One final distinction:** A shared Zustand/Redux store synchronizes components within the same browser runtime. It does not automatically synchronize state between browser tabs, users, or devices. Those scenarios need additional coordination.

That distinction between **shared runtime state, cross-module communication, and persistent server state** is what I would emphasize in a senior frontend architecture interview.
