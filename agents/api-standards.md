# API Standards & Contracts

## 1. Endpoint Naming & URI Construction

- **Resource-Centric:** URIs must represent resources (nouns), never actions (verbs).
  - _Valid:_ `POST /api/v1/users`
  - _Invalid:_ `POST /api/v1/createUser`
- **Pluralization:** Resource names must always be pluralized for consistency.
  - _Valid:_ `/api/v1/products/123`
  - _Invalid:_ `/api/v1/product/123`
- **Casing:** URIs must be strictly lowercase and use kebab-case for multi-word segments.
  - _Valid:_ `/api/v1/user-profiles`
- **Nesting:** Limit nested resources to one level deep to avoid complex URIs. If deeper relations are needed, filter via query parameters on the root resource.
  - _Valid:_ `GET /api/v1/users/123/orders`
  - _Invalid:_ `GET /api/v1/users/123/orders/456/items` (Use `GET /api/v1/orders/456/items` instead).

## 2. Request & Response Formats

- **Content-Type:** All API requests and responses must strictly use `application/json`. `multipart/form-data` is only permitted for file uploads.
- **Response Envelope:** All successful responses must return a flat, predictable JSON structure containing a data key. Metadata (like pagination) belongs at the root level alongside data.
  Exception: Responses utilizing the 204 No Content status code (e.g., successful DELETE operations) are explicitly exempt from this envelope requirement and must return an empty body in strict adherence to HTTP protocols.
  ```json
  {
    "success": true,
    "data": { ... },
    "meta": { ... } // Optional: For pagination or processing time
  }
  ```
- **Payload Validation:** All incoming request bodies, query parameters, and route parameters must be validated at the Controller boundary using a strict schema validation library (e.g., Zod). Unvalidated data must never reach the Service layer.

## 3. Standardized HTTP Methods

- **GET:** Read-only retrieval. Must be idempotent and never mutate state.
- **POST:** Resource creation. Must return a `201 Created` status and the newly created resource in the `data` payload.
- **PUT:** Complete resource replacement. The payload must contain the entire resource structure.
- **PATCH:** Partial resource update. Only the fields provided in the payload should be mutated.
- **DELETE:** Resource removal (or soft deletion). Must return `204 No Content` or `200 OK` with a confirmation payload.

## 4. Query Parameters (Filtering, Sorting, Pagination)

- **Pagination:** Use offset-based pagination by default (`page` and `limit`). The response must include a `meta` object detailing `totalItems`, `totalPages`, and `currentPage`.
  - _Pattern:_ `?page=2&limit=50`
- **Sorting:** Use the `sort` parameter. Prefix with a minus sign (`-`) for descending order. Multiple sorts are comma-separated.
  - _Pattern:_ `?sort=-createdAt,name`
- **Filtering:** Use direct field names. For complex operators, use bracket notation.
  - _Pattern:_ `?status=active&price[gte]=100`

## 5. Error Handling

- **Centralized Handling:** Controllers must never send error responses directly. Errors must be thrown to the Express centralized error-handling middleware.
- **Error Payload:** All errors must return a `success: false` flag and a standardized `error` object. Stack traces are strictly forbidden in production environments.
  ```json
  {
    "success": false,
    "error": {
      "code": "VALIDATION_FAILED",
      "message": "The provided input is invalid.",
      "details": [{ "field": "email", "issue": "Invalid email format" }]
    }
  }
  ```

## 6. Security & Versioning

- **Versioning:** API versioning is mandatory and must be included in the URI structure (e.g., `/api/v1/...`). Header-based versioning is not permitted.
- **Authentication:** Protected endpoints must require a valid JWT passed via the `Authorization: Bearer <token>` header. Cookies may only be used if strict CSRF protections are implemented.
- **Rate Limiting:** Global rate limiting must be applied to all endpoints, with stricter limits on authentication routes (`/login`, `/register`, `/reset-password`) to prevent brute-force attacks.
