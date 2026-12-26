# Online Food Delivery

<img src="https://skillicons.dev/icons?i=react,vite,nodejs,express,mongodb,firebase" alt="React, Vite, Node.js, Express, MongoDB and Firebase" height="44">

[Run locally](#run-locally) · [Tests and builds](#tests-and-builds) · [API overview](#api-overview)

A full-stack ordering application with a React storefront, a separate admin dashboard and an Express API backed by MongoDB. Customers can browse the menu, manage a cart, choose cash on delivery or Stripe checkout and track orders. Staff can manage menu items and update order status.

## Explore the code

```mermaid
flowchart LR
    S[React storefront] -->|Cart and orders| A[Express API]
    D[Admin dashboard] -->|Menu and status| A
    A -->|Store and retrieve| M[(MongoDB)]
    A -->|Card payments| P[Stripe Checkout]
```

<details>
<summary><strong>Trace an order through the application</strong></summary>

1. The [cart state](./Frontend/src/context/StoreContext.jsx) connects the storefront to the API.
2. The [order routes](./backend/src/routes/OrderRoute.js) dispatch checkout requests to the [order controller](./backend/src/controllers/OrderController.js).
3. The [payment strategy](./backend/src/strategies/PaymentStrategy.js) handles Stripe checkout and cash on delivery separately.
4. Staff use the [admin dashboard](./admin/src/App.jsx) to update order status.

</details>


| Component | Where to start | Local URL |
| --- | --- | --- |
| [Storefront](./Frontend) | [Cart and menu state](./Frontend/src/context/StoreContext.jsx) | http://localhost:5173 |
| [Admin dashboard](./admin) | [API client](./admin/src/services/ApiService.js) | http://localhost:5174 |
| [Express API](./backend) | [Server entry point](./backend/src/server.js) | http://localhost:4002 |

The [routes](./backend/src/routes) connect requests to [controllers](./backend/src/controllers). The [services](./backend/src/services) handle business logic, including cart updates and payment processing. [Mongoose models](./backend/src/models) define the stored data.

## Run locally

Use Node.js 22.12 or newer in the 22.x series, npm and a running MongoDB instance. The commands below use a Bash-compatible shell.

```bash
git clone https://github.com/shamsuzzamanhisham-alt/Online_Food_DeliVary.git
cd Online_Food_DeliVary
npm --prefix backend install
npm --prefix Frontend install
npm --prefix admin install
mkdir -p backend/uploads
```

### 1. Configure the API

Create `backend/.env` with your local settings. Replace the JWT placeholder with a long, randomly generated secret.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/food-delivery
JWT_SECRET=replace-with-a-random-local-secret
PORT=4002
FRONTEND_URL=http://localhost:5173
```

The API defaults to port 4000. This setup uses **4002** because the [admin dashboard](./admin/src/App.jsx) and [storefront authentication service](./Frontend/src/services/authService.js) use that port.

### 2. Point the storefront at your local server

Create `Frontend/.env` so the storefront loads the local API instead of its hosted fallback.

```dotenv
VITE_API_URL=http://localhost:4002
```

For Stripe checkout, set `STRIPE_SECRET_KEY` in `backend/.env` using a test key. For Firebase sign-in, supply the six `VITE_FIREBASE_*` values listed in the [Firebase configuration](./Frontend/src/firebase/config.js) and enable the relevant providers in your Firebase project.

Keep credentials out of Git. Vite exposes `VITE_*` variables to the browser. Store server secrets only in the backend environment.

### 3. Start each service

Run each command in a separate terminal from the repository root.

```bash
npm --prefix backend run dev
npm --prefix Frontend run dev -- --port 5173 --strictPort
npm --prefix admin run dev -- --port 5174 --strictPort
```

Open [the API root](http://localhost:4002/) and look for `API Working Successfully`. With an empty database, use the admin dashboard to add a menu item with an image. Refresh the storefront and check that the item appears. Uploaded images are stored in `backend/uploads` and served at `/images`.

## Tests and builds

Each component has its own Vitest suite. See the [storefront guide](./Frontend/README.md) and [backend test guide](./backend/src/test/unit/README.md) for focused runs. Run these from the repository root.

```bash
npm --prefix backend test
npm --prefix Frontend test
npm --prefix admin test -- --run
npm --prefix Frontend run build
npm --prefix admin run build
```

## API overview

| Routes | Purpose |
| --- | --- |
| [`/api/user`](./backend/src/routes/UserRoute.js) | Register, sign in and retrieve a profile |
| [`/api/food`](./backend/src/routes/FoodRoute.js) | List, search and manage menu items |
| [`/api/cart`](./backend/src/routes/CartRoute.js) | Add, remove, retrieve and clear cart items |
| [`/api/order`](./backend/src/routes/OrderRoute.js) | Place orders, verify payments, review history and update status |

## License

ISC
