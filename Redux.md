# Redux Architecture Guide

Redux is a state management library that acts as a centralized cache (a "store") for your
application. Instead of making API calls directly from components, Redux lets you fetch data once
and share it across your entire app — no repeated API calls, no prop drilling, just fast data
access.

## Terminology

Quick reference for Redux terms you'll see:

- **Store** — The app's central data cache (holds all state)
- **Slice** — One piece of data (e.g., `notifications`, `auth`). A "slice" of the store
- **Thunk** — A function that fetches from the API and updates the store. Allows us to separate out
  API calls from components, allows for better reuse.
- **Reducer** — Function that updates store state based on actions
- **Action** — Message describing what changed (e.g., "fetch started", "fetch succeeded")
- **Hook** — React function to read from store or dispatch actions (`useAppSelector`,
  `useAppDispatch`)

---

## Real-World Flow: Fetching Notifications from the API

Here's what happens when a component needs to display notifications:

```
1. NotificationList component mounts
   ↓
2. Component calls: dispatch(fetchNotifications())
   ↓
3. Thunk runs: Makes HTTP call to backend
   GET http://localhost:3000/api/v1/notify
   ↓
4. Backend returns: [{ id: 1, message: "Hello", ... }, ...]
   ↓
5. Thunk dispatches action with data
   ↓
6. Redux reducer stores it in the store under state.notifications.items
   ↓
7. Component sees state change and re-renders
   ↓
8. User sees the notifications on screen
```

**Redux = Local Cache**

Think of Redux as a **local cache** for your backend data:

- When you need data, you make an API call (via a thunk)
- Results get stored in Redux
- Components read from Redux instead of calling the API repeatedly
- If the data is already in Redux, components use it instantly (no loading)

---

## Quick Definitions

### 🎣 **Hook** (`useAppSelector`, `useAppDispatch`)

How components **grab data** from Redux or **request new data**.

**Example:**

```typescript
// Grab cached notifications from Redux
const notifications = useAppSelector((state) => state.notifications.items)
const dispatch = useAppDispatch()

// Ask Redux to fetch fresh data from the API
dispatch(fetchNotifications())
```

### 📦 **Slice** (e.g., `notifications.slice.ts`)

Holds ONE piece of your app's data and the rules for updating it.

**Example state:**

```typescript
{
  items: [{ id: 1, message: "Hello" }, ...],  // Data from backend
  isLoading: false,  // Is API call in progress?
  error: null        // Any error messages?
}
```

### 🚚 **Thunk** (e.g., `fetchNotifications()`)

The function that:

1. **Calls your backend API** (e.g., `GET /api/v1/notify`)
2. **Gets the response** (JSON data)
3. **Stores it in Redux** using a reducer

**Example:**

```typescript
// Component dispatches this
dispatch(fetchNotifications())

// Thunk does this:
// 1. Calls: GET /api/v1/notify
// 2. Gets back: [{ id: 1, message: "..." }, ...]
// 3. Stores in Redux: state.notifications.items = [...]
```

---

## Directory Structure

```
src/
├── redux/
│   ├── store.ts                 # Your app's cache (combines all slices)
│   ├── hooks.ts                 # How components access the cache
│   ├── slices/
│   │   ├── auth.slice.ts       # Cached auth/user data
│   │   └── notifications.slice.ts  # Cached notification list
│   └── thunks/
│       ├── auth.thunks.ts      # Fetches from /api/auth endpoints
│       └── notifications.thunks.ts  # Fetches from /api/v1/notify
│
├── api/
│   └── notify.api.ts            # HTTP requests to backend
│
└── components/
    └── NotificationList.tsx     # Uses Redux data via hooks
```

**The Flow:**

- **API layer** = Makes raw HTTP calls (e.g., `fetch('/api/v1/notify')`)
- **Thunks** = Call API layer + dispatch results to Redux
- **Slices** = Store results so components don't need to call API again
- **Hooks** = Components use this to read cached data
- **Components** = Display the cached data

---

## Step 1: Understanding Redux as a Cache

Your backend API has data. Redux is your **local cache** of that data.

Without Redux (❌ Wrong):

```typescript
// Every component that needs notifications calls the API repeatedly
export function NotificationList() {
  const [notifications, setNotifications] = useState([])

  useEffect(() => {
    // ❌ Direct API call in component - inefficient!
    fetch('/api/v1/notify')
      .then(r => r.json())
      .then(d => setNotifications(d))
  }, [])

  return <ul>{notifications.map(n => <li>{n.message}</li>)}</ul>
}
```

With Redux (✅ Correct):

