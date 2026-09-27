# API Design

## Supported Protocols

### MVP — REST

Supported HTTP methods:

- GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS

### Future Support

| Protocol | Features |
|----------|----------|
| GraphQL | Query editor, variables, schema introspection |
| WebSocket | Connect/Disconnect, send/receive messages |
| gRPC | Service discovery, unary/streaming, metadata |

## Request Model

### Method

HTTP method defining the operation (GET, POST, PUT, PATCH, DELETE).

### URL

Complete endpoint URL: `https://api.example.com/users`

### Headers

Key-value pairs:
```
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json
```

### Query Parameters

Optional URL parameters: `GET /users?page=1&limit=20`

### Body

Supported body types:

- JSON
- Form Data
- URL Encoded
- XML
- Plain Text
- Binary

### Authentication

Supported methods:

- None
- API Key
- Bearer Token
- Basic Authentication
- OAuth 2.0

## Response Model

### Status Code

HTTP status: 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 404 Not Found, 500 Internal Server Error.

### Headers

Server metadata: `Content-Type: application/json`, `Cache-Control: no-cache`

### Body

Response payload: JSON, XML, HTML, Plain Text, Binary Data.

### Timing

Performance metrics: DNS lookup, TCP connection, TLS handshake, TTFB, total response time.

### Size

Transfer information: request size, response size, total bytes.

## Design Goals

- Protocol-independent where possible
- Easy to extend for future protocols
- Serializable for storage
- Simple to display in UI
- Compatible with collections, history, and environments
