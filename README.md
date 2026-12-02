# ShipSmart: Shipping Management System (Web)

Angular front end for **ShipSmart**, a shipping and delivery management platform. Merchants create orders, employees manage and dispatch them, and delivery reps carry them out. This repo is the web client. The back end lives in [shipping-management-system-api](https://github.com/khaledaymanmahmoud/shipping-management-system-api).

**Live demo:** https://shipping-management-system.vercel.app/

![Dashboard](docs/screenshots/dashboard.png)

## What it does

- Order lifecycle from creation to delivery, with statuses such as New, Pending, Delivered to the Representative, Delivered, Partially Delivered, Postponed, Cannot Be Reached, Canceled by Customer and Rejected (with or without payment).
- Separate workspaces for each role, with route guards on both role and permission.
- Management of merchants, delivery reps, employees, branches, cities and governorates, shipping types and pricing standards.
- Permission groups that decide which modules an employee can view or edit.
- Print and export for order lists, plus password reset by email.

## Roles

| Role | What they can do |
| --- | --- |
| Admin | Full access, including settings and permission groups |
| Employee | Manage orders, users and places, limited by their permission group |
| Merchant | Create and track their own orders |
| Delivery rep (shipping representative) | See assigned orders and update delivery status |

## Screenshots

| | |
| --- | --- |
| ![Login](docs/screenshots/login.png) **Login** | ![Orders list](docs/screenshots/orders-list.png) **Orders list** |
| ![Order details](docs/screenshots/order-details.png) **Order details** | ![Merchants](docs/screenshots/merchants.png) **Merchants** |
| ![Employees](docs/screenshots/employees.png) **Employees** | ![Permission groups](docs/screenshots/permission-groups.png) **Permission groups** |
| ![Merchant orders](docs/screenshots/merchant-orders.png) **Merchant view: order history** | |

## Tech stack

- Angular 19 (standalone components, router with guards, HTTP interceptor for JWT)
- TypeScript 5.7, RxJS 7.8
- Karma and Jasmine for unit tests
- Deployed on Vercel

## Project structure

```
src/app/
  components/
    employee/    # orders, users, places, branches, permissions, settings
    merchant/    # merchant dashboard and orders
    delivery/    # delivery rep dashboard and orders
  pages/auth/    # login, forgot and reset password
  core/          # guards, interceptors, models, services
  shared/        # profile, not-found, unauthorized
```

Auth flow: the login call returns a JWT, the role and a permission map. `authGuard`, `roleGuard` and `permissionOrRoleGuard` use them to protect routes, and `authInterceptor` adds the token to API calls.

## API Documentation

Full interactive API reference (ReDoc) for the Shipping Management System: [View the API docs](https://api-documentation-iota.vercel.app/?spec=specs/ShippingManagementSystem.json&n1=Shipping&n2=Management).

## Run locally

You need Node.js 18+ and the Angular CLI.

```bash
git clone https://github.com/khaledaymanmahmoud/shipping-management-system-web.git
cd shipping-management-system-web
npm install
npm start        # serves http://localhost:4200
```

Point the app at an API: start [shipping-management-system-api](https://github.com/khaledaymanmahmoud/shipping-management-system-api) locally (see its README), then make sure the API base URL used in the services under `src/app/core/services` matches your local API address. The API allows `http://localhost:4200` through CORS.

Other commands:

```bash
npm run build    # production build in dist/
npm test         # unit tests
```

## Demo accounts

The live demo runs on fictional seed data. Every seeded user has an `@example.com` email, and the password for all of them is `Demo@12345`. You can find emails in the lists inside the app, for example:

- Employee: `saramahmoud@example.com`
- Merchant: `noor.fashion@example.com`

Please don't change or delete data on the shared demo.

## Related

- API: https://github.com/khaledaymanmahmoud/shipping-management-system-api

## License

MIT, see [LICENSE](LICENSE).
