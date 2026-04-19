# VueShop — A Vue 3 Tech Tutorial

A fully-featured shopping cart application built with **Vue 3**, **Pinia**, and **Vue Router** to demonstrate core Vue.js concepts compared to the React-based MERN stack.

---

## What This Project Demonstrates

| Vue Concept | Where to Find It | React Equivalent |
|---|---|---|
| `ref` / reactive state | `HomeView.vue` | `useState` |
| `computed` properties | `HomeView.vue`, `stores/cart.js` | `useMemo` |
| `v-for` list rendering | `HomeView.vue`, `CartSidebar.vue` | `.map()` in JSX |
| `v-if` / `v-show` | `CartSidebar.vue`, `ProductCard.vue` | `&&` / ternary |
| `v-model` two-way binding | `SearchFilter.vue` | `value` + `onChange` |
| Custom `v-model` (defineEmits) | `SearchFilter.vue` | Controlled component pattern |
| `<Transition>` animations | `App.vue`, `NavBar.vue` | react-transition-group / Framer Motion |
| `defineProps` / `defineEmits` | All components | `props` / callback props |
| Pinia store | `stores/cart.js` | React Context / Redux / Zustand |
| Vue Router (`useRoute`) | `ProductDetailView.vue` | React Router (`useParams`) |
| `watch` | `NavBar.vue` | `useEffect` |
| Single File Components (SFCs) | All `.vue` files | Separate `.jsx` + `.css` files |

---

## Prerequisites

Before running this project, make sure you have:

- **Node.js** version 18 or higher  
  → Download from [https://nodejs.org](https://nodejs.org)  
  → Verify your version: `node --version`

- **npm** version 9 or higher (comes bundled with Node.js)  
  → Verify: `npm --version`

- A terminal / command prompt

---

## Installation & Setup

### Step 1 — Clone or download the repository

If you have received this as a GitHub repo link:
```bash
git clone <repo-url>
cd cs732-tech-tutorial-wanyan2333
```

### Step 2 — Install dependencies

Run the following command in the project root directory (the folder containing `package.json`):

```bash
npm install
```

This will download all required packages into a `node_modules/` folder. This may take 30–60 seconds.

> **Note:** The `node_modules/` folder is intentionally not included in the repository (it is listed in `.gitignore`). You **must** run `npm install` before starting the project.

### Step 3 — Start the development server

```bash
npm run dev
```

You should see output like:
```
  VITE v5.x.x  ready in XXX ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

### Step 4 — Open in your browser

Open your browser and navigate to:
```
http://localhost:5173
```

The app should now be running! 🎉

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server with hot-reload |
| `npm run build` | Build the app for production (outputs to `dist/`) |
| `npm run preview` | Preview the production build locally |

---

## Project Structure

```
cs732-tech-tutorial-wanyan2333/
│
├── index.html              # App entry point (single HTML file)
├── vite.config.js          # Vite bundler configuration
├── package.json            # Project dependencies & scripts
├── .gitignore              # Excludes node_modules & dist from git
│
└── src/
    ├── main.js             # App bootstrap — mounts Vue, registers Pinia & Router
    ├── App.vue             # Root component — layout shell (NavBar + RouterView + CartSidebar)
    │
    ├── assets/
    │   └── main.css        # Global CSS variables, reset, transition classes
    │
    ├── data/
    │   └── products.js     # Hardcoded product catalogue & category list
    │
    ├── stores/
    │   └── cart.js         # Pinia cart store (state, getters, actions)
    │
    ├── router/
    │   └── index.js        # Vue Router — defines app routes
    │
    ├── components/
    │   ├── NavBar.vue       # Top navigation bar with cart button + badge
    │   ├── SearchFilter.vue # Search input + category filter pills
    │   ├── ProductCard.vue  # Individual product card in the grid
    │   └── CartSidebar.vue  # Sliding cart panel with quantity controls
    │
    └── views/
        ├── HomeView.vue          # Main product listing page
        └── ProductDetailView.vue # Individual product detail page
```

### Key architectural decisions

- **No backend / external API** — all product data is hardcoded in `src/data/products.js`. This keeps setup simple and the app fully self-contained.
- **Pinia** (not Vuex) — Pinia is the officially recommended state management library for Vue 3. It is simpler, fully TypeScript-friendly, and uses the Composition API style.
- **Composition API with `<script setup>`** — The modern Vue 3 approach, analogous to React hooks. The older "Options API" is still supported but `<script setup>` is now preferred.
- **`<style scoped>`** — Each component's CSS is automatically scoped to that component only, avoiding global CSS conflicts — similar in spirit to CSS Modules in React projects.

---

## Feature Walkthrough

### Home Page (`/`)
- Displays all 8 products in a responsive grid
- **Real-time search** — type in the search box to filter products instantly (powered by `v-model` + `computed`)
- **Category filter** — click category pills to filter by product type
- Shows "Sold Out" and "Low Stock" badges on product cards

### Product Detail Page (`/product/:id`)
- Click any product card or its name to navigate to the detail page
- Shows full product description, rating, stock status
- Add to Cart button (disabled if out of stock)
- Uses Vue Router's `useRoute()` to read the `:id` URL parameter

### Shopping Cart (sidebar)
- Click the **Cart** button in the navbar to open the cart
- Adjust item quantities with `+` / `−` buttons
- Remove individual items or clear the entire cart
- Live total calculation via Pinia `computed` getters
- Smooth slide-in animation using Vue's `<Transition>` component

---

## Vue vs React Quick Comparison

### Two-way data binding

**Vue** — `v-model` handles both reading and writing in one directive:
```vue
<input v-model="searchQuery" />
```

**React** — requires separate `value` and `onChange`:
```jsx
<input value={searchQuery} onChange={(e) => setSearchQuery(e.target.value)} />
```

---

### List rendering

**Vue** — `v-for` directive directly on the element:
```vue
<ProductCard v-for="product in filteredProducts" :key="product.id" :product="product" />
```

**React** — `.map()` inside JSX:
```jsx
{filteredProducts.map(product => <ProductCard key={product.id} product={product} />)}
```

---

### Computed / derived state

**Vue** — `computed()` automatically tracks dependencies, no dependency array needed:
```js
const filteredProducts = computed(() =>
  products.filter(p => p.name.includes(searchQuery.value))
)
```

**React** — `useMemo` requires a manual dependency array:
```js
const filteredProducts = useMemo(
  () => products.filter(p => p.name.includes(searchQuery)),
  [searchQuery]
)
```

---

### State management

**Vue (Pinia)** — define a store with state, getters, and actions in one place:
```js
export const useCartStore = defineStore('cart', () => {
  const items = ref([])
  const itemCount = computed(() => items.value.reduce((n, i) => n + i.quantity, 0))
  function addItem(product) { /* ... */ }
  return { items, itemCount, addItem }
})
```

**React (Context + useReducer)** — requires creating a Context, a Provider component, and a reducer separately.

---

## Technologies Used

| Technology | Version | Purpose |
|---|---|---|
| [Vue 3](https://vuejs.org/) | ^3.4 | UI framework |
| [Vite](https://vitejs.dev/) | ^5.0 | Build tool & dev server |
| [Pinia](https://pinia.vuejs.org/) | ^2.1 | State management |
| [Vue Router](https://router.vuejs.org/) | ^4.2 | Client-side routing |

---

## Troubleshooting

**"npm: command not found"**  
→ Node.js is not installed. Download it from [https://nodejs.org](https://nodejs.org) and restart your terminal.

**Port 5173 already in use**  
→ Vite will automatically try the next available port. Check the terminal output for the actual URL.

**Blank page / errors in console after `npm run dev`**  
→ Make sure you ran `npm install` first. If errors persist, try deleting `node_modules/` and running `npm install` again.

**Changes not showing in browser**  
→ Vite supports hot-reload; changes should appear instantly. If not, do a hard refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`).
