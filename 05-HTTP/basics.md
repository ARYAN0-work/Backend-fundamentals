- backend is vast so lets talk about what used often

# HTTP

- medium broweser talk to servers ; there are lot of other also

# two ideas => heart of HTTP

1. Statelessnes:

no memory of past interactions

````bash

if 1 req carry header blah blah as res give back these req => it forgot about 1st one and treat as 1 as unrelated event

````
- user have to provide each credential => cookie , token  etc

> BENEFITS:-

1. SIMPLICTY
2. SCALABILTY

Bcz its stateless devlopers use state mangment tecqniue like cookies or seesions or token to maintain continuity in interaction

2. CLient SERVER model

Client-Server Architecture & HTTP Basics
1. Client
- A web browser or mobile application.
- Initiates communication by sending requests to the server.
- Provides information such as URL, headers and request body.
2. Server
- Hosts websites and APIs.
- Waits for incoming client requests.
- Processes requests and sends appropriate responses, such as HTML, JSON, text or files.
3. HTTP Protocol
- Communication follows a request-response model.
- The client initiates the request.
- The server processes it and returns a response.
- HTTP and HTTPS follow the same fundamental request-response principles.
- HTTPS adds encryption and security through TLS.
4. TCP (Transmission Control Protocol)

>HTTP traditionally uses TCP as its transport protocol.

TCP provides:
- Reliable data delivery.
- Ordered data transmission.
- Connection establishment between communicating endpoints.
- Error detection and retransmission when necessary.
Note: HTTP/1.1 and HTTP/2 typically use TCP, whereas HTTP/3 uses QUIC over UDP.
5. What Should Backend Engineers Focus On?

![alt text](image.png) **OSI MODEL**

Backend engineers primarily work at the application layer, dealing with:
- HTTP requests and responses.
- Headers and status codes.
- Routing.
- Request processing.
- API communication.
Understanding lower-level networking concepts like TCP handshakes and TLS negotiation is useful, but we don't need to dive deeply into them right now.

Key takeaway: Understand HTTP's request-response model first. Networking details provide the foundation underneath it.

### Evolution of HTTP Versions

![alt text](image-1.png)

HTTP has evolved over time to improve communication speed, efficiency and reliability.
1. HTTP/1.0
- Opened a new TCP connection for each request.
- Closed the connection after receiving the response.
2. HTTP/1.1
Introduced Persistent Connections (Keep-Alive).
- Multiple requests and responses can use the same TCP connection.
- Introduced chunked transfer encoding.
3. HTTP/2
Introduced several performance improvements:
- Multiplexing: Multiple request-response streams over one connection.
- Binary Framing: Uses binary frames instead of plain-text message framing.
- HPACK: Compresses HTTP headers.
- Server Push: Allowed servers to proactively send resources (now deprecated in browsers).
4. HTTP/3
Introduced a major transport-layer change:
- Uses QUIC over UDP instead of TCP.
- Faster connection establishment.
- Reduced latency.
- Better handling of packet loss.
- Supports multiplexing without TCP's cross-stream head-of-line blocking.

````bash
What Should You Remember as a Backend Engineer?
You don't need to master the networking internals right now.
````

> Just understand:
1. Clients and servers communicate through network connections.
2. HTTP defines how requests and responses are structured.
3. Different HTTP versions improve communication efficiency.
4. Backend engineers primarily work with the HTTP application layer.
Key takeaway: HTTP is the communication protocol that allows clients and servers to exchange information.

# MESSGAES

![alt text](image-2.png)

PUT /api/users/12345 HTTP/1.1 => req method / resource url requesting from the server / http version 

Host: example.com // front end domians

----> ALL ARE HEADERS

//  aafter nlank line req body

**SAME RESPONSE**

### HTTP Headers

1. What Are HTTP Headers?
- HTTP headers are key-value pairs that carry additional information (metadata) about an HTTP request or response.

2. Why Do We Need Headers?
Why not put everything in the URL or request body?

Think of sending a parcel:
- The package contains the actual items.
- The outside contains the recipient's address, phone number and PIN code.
The delivery company doesn't need to open the package to find out where it should go.

> Similarly, HTTP headers carry metadata separately from the actual request body.

**Key idea**: Headers allow clients, servers and intermediaries to understand how to handle a request or response without inspecting its body.

