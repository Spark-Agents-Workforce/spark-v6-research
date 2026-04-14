# Auth + Thread Management Research for V6

> Research date: 2026-04-11
> Sources: Clerk docs, Convex docs, @convex-dev/agent source, V5 codebase

---

## 1. How Clerk + Convex Auth Works for Org-Scoped Data

### The JWT Flow

1. **Clerk issues session tokens** as JWTs. When a user has an **active organization**, the token includes an `o` claim (v2 format):
   ```json
   {
     "sub": "user_abc123",
     "o": {
       "id": "org_xyz789",
       "slg": "wayfx",
       "rol": "admin",
       "per": "read,manage"
     }
   }
   ```

2. **Convex validates the JWT** via the OIDC provider configured in `convex/auth.config.ts`:
   ```ts
   { domain: process.env.CLERK_JWT_ISSUER_DOMAIN!, applicationID: "convex" }
   ```

3. **Server-side access** via `ctx.auth.getUserIdentity()` returns the decoded identity. Custom claims (including org claims) are accessible as properties. V5 accesses the org like:
   ```ts
   const clerkOrgId = identity.org_id ?? identity.orgId ?? identity.o?.id;
   ```
   Note: The compact v2 `o.id` format is the current Clerk standard. V5 handles both old (`org_id`/`orgId`) and new (`o.id`) formats.

4. **The Clerk Convex integration** (activated in Clerk Dashboard) pre-maps the `aud: "convex"` claim. Additional claims can be added in the Sessions → Claims editor. **The org claims are included by default** when an org is active — no custom claims config needed.

### Key Pattern: orgQuery / orgMutation Wrappers (V5)

V5's `convex/lib/orgHelpers.ts` provides `orgQuery()`, `orgMutation()`, and `internalOrgQuery()`:

```ts
export function orgQuery<A, R>(config: {
  args: A;
  handler: (ctx: QueryCtx, args: ObjectType<A>, orgId: Id<"orgs">) => Promise<R>;
}) {
  return query({
    args: config.args,
    handler: async (ctx, args): Promise<R | null> => {
      const orgId = await resolveOrgId(ctx);  // JWT → clerkOrgId → lookup in orgs table
      if (orgId === null) return null;
      return config.handler(ctx, args, orgId);
    },
  });
}
```

- `resolveOrgId()`: Extracts `clerkOrgId` from JWT identity → looks up Convex `orgs` table via `by_clerkOrgId` index → returns the Convex `Id<"orgs">`.
- Public queries/mutations use these wrappers — orgId is **never** a client argument.
- Internal functions (crons, scheduled actions) receive orgId explicitly as an arg.

**V6 Recommendation:** Keep this exact pattern. It's solid. The only change needed is extending it to thread operations.

---

## 2. How @convex-dev/agent Handles Threads

### Thread Schema

The `@convex-dev/agent` component stores threads with this shape:

```ts
type ThreadDoc = {
  _id: string;          // thread ID (32-char alphanumeric)
  _creationTime: number;
  userId?: string;      // optional user association
  title?: string;
  summary?: string;
  status: "active" | "archived";
}
```

**Critical finding: There is NO `orgId` field on threads.** The component only supports `userId` for ownership/filtering.

### Thread Operations Available

| Operation | API | Scope |
|-----------|-----|-------|
| Create thread | `createThread(ctx, components.agent, { userId, title })` | userId only |
| List by user | `components.agent.threads.listThreadsByUserId` | Paginates by userId |
| Get thread | `components.agent.threads.getThread` | By threadId, no auth check |
| Update thread | `components.agent.threads.updateThread` | By threadId |
| Search threads | `searchThreadTitles(ctx, components.agent, { userId, query })` | By userId + text search |
| Delete thread | `deleteAllForThreadIdAsync` / `deleteAllForThreadIdSync` | By threadId |

### The Gap

`listThreadsByUserId` returns **ALL threads for a user** across all orgs. There's no way to filter by org at the component level. The component has no concept of organizations.

---

## 3. V5's Current Thread Implementation — What Works and What Doesn't

### Thread Creation (`convex/agents/mutations.ts`)

```ts
export const createChatThread = mutation({
  args: { title: v.optional(v.string()) },
  handler: async (ctx, args) => {
    const userId = await requireUserId(ctx);  // identity.subject
    const threadId = await createThread(ctx, components.agent, { userId, title });
    return { threadId };
  },
});
```

**Problem:** No orgId stored anywhere. Thread belongs to user, not user+org.

### Message Sending

```ts
export const sendMessage = mutation({
  handler: async (ctx, args) => {
    const userId = await requireUserId(ctx);
    await requireOwnedThread(ctx, args.threadId, userId);  // userId check only
    const orgId = await resolveOrgId(ctx);  // Used for agent context, not thread ownership
    // orgId only passed to sendMessageNode for the agent's data access
  },
});
```

**Problem:** `requireOwnedThread` checks `thread.userId === userId` but not org membership. If a user belongs to 2 orgs, they can access threads from either org.

### Thread Listing (Sidebar) (`convex/agents/queries.ts`)

