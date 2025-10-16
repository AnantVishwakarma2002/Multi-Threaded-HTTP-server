# Multi-Threaded HTTP Server in C

This project is a simple **multi-threaded HTTP server** written in C that supports a subset of the HTTP 1.0 specification. It can handle multiple simultaneous client requests, serving static HTML and JPEG files while providing proper error handling for unsupported requests.

## Features
- Handles multiple clients simultaneously using POSIX threads.
- Limits concurrent requests to 10 to prevent server overload.
- Supports GET requests for HTML and JPEG files.
- Returns appropriate HTTP responses:
  - `200 OK` for successful requests
  - `400 Bad Request` for malformed requests or unsupported file types
  - `404 Not Found` for non-existent files
- Discards automatic requests for `favicon.ico`.
- Semaphore-based concurrency control for thread safety.

## Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/AnantVishwakarma2002/Multi-Threaded-HTTP-server.git
   cd Multi-Threaded-HTTP-server
   ```
2. Compile the server:
   ```bash
   gcc -pthread -o http_server server.c
   ```
3. Run the server:
   ```bash
   ./http_server
   ```
4. Open a web browser and visit:
   ```bash
   http://localhost:8888/index.html
   ```
   
   