3. What Are HTTP Headers Used For?
Some common uses include:
- Authentication: Identify and authorize users using tokens.
- Content-Type: Specify the format of the request or response body.
- Accept: Specify which response formats the client can accept.
- Caching: Control how responses are cached.
- Cookies: Send and receive cookie information.
- Security: Communicate security-related policies.

### Types of HTTP Headers

1. Request Headers
Sent by the client to the server to provide information about the request.

Examples:
- User-Agent: Identifies the client making the request (browser, Postman, etc.).
- Authorization: Carries authentication credentials, such as a bearer token.
- Accept: Specifies the response content formats the client can accept, such as JSON or HTML.
```Purpose: Helps the server understand the client's environment, preferences and capabilities.```

2. General Headers
Provide information about the HTTP message itself and can apply to both requests and responses.

Examples:
- Date: Indicates when the message was generated.
- Cache-Control: Defines caching behaviour, such as no-cache or max-age.
- Connection: Controls connection behaviour in HTTP/1.x, such as keep-alive or close.
```Purpose: Provides metadata about communication between the client and server.```

3. Representation Headers
Describe the representation of the resource being transferred.

Examples:
- Content-Type: Specifies the media type, such as application/json.
- Content-Length: Specifies the size of the message body in bytes.
- Content-Encoding: Specifies compression, such as gzip.
- ETag: Provides an identifier for a particular representation, useful for caching and conditional requests.
```Purpose: Helps the receiver understand how to interpret the transferred content.```

4. Security Headers
Control browser behaviour and help protect applications against different security attacks.

Examples:
- Strict-Transport-Security (HSTS): Instructs browsers to communicate with the website using HTTPS.
- Content-Security-Policy (CSP): Restricts which sources can load scripts, styles and other resources.
- X-Frame-Options: Controls whether a page can be embedded inside an iframe.
- X-Content-Type-Options: Prevents browsers from MIME-sniffing when set to nosniff.
- Secure Cookie Flag: Ensures cookies are sent only over secure HTTPS connections.
```Purpose: Protects users and applications by enforcing browser security policies.```

# 2 ideas we are talking about headers

1. EXTENSIBILTY

Http is highly extinsible ; can be easily manipulated without hurting the underlying protocol => can be alterned or make adaptable for various responses such as security enhancments , can make custom headers and servers diffrent versions of content

2. REMOTE CONTROL

They allow the client to send preferences to the server, influencing server responds. Clients can request specific formats using Accept header, and the server can respond with the appropriate format. If the client says, I want HTML, then the server sends HTML. And if the client says they want JSON, then the server sends a JSON format. Then caching and expiration control. The server can use headers like Cache-Control or Expires to control how long resources should be cached by the client. Then authentication. The client can authenticate itself to the server through Authorization header, influencing access control decisions. So these provide more capabilities on top of our messages, which are very useful in a lot of instances. 

### HTTP METHODS 

- they exist to explain diffrent kind of actions :- they define the intent  of action

1. GET – Retrieve Data
- Used to fetch data from the server.
- Should not modify server data.

2. POST – Create Data
- Used to create a new resource or trigger an operation on the server.
- Usually contains a request body with the data being submitted.

3. PATCH – Partially Update Data
- Used to modify specific fields of an existing resource.
- Sends only the fields that need updating.

4. PUT – Replace Data
- Used to completely replace the current representation of a resource.
- Typically sends the complete updated representation in the request body.
- Unlike PATCH, it is intended for replacement rather than partial modification.

> Rule of thumb: Use PATCH for partial updates and PUT when you intend to replace the resource representation.

5. DELETE – Remove Data
- Used to delete a resource from the server.

````bash
HTTP methods have defined meanings:
- GET: Safe and idempotent.
- POST: Generally neither safe nor idempotent.
- PATCH: Not necessarily idempotent.
- PUT: Idempotent.
- DELETE: Idempotent.
Idempotency: Performing the same request multiple times produces the same intended final server state as performing it once.
For example, deleting the same user twice should leave the user deleted, even if the second request returns a different status code.
Key takeaway: HTTP methods aren't just names. They communicate the intended action and expected behaviour of a request.
````

### Idempotent vs Non-Idempotent HTTP Methods
>Idempotency means that performing the same request multiple times has the same intended effect on the server's state as performing it once.

1. Idempotent Methods
These methods can be called multiple times without changing the final server state after the first successful execution.