```ts
export const listThreads = query({
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    // Lists ALL threads by identity.subject — no org filtering
    const result = await ctx.runQuery(components.agent.threads.listThreadsByUserId, {
      userId: identity.subject,
      paginationOpts: { cursor, numItems: pageSize },
    });
    // Filters out archived, but NOT by org
  },
});
```

**Problem:** User switching org in Clerk still sees threads from all orgs in the sidebar.

### Sidebar Navigation Issue

V5 sidebar-history.tsx has this handler:
```ts
const handleSelect = (chatId: string) => {
  if (!isChatRoute(window.location.pathname)) {
    window.location.href = `${basePath}/chat/${chatId}`;  // Full page navigation
    return;
  }
  setActiveChatId(chatId);
  window.history.replaceState({}, "", `${basePath}/chat/${chatId}`);  // SPA nav
};
```

When navigating from a non-chat page (e.g., `/activity`, `/agents`, `/knowledge`), it does a **full page reload** instead of SPA navigation. This is likely a workaround for the `ChatNavigationProvider` context not being available outside the chat layout.

---

## 4. V6 Design Decisions

### Q: Should chat threads be org-scoped?

**Yes, absolutely.** Threads contain org-specific context (tool results, data queries). Showing Org A's threads when the user is in Org B is a data leak. User switches org → sees different thread history.

### Q: How to org-scope threads given the component limitation?

**Recommended approach: Application-level `threadOrgs` mapping table.**

Since `@convex-dev/agent`'s thread component doesn't support custom fields, maintain a parallel table:

```ts
// In convex/schema.ts
threadOrgs: defineTable({
  threadId: v.string(),       // matches @convex-dev/agent thread._id
  orgId: v.id("orgs"),        // Convex org ID
  userId: v.string(),         // Clerk subject (redundant but useful for compound queries)
  createdAt: v.number(),
})
  .index("by_org_user", ["orgId", "userId", "createdAt"])
  .index("by_threadId", ["threadId"])
```

**Why not encode orgId into userId?** Tempting (`userId = "user_abc:org_xyz"`) but breaks the component's `listThreadsByUserId` for user-level operations and makes the data model fragile.

**Why not fork the component?** Overkill. The mapping table is simple, fast (index lookups), and doesn't require maintaining a fork.

### Q: How does the sidebar thread list query work with org scoping?

```ts
export const listThreads = orgQuery({
  args: { paginationOpts: paginationOptsValidator },
  handler: async (ctx, args, orgId) => {
    // 1. Get thread IDs for this org+user from our mapping table
    const threadOrgs = await ctx.db
      .query("threadOrgs")
      .withIndex("by_org_user", q =>
        q.eq("orgId", orgId).eq("userId", identity.subject)
      )
      .order("desc")
      .paginate(args.paginationOpts);

    // 2. Fetch thread metadata from the agent component
    const threads = await Promise.all(
      threadOrgs.page.map(to =>
        ctx.runQuery(components.agent.threads.getThread, { threadId: to.threadId })
      )
    );

    // 3. Filter out archived/null
    return {
      page: threads.filter(t => t && t.status !== "archived"),
      isDone: threadOrgs.isDone,
      continueCursor: threadOrgs.continueCursor,
    };
  },
});
```

This replaces V5's `listThreadsByUserId` call. Pagination is on the `threadOrgs` table (which has the org+user index), not the component's thread table.

### Q: How do we prevent thread leakage between orgs?

**Defense in depth — three layers:**

1. **Creation-time binding:** `createChatThread` writes to both `createThread()` AND `threadOrgs`:
   ```ts
   export const createChatThread = orgMutation({
     handler: async (ctx, args, orgId) => {
       const userId = await requireUserId(ctx);
       const threadId = await createThread(ctx, components.agent, { userId, title });
       await ctx.db.insert("threadOrgs", { threadId, orgId, userId, createdAt: Date.now() });
       return { threadId };
     },
   });
   ```

2. **Access-time verification:** Replace V5's `requireOwnedThread` with org-aware version:
   ```ts
   async function requireOrgOwnedThread(ctx, threadId, userId, orgId) {
     const thread = await ctx.runQuery(components.agent.threads.getThread, { threadId });
     if (!thread) throw new Error("Thread not found");
     if (thread.userId !== userId) throw new Error("Forbidden");

     const binding = await ctx.db
       .query("threadOrgs")
       .withIndex("by_threadId", q => q.eq("threadId", threadId))
       .first();
     if (!binding || binding.orgId !== orgId) throw new Error("Forbidden");

     return thread;
   }
   ```

3. **Query-time filtering:** The `listThreads` query (above) only returns threads with matching org bindings. Even if someone guesses a threadId, `requireOrgOwnedThread` blocks cross-org access.

### Q: What's the right Clerk middleware pattern for Next.js?

**Current Clerk standard for Next.js ≥16:** File is `proxy.ts` (not `middleware.ts`).