```typescript
// 1. All API calls go through thunks
// 2. Results get cached in Redux
// 3. All components read from Redux cache
// 4. No repeated API calls

export function NotificationList() {
  const dispatch = useAppDispatch()
  const notifications = useAppSelector(state => state.notifications.items)

  useEffect(() => {
    // ✅ Dispatch thunk - fetches from API and caches in Redux
    dispatch(fetchNotifications())
  }, [dispatch])

  return <ul>{notifications.map(n => <li>{n.message}</li>)}</ul>
}
```

---

## Step 2: The Store

```typescript
// src/redux/store.ts
import { configureStore } from '@reduxjs/toolkit'
import authReducer from './slices/auth.slice'

export const store = configureStore({
  reducer: {
    auth: authReducer, // "auth drawer" in the cabinet
  },
})
```

---

## Step 2: The Store

The **store** is your app's **local cache**. It holds all API data you've fetched:

```typescript
// src/redux/store.ts
import { configureStore } from '@reduxjs/toolkit'
import authReducer from './slices/auth.slice'
import notificationsReducer from './slices/notifications.slice'

export const store = configureStore({
  reducer: {
    auth: authReducer, // Cache: User data from JWT
    notifications: notificationsReducer, // Cache: Notifications from /api/v1/notify
  },
})

// Store looks like:
// {
//   auth: { user: { id: "123", displayName: "Barrett", ... } },
//   notifications: { items: [ { id: 1, message: "Hello" }, ... ], isLoading: false }
// }
```

---

## Step 3: Slices (Caching Strategy)

A **slice** defines how to cache ONE piece of API data. Here's the `notifications` slice:

```typescript
// src/redux/slices/notifications.slice.ts
import { createSlice } from '@reduxjs/toolkit'
import { fetchNotifications } from '../thunks/notifications.thunks'

interface NotificationsState {
  items: any[] // Data from GET /api/v1/notify
  isLoading: boolean // Is the API call in progress?
  error: string | null // Any errors from the API?
}

const initialState: NotificationsState = {
  items: [],
  isLoading: false,
  error: null,
}

export const notificationsSlice = createSlice({
  name: 'notifications',
  initialState,
  reducers: {
    clearError: (state) => {
      state.error = null
    },
  },
  extraReducers: (builder) => {
    // When thunk is fetching from API
    builder.addCase(fetchNotifications.pending, (state) => {
      state.isLoading = true
      state.error = null
    })

    // When API call succeeds
    builder.addCase(fetchNotifications.fulfilled, (state, action) => {
      state.items = action.payload // ← Store API response here
      state.isLoading = false
    })

    // When API call fails
    builder.addCase(fetchNotifications.rejected, (state, action) => {
      state.isLoading = false
      state.error = action.payload as string
    })
  },
})

export default notificationsSlice.reducer
```

**What happens:**

1. Component dispatches `fetchNotifications()` thunk
2. Thunk set slice to `.pending` (show loading spinner)
3. Thunk calls API: `GET /api/v1/notify`
4. API returns data
5. Thunk sets slice to `.fulfilled` with the data
6. Component re-renders and shows notifications

---

## Step 4: Thunks (Fetching from APIs)

A **thunk** is a function that **calls your backend API** and **caches the results in Redux**.

**Step by step:**

1. Component says: "I need notifications"
2. Component dispatches the thunk: `dispatch(fetchNotifications())`
3. Thunk makes HTTP request: `GET /api/v1/notify`
4. Backend returns data: `[{ id: 1, message: "..." }, ...]`
5. Thunk stores in Redux cache using the slice
6. Component reads from cache and displays

**Real code example:**

```typescript
// src/redux/thunks/notifications.thunks.ts
import { createAsyncThunk } from '@reduxjs/toolkit'
import { notifyApi } from '@/api/notify.api' // ← Calls backend

export const fetchNotifications = createAsyncThunk(
  'notifications/fetchNotifications',
  async (_, { rejectWithValue }) => {
    try {
      // 1. Call your backend API
      const data = await notifyApi.listNotifications()
      // → Makes: GET /api/v1/notify

      // 2. Return the data
      return data
      // → Redux stores this in state.notifications.items
    } catch (error) {
      // 3. Handle errors
      return rejectWithValue('Failed to fetch notifications')
    }
  },
)
```

**What the API call looks like:**

```typescript
// src/api/notify.api.ts
import UserService from '@/service/user-service'

export const notifyApi = {
  async listNotifications() {
    const token = UserService.getToken()
    const response = await fetch('/api/v1/notify', {
      headers: {
        Authorization: `Bearer ${token}`,
        'Content-Type': 'application/json',
      },
    })

    if (!response.ok) {
      throw new Error(`API error: ${response.status}`)
    }

    return response.json() // ← Returns the notification data
  },
}
```

---

## Step 5: Hooks (Components Reading Cache)

Hooks are how components **read from the Redux cache** and **ask for fresh API data**.

