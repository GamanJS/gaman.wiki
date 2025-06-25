# Basic Authentication Middleware for GamanJS

## Overview

The Basic Authentication middleware for GamanJS provides HTTP Basic Authentication support. It allows you to secure your routes using either static credentials or a dynamic verification function. The middleware challenges unauthorized users and ensures that only authenticated users can access protected routes.

---

## Features

* **Static Authentication**: Define a fixed username and password for access.
* **Dynamic Authentication**: Validate credentials dynamically using a verification function.
* **Custom Responses**: Configure custom error messages for failed authentication attempts.
* **Realm Support**: Specify a custom authentication realm.

---

## Configuration Options

The `basicAuth` middleware accepts the following configuration options:

### Static Credentials

```ts
{
  username: string;   // The static username for authentication
  password: string;   // The static password for authentication
  realm?: string;     // (Optional) Custom realm for the authentication challenge
  invalidAuthMessage?: string | object | MessageFunction; // (Optional) Custom response message for failed authentication
}
```

### Dynamic Verification

```ts
{
  verifyAuth: (
    username: string,
    password: string,
    ctx: Context
  ) => boolean | Promise<boolean>;  // Function to dynamically validate credentials
  realm?: string;                   // (Optional) Custom realm for the authentication challenge
  invalidAuthMessage?: string | object | MessageFunction; // (Optional) Custom response message for failed authentication
}
```

---

## Example Usage

### Static Authentication Example

```ts
import { defineBlock, basicAuth, Response } from "gaman";

export default defineBlock({
  path: "/secure",
  includes: [
    basicAuth({
      username: "admin",
      password: "password123",
      realm: "Admin Area",
      invalidAuthMessage: "Invalid username or password!",
    }),
  ],
  routes: {
    "/dashboard": (ctx) => {
      return Response.json({ message: "Welcome to the Admin Dashboard" });
    },
  },
});
```

### Dynamic Authentication Example

```ts
import { defineBlock, basicAuth, Response } from "gaman";

export default defineBlock({
  path: "/api",
  includes: [
    basicAuth({
      verifyAuth: async (username, password, ctx) => {
        // Example dynamic credential validation
        return username === "user" && password === "secret";
      },
      realm: "API Access",
      invalidAuthMessage: (ctx) => {
        return { error: "Unauthorized", reason: "Invalid credentials" };
      },
    }),
  ],
  routes: {
    "/data": (ctx) => {
      return Response.json({ message: "Secure Data" });
    },
  },
});
```

---

## Behavior

1. **Authentication Header**: The middleware checks for the `Authorization` header in the incoming request.
2. **Credential Extraction**: It extracts the username and password from the header using Base64 decoding.
3. **Validation**:

   * For static authentication, it compares the provided credentials with the configured `username` and `password`.
   * For dynamic authentication, it invokes the `verifyAuth` function to validate the credentials.
4. **Success**: If credentials are valid, the request proceeds to the next handler.
5. **Failure**: If authentication fails, the middleware responds with a `401 Unauthorized` status and the specified challenge in the `WWW-Authenticate` header.

---

## Advanced Options

### Custom Invalid Authentication Message

You can provide a custom message when authentication fails:

* **String**:

  ```ts
  invalidAuthMessage: "Access Denied!"
  ```

* **Object**:

  ```ts
  invalidAuthMessage: { error: "Unauthorized", code: 401 }
  ```

* **Function**:

  ```ts
  invalidAuthMessage: (ctx) => {
    return { error: "Invalid credentials", path: ctx.request.url };
  }
  ```

---

## Best Practices

* Use HTTPS to protect credentials during transmission.
* For dynamic authentication, ensure your verification logic is performant and secure.
* Customize the `realm` property to provide meaningful context for the authentication challenge.

---

## Additional Notes

* The `WWW-Authenticate` header includes the configured `realm` to guide the client in responding to the challenge.
* Middleware runs sequentially, so you can combine `basicAuth` with other middleware for layered security.

For more advanced usage and examples, refer to the GamanJS documentation.
