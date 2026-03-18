# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**

A server is a program or computer that receives requests and sends back responses. First the client sends a request to the server. The request has a method (GET, POST, PATCH, DELETE), a URL (`/api/fellows`), headers which carry the data about the request like `Content-type`, and optionally a body which is data sent with the request, used for POST and PATCH requests. The server then receives the request from the client and processes it, creating a response to send back. A response comes with a status code which represents the result (200 for ok, 404 for not found), headers which carry data about the response just like request headers, and optionally a body which is data being sent back. The client would then receive that response and processes whatever data was sent and then the server ends communication with the client. An analogy to represent the request-response cycle could be a delivery service. The client would order something (sending a request), the delivery service would then take that order and prepare it (creating a response), and then send it back to the client which then ends the service.

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**

In Express, middleware is a function that runs before your route controllers, every request passes through it, regardless of which endpoint was hit. Unlike controllers, middleware isn't tied to a specific route. The `next()` call signals that the middleware is done and hands off to whatever comes next, whether that's another middleware or the actual controller for that route.  

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**

Using API keys in client-side is exposes it through public repos and browser dev tools. A backend server solves this with environment variables and the proxy pattern.

Store your key in a `.env` file and add it to `.gitignore` so it never gets pushed to your repo. Then `require('dotenv')` on your server, call `dotenv.config()` to load the file, and access your key using`process.env.VARIABLE_NAME`.

The proxy pattern handles the rest, your server fetches from the third-party API using that key, then exposes its own endpoints to the frontend. The frontend only ever talks to your server, it never touches the original API or sees the key.


## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**

1. First I would confirm the URL exactly matches the route,including the correct port, no typos, and a valid `:id` parameter. Even a small error like hitting port `3000` when the server runs on `3001` will result in a 404.

2. Second I would verify that the Express router actually has a `PATCH` handler defined for `/api/bookmarks/:id`.  If the route doesn't exist or uses a different HTTP method (like `PUT`), Express will fall through to a catch-all 404 handler.

3. Last I would check that the bookmarks router is mounted on the correct base path in the main `app.js` file. A mismatch like mounting it on `/api` instead would cause the full path to resolve incorrectly.