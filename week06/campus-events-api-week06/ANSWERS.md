# Week 6 Answers

## 1. Is DELETE still idempotent if the second call returns 404?
Yes, `DELETE` is still idempotent. Idempotency means that making the same request once or multiple times leaves the **server state** in the same final condition, not that the HTTP status code must be identical every time. After the first `DELETE /events/2`, event 2 no longer exists; calling it a second time still leaves event 2 deleted, even though the server reports `404`.

## 2. Which program blocks the response without CORS, and why can curl read it?
The **web browser** blocks the Vue app from reading the response, not the NestJS server. CORS is a browser security policy that restricts JavaScript on one origin (`localhost:5173`) from reading responses from another origin (`localhost:3000`) unless the server sends the proper `Access-Control-Allow-Origin` header. Because `curl` is a command-line HTTP client rather than a browser, it does not enforce CORS and prints the server's response anyway.

## 3. Who creates EventsService, when, and how many are created?
NestJS's **dependency injection (DI) container** creates `EventsService` automatically when the application starts up and initializes `EventsModule`. By default, NestJS providers are **singletons**, so only **one** instance is created and shared wherever it is injected (including both `EventsController` and `BookingsService`).

## 4. Which line of code refuses `"booked": 50`, and what happens without it?
The `forbidNonWhitelisted: true` option in the `ValidationPipe` inside `src/setup.ts` refuses it with a `400` error, because `booked` is not declared on `CreateEventDto`. Without `forbidNonWhitelisted: true` (while `whitelist: true` is still enabled), NestJS would silently strip `"booked": 50` from the incoming payload instead of rejecting the request, and the event would be created normally with `booked: 0`.

## 5. Why is the "not enough seats" rule in BookingsService and not in BookingsController or only in the Vue form?
Enforcing the rule only in the Vue form is unsafe because anyone can bypass the frontend and send a `POST` request directly using `curl` or another HTTP client. Placing the rule in `BookingsService` rather than `BookingsController` keeps the controller focused strictly on HTTP routing while keeping business logic reusable, consistent, and easy to unit-test without an HTTP layer.