**GET** – Retrieve Data
- Fetching the same resource multiple times doesn't modify server data.
**PUT** – Replace Data
- Completely replaces a resource with the supplied representation.
**DELETE** – Delete Data
- Deletes a resource.

2. Non-Idempotent Methods
**POST** – Create Data

Example:
- First POST request creates a new note.
- Second identical POST request creates another note.
- Now we have two notes instead of one.

```Therefore, repeating the same POST request can produce additional changes to server state.```

Important Distinction
Idempotency is about the final server state, not identical responses.

For example, deleting a user:
- First DELETE might return 200 OK.
- Second DELETE might return 404 Not Found.
The responses differ, but the final server state remains the same: the user doesn't exist.

> Backend engineering takeaway: Idempotency becomes especially important when handling retries, network failures, payment operations and distributed systems.

### OPTIONS Method & CORS

1. OPTIONS Method
- An HTTP method used to discover the communication options supported by a server.
- Commonly used by browsers during CORS preflight requests.
- Helps determine which methods and headers the server allows for a cross-origin request.

2. Same-Origin Policy (SOP)
- A browser security rule that restricts web pages from accessing resources from a different origin.
- An origin is defined by scheme + hostname + port.

````bash
Example:
- Frontend: https://example.com
- Backend: https://api.example.com
These are different origins because their hostnames differ.
````

3. CORS (Cross-Origin Resource Sharing)
- A browser-enforced security mechanism that allows servers to specify which origins can access their resources.
- It provides controlled exceptions to the Same-Origin Policy.

4. CORS Preflight Request
For certain cross-origin requests, the browser first sends an OPTIONS request to check whether the actual request is permitted.

**Example:**

```bash
OPTIONS /users HTTP/1.1
Origin: https://example.com
Access-Control-Request-Method: DELETE
Access-Control-Request-Headers: Authorization

The server might respond:
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://example.com
Access-Control-Allow-Methods: GET, POST, DELETE
Access-Control-Allow-Headers: Authorization
```

>If the response permits the requested operation, the browser can send the actual request.

Important: Not every cross-origin request triggers a preflight. Simple requests can be sent without one, although the browser still checks the CORS response headers before allowing JavaScript to access the response.

`````Remember: CORS is enforced by browsers. It does not prevent backend servers from communicating directly with other backend servers.`````

### CORS: Simple Request Flow -> ![alt text](image-4.png)

CORS allows a server to specify which origins can access its resources and under what conditions.

*There are two main CORS flows:*

1. Simple Request
Imagine:
- Frontend: https://example.com
- Backend: https://api.example.com
The frontend sends a GET request to the backend.

> Step-by-step flow:
1. Client sends request: The browser automatically adds an Origin header to identify where the request came from.

```bash
   GET /api/products/123 HTTP/1.1
   Host: api.example.com
   Origin: https://example.com
   Accept: application/json
```
2. Server receives request: The server determines whether the requesting origin is permitted by its CORS policy.

3. Server sends response: If the origin is allowed, the server includes the Access-Control-Allow-Origin header.

```bash
   HTTP/1.1 200 OK
   Content-Type: application/json
   Access-Control-Allow-Origin: https://example.com
```   
4. Browser checks response: The browser compares the response's CORS headers with the requesting origin.

5. JavaScript receives response: If the CORS check passes, the browser allows frontend JavaScript to access the response.

*What if the Origin Is Not Allowed?*

Suppose the server doesn't include the required Access-Control-Allow-Origin header.
- The browser receives the response.
- It checks the CORS headers.
- It finds that the required permission is missing.
- It blocks frontend JavaScript from accessing the response.
- A CORS error appears in the browser console.

>Important: The request may still reach the server and be processed. CORS primarily controls whether browser JavaScript can access the response; it doesn't necessarily prevent the request from being sent.

3. What Does Access-Control-Allow-Origin Mean?

Two common examples:

Header value	         |     Meaning
https://example.com	     |     Allows this specific origin

*	Allows any origin, subject to CORS restrictions

# Simple CORS request flow:

Frontend → Request with Origin header → Backend → Response with CORS headers → Browser checks → JavaScript gets response (or CORS error)

Remember: The browser automatically adds the Origin header. The server provides CORS permissions through response headers, and the browser enforces them.

**Small technical detail: A request isn't automatically simple just because it uses GET, POST, or HEAD. It must also satisfy specific restrictions on its headers and content type.**

