# CORS Middleware for GamanJS

## Overview

The CORS (Cross-Origin Resource Sharing) middleware for GamanJS allows you to configure and enable CORS for your application. This middleware ensures that your application can handle cross-origin requests securely and flexibly by defining specific rules for allowed origins, headers, methods, and other parameters.

---

## Features

* **Customizable Origins**: Define which origins are allowed to access your resources.
* **Allowed Methods**: Specify HTTP methods allowed for cross-origin requests.
* **Allowed Headers**: Restrict or allow specific headers in requests.
* **Exposed Headers**: Control which response headers are accessible by the client.
* **Credential Support**: Allow cookies or authentication data to be included in requests.
* **Max-Age Setting**: Define how long preflight request results are cached.

---

## Configuration Options

The `cors` middleware accepts the following options:

```ts
export type CorsOptions = {
  origin?: string | string[] | null;  // Allowed origin(s) for the request.
  allowMethods?: string[];           // HTTP methods allowed for the request. Default: ["GET", "HEAD", "POST", "PUT", "DELETE", "OPTIONS"]
  allowHeaders?: string[];           // Headers allowed in the request. Default: ["Content-Type", "Authorization"]
  maxAge?: number;                   // Maximum cache age for preflight requests (in seconds).
  credentials?: boolean;             // Whether to include credentials (cookies, HTTP auth, etc.).
  exposeHeaders?: string[];          // Headers exposed to the client in the response.
};
```

---

## Example Usage

### Basic Configuration

```ts
import { defineBlock, cors, Response } from "gaman";

export default defineBlock({
  path: "/api",
  includes: [
    cors({
      origin: "*",
      allowMethods: ["GET", "POST"],
      allowHeaders: ["Content-Type", "Authorization"],
      credentials: true,
    }),
  ],
  routes: {
    "/data": (ctx) => {
      return Response.json({ message: "Public API Data" });
    },
  },
});
```

### Advanced Configuration

```ts
import { defineBlock, cors, Response } from "gaman";

export default defineBlock({
  path: "/secure",
  includes: [
    cors({
      origin: ["https://example.com", "https://another.com"],
      allowMethods: ["GET", "PUT"],
      allowHeaders: ["X-Custom-Header"],
      exposeHeaders: ["X-Response-Time"],
      maxAge: 3600, // Cache preflight responses for 1 hour
      credentials: true,
    }),
  ],
  routes: {
    "/info": (ctx) => {
      return Response.json({ message: "Secure Data" });
    },
  },
});
```

---

## Behavior

1. **Origin Validation**: The middleware checks the `Origin` header in the request and matches it against the allowed origins.
2. **Header Addition**: Sets the appropriate CORS headers based on the provided configuration.
3. **Preflight Requests**:

   * Handles `OPTIONS` requests and adds the necessary headers for preflight responses.
   * Returns a `204 No Content` response for valid preflight requests.
4. **Normal Requests**: Adds the required CORS headers and continues to the next middleware or handler.

---

## Best Practices

* **Restrict Origins**: Avoid using `*` for production environments. Define specific allowed origins.
* **Set Credentials Carefully**: Only enable credentials if necessary and ensure the origin is explicitly defined.
* **Cache Preflight Responses**: Use the `maxAge` option to reduce the number of preflight requests.
* **Secure Headers**: Only expose the headers that are required by the client.

---

## Additional Notes

* The `origin` option supports dynamic arrays to allow multiple origins.
* Preflight requests are automatically handled when the `OPTIONS` method is detected.
* Middleware runs sequentially, allowing you to combine `cors` with other middleware for enhanced security and functionality.

For more advanced examples and use cases, refer to the GamanJS documentation.
