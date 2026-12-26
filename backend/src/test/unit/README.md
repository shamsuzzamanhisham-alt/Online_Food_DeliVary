# Backend unit tests

The backend uses **Vitest** in a Node.js environment. The [test configuration](../../../vitest.config.js) loads [shared setup](../setup.js) and discovers both unit and integration tests under `src/test`.

## Run the tests

Use the following commands from the repository root.

```bash
npm --prefix backend install
npm --prefix backend test -- src/test/unit
```

| Task | Command |
| --- | --- |
| Run one test file | `npm --prefix backend test -- src/test/unit/cartService.test.js` |
| Watch unit tests | `npm --prefix backend run test:watch -- src/test/unit` |
| Run the integration suite | `npm --prefix backend test -- src/test/integration` |
| Run all backend tests | `npm --prefix backend test` |
| Generate coverage | `npm --prefix backend run test:coverage` |

Coverage uses the V8 provider and writes reports to `backend/coverage/`. See [package scripts](../../../package.json) and the [project setup guide](../../../../README.md#run-locally).

## Find a test

| Area | Examples |
| --- | --- |
| Authentication | [Middleware](./AuthMiddlewareNew.test.js) · [User service](./userService.test.js) |
| Request handling | [Cart](./CartControllerNew.test.js) · [Food](./FoodControllerNew.test.js) · [Orders](./OrderControllerNew.test.js) · [Users](./UserControllerNew.test.js) |
| Business logic | [Cart](./cartService.test.js) · [Food](./foodService.test.js) · [Orders](./orderService.test.js) |
| Payments | [Payment strategies](./PaymentStrategyNew.test.js) · [Stripe service](./stripeService.test.js) |
| Uploads and validation | [File strategies](./fileUploadStrategies.test.js) · [Base strategies](./baseStrategies.test.js) · [Middleware and factory](./middlewareAndFactory.test.js) |
| Persistence and email | [Models](./models.test.js) · [Email service](./EmailService.test.js) |

## Adding a test

Use a filename ending in `.test.js` so Vitest discovers it. Keep external calls isolated with test doubles, and cover a success case and a failure case. For requests that exercise the API through HTTP, see the [integration tests](../integration).