```typescript
// src/redux/hooks.ts
import { useDispatch, useSelector } from 'react-redux'
import type { RootState, AppDispatch } from './store'

// "Read from Redux cache"
export const useAppSelector = useSelector.withTypes<RootState>()

// "Ask Redux to fetch from API"
export const useAppDispatch = useDispatch.withTypes<AppDispatch>()
```

**How components use them:**

```typescript
// src/components/NotificationList.tsx
import { useEffect } from 'react'
import { useAppSelector, useAppDispatch } from '@/redux/hooks'
import { fetchNotifications } from '@/redux/thunks/notifications.thunks'

export function NotificationList() {
  const dispatch = useAppDispatch()

  // 1. Read from Redux cache
  const { items, isLoading, error } = useAppSelector(
    (state) => state.notifications
  )

  // 2. When component mounts, ask Redux to fetch from API
  useEffect(() => {
    dispatch(fetchNotifications())
    // → Thunk runs → Calls /api/v1/notify → Stores in Redux
  }, [dispatch])

  // 3. Component renders based on cache state
  if (isLoading) return <div>Loading notifications...</div>
  if (error) return <div>Error: {error}</div>

  return (
    <ul>
      {items.map((notification) => (
        <li key={notification.id}>{notification.message}</li>
      ))}
    </ul>
  )
}
```

**What's happening:**

1. Component mounts
2. Component reads from Redux cache (initially empty: `items: []`)
3. Component dispatches `fetchNotifications()` thunk
4. Redux shows `isLoading: true` → Component shows loading spinner
5. Thunk calls API: `GET /api/v1/notify`
6. Backend returns notification data
7. Redux updates cache: `items: [...]`
8. Component sees cache updated and re-renders
9. Component displays notifications

---

## Step 6: Putting It All Together

Here's the complete flow for fetching and displaying data:

1. **API Layer** — Defines how to call your backend
2. **Thunk** — Calls API layer and stores results in Redux
3. **Slice** — Manages cache state (loading, error, data)
4. **Component** — Reads from cache via hooks

**Example with your notification system:**

```
User loads NotificationList component
    ↓
Component mounts → dispatch(fetchNotifications())
    ↓
Thunk starts → Redux state: isLoading = true
    ↓
Thunk calls → GET /api/v1/notify
    ↓
Backend responds with data
    ↓
Thunk succeeds → Redux state: items = [...], isLoading = false
    ↓
Component re-renders with data from Redux
    ↓
User sees notifications
```

---

## Common Mistakes

### ❌ Calling API directly in component

```typescript
// DON'T DO THIS
export function MyComponent() {
  const [data, setData] = useState(null)

  useEffect(() => {
    fetch('/api/v1/data')  // ❌ API call in component
      .then(r => r.json())
      .then(d => setData(d))
  }, [])

  return <div>{data?.name}</div>
}
```

### ✅ Use Redux + thunks instead

```typescript
// DO THIS
export function MyComponent() {
  const dispatch = useAppDispatch()
  const data = useAppSelector(state => state.data.items)

  useEffect(() => {
    dispatch(fetchData())  // ✅ Use thunk
  }, [dispatch])

  return <div>{data?.name}</div>
}
```

---

## Cheat Sheet

| Part          | What It Does                            | When to Use                                 |
| ------------- | --------------------------------------- | ------------------------------------------- |
| **Hook**      | Get data from Redux or dispatch actions | In your components                          |
| **Slice**     | Holds state + instant update functions  | For any feature (auth, notifications, etc.) |
| **Thunk**     | Makes API calls and updates Redux       | When you need async operations              |
| **API Layer** | Centralizes all HTTP requests           | For ALL network calls                       |
| **Store**     | Combines all slices                     | One per app                                 |

---

## Redux DevTools

Redux has awesome debugging tools. Install the extension:

- [Chrome](https://chrome.google.com/webstore/detail/redux-devtools/lmjabeckelhlemkoonianlgbeipkcbaf)
- [Firefox](https://addons.mozilla.org/en-US/firefox/addon/reduxdevtools/)

Then open DevTools and look for the "Redux" tab. You can:

- See every action dispatched
- Inspect state changes
- Time-travel debug (replay actions)

---

## Next Steps

1. **Review the existing code**: Check `src/redux/slices/auth.slice.ts` to see this in action
2. **Create a new slice**: Try making a `notifications` slice following the pattern above
3. **Use it in a component**: Dispatch a thunk and display the data
4. **Open Redux DevTools**: Watch your actions flow through the system

## Resources

- [Redux Toolkit Documentation](https://redux-toolkit.js.org/)
- [Redux Style Guide](https://redux.js.org/style-guide/style-guide)
- [Creating Slices](https://redux-toolkit.js.org/usage/usage-guide#creating-slices-of-state)
- [Async Thunks](https://redux-toolkit.js.org/usage/usage-guide#use-thunks-for-async-logic)
