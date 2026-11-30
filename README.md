# FreshCart — React E-commerce

A complete **React** storefront built on the Route Academy E-commerce API. Focused on real junior-level skills: API integration, auth, protected routes, cart, wishlist, checkout, validation, and polished UX.

**Live:** [ecommerce-project-ten-teal.vercel.app](https://ecommerce-project-ten-teal.vercel.app)

---

## Features

- Responsive home, products, categories, and brands pages
- Product search, category filter, and sorting
- Product details with quantity selector
- Register / login with token-based auth
- Protected cart, wishlist, and checkout routes
- Cart: add, update quantity, remove, clear
- Wishlist add / remove
- Checkout session + order success page
- Toast notifications, form validation
- Skeleton loaders, empty states, and error states with retry
- Coupon UI (demo: `KARIM10`) and order summary

---

## Tech stack

| Tool | Role |
|------|------|
| React | UI |
| Vite | Build tooling |
| React Router DOM | Routing |
| Lucide React | Icons |
| CSS3 | Styling |
| Route E-commerce API | Backend data & auth |

**API base URL:** `https://ecommerce.routemisr.com/api/v1`

---

## Run locally

```bash
npm install
npm run dev
```

Optional — copy env example and adjust if needed:

```bash
cp .env.example .env
```

```env
VITE_API_BASE_URL=https://ecommerce.routemisr.com/api/v1
```

```bash
npm run build    # production build
npm run preview  # preview build
```

---

## Project structure

```txt
src/
  components/   # Shared UI (navbar, cards, skeletons, …)
  context/      # Auth, cart, wishlist, toast
  pages/        # Route screens
  services/     # API calls
  utils/        # Helpers
```

---

## Main API endpoints

```txt
GET/POST     /products, /products/:id
GET          /categories, /brands
POST         /auth/signup, /auth/signin
GET/POST/PUT/DELETE  /cart …
GET/POST/DELETE      /wishlist …
POST         /orders/checkout-session/:cartId
```

---

## Why this project

Shows practical frontend skills for React roles: component structure, API work, auth flows, protected routes, state management, validation, and responsive UI polish.

---

## Author

**Menna Mohamed** — Frontend Developer

- GitHub: https://github.com/mennamohamed111675
- Live demo: https://ecommerce-project-ten-teal.vercel.app
- LinkedIn: https://www.linkedin.com/in/menna-mohamed-765056382
- Email: mennamohamed111675@gmail.com

License: MIT
