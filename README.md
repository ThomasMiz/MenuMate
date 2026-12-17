<p align="center">
  <img src="frontend/public/static/noscript/logo.png" alt="MenuMate" width="320">
</p>

<p align="center">Find restaurants, browse their menus and order food for delivery, takeaway or dine-in.</p>

> [!NOTE]
> MenuMate was built in 2023 as the main project of the Web Applications course at [ITBA](https://www.itba.edu.ar/), where it was graded 9/10. It was hosted during the course and is no longer online. This repository is kept as an archive.

![MenuMate's landing page, with a search bar and the top rated restaurants](gallery/1-landing.png)

<table>
  <tr>
    <td width="50%"><img src="gallery/2-restaurant-view.png" alt="A restaurant's menu, with the order being built on the side"></td>
    <td width="50%"><img src="gallery/4-restaurant-pending-orders-view.png" alt="The restaurant's pending orders"></td>
  </tr>
  <tr>
    <td align="center">A diner builds an order from a restaurant's menu</td>
    <td align="center">The order shows up in the restaurant's pending orders</td>
  </tr>
  <tr>
    <td width="50%"><img src="gallery/5-restaurant-pending-order.png" alt="Order details for the restaurant, with buttons to cancel or confirm it"></td>
    <td width="50%"><img src="gallery/6-customer-view-order.png" alt="The diner's view of the order, with a progress bar showing it's ready"></td>
  </tr>
  <tr>
    <td align="center">The restaurant reviews the order and confirms it</td>
    <td align="center">The diner follows its progress until it's delivered</td>
  </tr>
</table>

## Features

- **Diners** search restaurants by name, dish, specialty and tags, order from their menus and follow each order's status until it's delivered. They can also save addresses and review restaurants.
- **Restaurant staff** manage the menu, promotions and incoming orders, and reply to reviews. Each restaurant has an owner, admins and order handlers, with different permissions.
- **Moderators** handle reports about restaurants and can deactivate them.

Users get email notifications for account verification, password resets and order updates. The site is available in English and Spanish.

## One app, three architectures

The point of the course was to migrate the same app progressively through higher-level tools, starting with raw JDBC persistence and server-rendered JSP views and ending with Hibernate ORM and a React SPA. The goal was to learn good code structure to make those transitions easier, and to understand what these tools do behind the scenes.

| Phase | Stack | What changed |
| --- | --- | --- |
| 1 | Spring MVC with JSP views, JDBC and raw SQL | The initial app |
| 2 | Spring MVC, Hibernate | Persistence layer rewritten with Hibernate |
| 3 | Jersey REST API, React SPA | Server-side views replaced by a JSON API and a single-page app |

By structuring the code into layered modules, each migration stayed mostly within one layer. The process wasn't entirely clean though, for example new UX improvements brought by the SPA propagated changes down to the service layer.

## Architecture

| Module | Contents |
| --- | --- |
| `models` | Domain entities, mapped with JPA |
| `interfaces` | Service and DAO interfaces, so layers depend on contracts rather than implementations |
| `persistence` | DAOs built with Hibernate, tested against HSQLDB |
| `services` | Business logic, transactions and emails |
| `webapp` | The Jersey REST API, Spring Security and JWT authentication |
| `frontend` | The React SPA, built by Maven and bundled into the same WAR |

## Highlights

### REST API

- Nested resources, e.g. `/restaurants/{id}/categories/{id}/products`, with responses linking to related resources by URI.
- Versioned vendor media types, such as `application/vnd.menumate.orders.v1+json`.
- JWT authentication with access and refresh tokens.
- Pagination through `Link` headers.
- Caching with `ETag` and `Last-Modified` conditional requests, plus `Cache-Control`.
- Language negotiation with `Accept-Language` and `Content-Language`.
- Deleted resources answer `410 Gone` rather than `404 Not Found`.

### Persistence

- The restaurant search builds its SQL dynamically from the selected filters and sort order, with bound parameters and escaped `LIKE` wildcards to prevent SQL injection.
- Queries are written to avoid Hibernate's N+1 problem. For example, the search pages restaurant IDs first, then loads them all in a single query.
- Restaurants, menus and products are deleted logically. Changing a product's price creates a new version of it, so past orders keep the prices they were placed at.

### Frontend

- React with Vite, React Query for server state, and Formik with Yup for forms.
- Internationalized with i18next.
- Tested with Vitest, Testing Library and Mock Service Worker.

## Tech stack

- **Backend:** Java 8, Spring 4 (Core, Security), Jersey, Hibernate 5 / JPA, JWT, Maven
- **Database:** PostgreSQL, with HSQLDB for tests
- **Frontend:** React 18, Vite, React Query, React Router, Formik, Yup, i18next, Bootstrap
- **Testing:** JUnit, Mockito, Vitest, Testing Library, Mock Service Worker

## Running locally

Maven builds the whole project, React frontend included, into a WAR to deploy on Tomcat. It needs a PostgreSQL database (`docker-compose.yaml` starts one) and a `webapp/src/main/resources/application.properties` file, which isn't included in this repository. That file sets:

- `database.url`, `database.username` and `database.password`
- `mailer.host`, `mailer.port`, `mailer.email` and `mailer.password` for the SMTP account that sends emails

## Team

- Alejo Flores Lucey ([@alejofl](https://github.com/alejofl))
- Iván Chayer ([@ichayer](https://github.com/ichayer))
- Nehuén Gabriel Llanos ([@NehuenLlanos](https://github.com/NehuenLlanos))
- Thomas Mizrahi ([@ThomasMiz](https://github.com/ThomasMiz))