```ts
// proxy.ts (or middleware.ts for Next.js ≤15)
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server'

const isPublicRoute = createRouteMatcher([
  '/sign-in(.*)',
  '/sign-up(.*)',
  '/api/webhooks(.*)',  // Convex/GitHub webhooks
])

export default clerkMiddleware(async (auth, req) => {
  if (!isPublicRoute(req)) {
    await auth.protect()
  }
})

export const config = {
  matcher: [
    '/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)',
    '/(api|trpc)(.*)',
  ],
}
```

**Key points:**
- `clerkMiddleware()` is the current API (replaces deprecated `authMiddleware`).
- By default, ALL routes are public. Use `auth.protect()` to opt-in to protection.
- `createRouteMatcher()` handles glob patterns for route groups.
- **V5 has NO middleware.ts** — this is a gap. V6 should add it.
- Org context flows automatically through Clerk's session token. No middleware-level org switching needed.

### Q: Org switching — what happens in the frontend?

When a user switches org in Clerk (via `<OrganizationSwitcher>` or `useOrganizationList().setActive()`):

1. Clerk updates the session token with the new org's `o` claim.
2. `ConvexProviderWithClerk` (which wraps `useAuth()`) detects the token change.
3. All Convex queries re-execute with the new JWT context.
4. `resolveOrgId()` now returns the new org's ID.
5. `listThreads` (using `orgQuery`) returns threads for the new org.
6. **Sidebar automatically re-renders** with the correct thread list.

This is reactive by design — Convex's subscription model handles it. No manual refresh needed.

**V6 recommendation for org switcher placement:**
```tsx
// In AppSidebar or SidebarUserNav
import { OrganizationSwitcher } from "@clerk/nextjs";

<OrganizationSwitcher
  appearance={{ elements: { rootBox: "w-full" } }}
  afterSelectOrganizationUrl="/"  // Navigate to home after switch
/>
```

Or for more control, build a custom switcher:
```tsx
import { useOrganizationList } from "@clerk/nextjs";

const { setActive, userMemberships } = useOrganizationList({
  userMemberships: { infinite: true },
});

// Switch org:
await setActive({ organization: orgId });
```

---

## 5. Architecture Summary for V6

### Data Model Addition

```
threadOrgs table:
  threadId (string) → agent component thread ID
  orgId (Id<"orgs">) → Convex org record
  userId (string) → Clerk subject
  createdAt (number)

  Indexes: by_org_user [orgId, userId, createdAt], by_threadId [threadId]
```

### Auth Flow

```
Browser → Clerk JWT (with org claim) → Convex validates
  → ctx.auth.getUserIdentity() returns identity with o.id
  → resolveOrgId() maps clerkOrgId → Convex orgs table → Id<"orgs">
  → orgQuery/orgMutation wrappers inject orgId into handlers
```

### Thread Lifecycle

```
Create:  orgMutation → createThread(userId) + insert threadOrgs(threadId, orgId, userId)
List:    orgQuery → query threadOrgs by_org_user → fetch thread metadata from component
Access:  orgMutation → verify threadOrgs.orgId === current orgId
Message: orgMutation → verify thread ownership (user + org) → schedule agent action with orgId
Delete:  orgMutation → verify ownership → delete from component + delete from threadOrgs
```

### Frontend Provider Stack

```tsx
<ClerkProvider>
  <ConvexProviderWithClerk client={convex} useAuth={useAuth}>
    {children}
  </ConvexProviderWithClerk>
</ClerkProvider>
```

Unchanged from V5. Org switching is handled automatically by Clerk's token refresh → Convex subscription re-evaluation.

### Middleware (NEW for V6)

```
middleware.ts (or proxy.ts for Next.js 16):
  - Protect all routes except /sign-in, /sign-up, /api/webhooks
  - No org-level route logic needed (handled at query level)
```

---

## 6. Migration Considerations

### If migrating V5 threads to V6

Existing threads have no org binding. Options:
1. **Backfill**: For each existing thread, look at the user's org membership and create a `threadOrgs` entry. If a user is in multiple orgs, assign to their "default" org (or the only one they're in).
2. **Orphan and start fresh**: Mark all V5 threads as legacy. V6 creates new threads with org bindings. Old threads remain accessible via a "legacy" view.
3. **Lazy migration**: When a user accesses an unbound thread, prompt them to assign it to an org.

**Recommendation:** Option 1 (backfill) if V5 has meaningful thread history. Option 2 (fresh start) if V6 is a clean deployment.

---

## 7. Open Questions

1. **Should personal (non-org) threads exist?** If a user has no active org, should they still be able to chat? V5's `resolveOrgId` returns null in this case. V6 could either require an org or support a "personal" scope.

2. **Thread sharing within org?** Currently threads are user-owned. Should other org members see them? If yes, the `threadOrgs` table supports querying by just `orgId` (without userId). Access control becomes: "any member of this org can see this thread."

3. **@convex-dev/agent version?** V5 uses the `@convex-dev/agent` component with `listThreadsByUserId`. Check if newer versions add org/group support. Current version (0.3.x) does not.

4. **Rate limiting / abuse?** With org-scoped threads, a malicious user in org A can't access org B's threads. But there's no per-org thread count limit. Consider adding quotas if needed.
