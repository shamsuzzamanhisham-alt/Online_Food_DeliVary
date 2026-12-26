# Food delivery storefront

<img src="https://skillicons.dev/icons?i=react,vite,js,css,firebase" alt="React, Vite, JavaScript, CSS and Firebase" height="44">

The customer app lets visitors browse the menu, sign in, manage a cart, place an order and check its status. The [admin dashboard](../admin) is a separate application.

## Start the storefront

Start MongoDB and the API using the [full setup guide](../README.md#run-locally). The local sign-in service expects the backend on port **4002**.

Create `Frontend/.env` and set the base URL used by the storefront.

```dotenv
VITE_API_URL=http://localhost:4002
```

From the repository root, run the following commands.

```bash
npm --prefix Frontend install
npm --prefix Frontend run dev -- --port 5173 --strictPort
```

Open [the storefront](http://localhost:5173/). If the menu is empty, check that you have added a food item through the admin dashboard. Restart Vite after changing environment variables.

## Trace a customer journey

| Page | Route | Source |
| --- | --- | --- |
| Browse items | `/menu` | [Menu](./src/pages/Menu/menu.jsx) |
| Review the basket | `/cart` | [Cart](./src/pages/Cart/cart.jsx) |
| Enter delivery details | `/order` | [Place order](./src/pages/Place%20Order/placeorder.jsx) |
| Return from Stripe | `/verify` | [Payment verification](./src/pages/verify/verify.jsx) |
| Check order status | `/myorders` | [Order history](./src/pages/myOrders/myorders.jsx) |

[App.jsx](./src/App.jsx) defines the routes. [StoreContext](./src/context/StoreContext.jsx) manages shared cart and menu state. The [authentication service](./src/services/authService.js) handles sign-in requests.

<details>
<summary><strong>Firebase and payment configuration</strong></summary>

For social sign-in, use the client configuration names in [Firebase config](./src/firebase/config.js) and enable the providers you need in Firebase. Vite exposes variables prefixed with `VITE_` to the browser.

Store the Stripe test secret, database connection string and JWT signing secret only in the backend environment. Do not commit environment files.

</details>

## Development checks

Run from the repository root.

```bash
npm --prefix Frontend run lint
npm --prefix Frontend test
npm --prefix Frontend run test:coverage
npm --prefix Frontend run build
```

For a focused test, run `npm --prefix Frontend test -- src/context/StoreContext.test.jsx`. The [Vite configuration](./vite.config.js) defines the Vitest environment and test file patterns.
