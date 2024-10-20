* What is the fetch() API, and how does it differ from older methods like XMLHttpRequest?

* What does fetch() return when it's called, and why is it promise-based?
* What HTTP methods (like GET, POST, etc.) can you use with fetch(), and how do you specify them?
* How do you handle errors with fetch() since it only rejects promises on network errors and not on HTTP errors like 404 or 500?
* What does the Response object represent, and what are its key methods like json(), text(), and blob() used for?

* How can you pass additional options such as headers, body content, and method types to fetch() requests?
* How do you make a POST request using fetch(), and how do you send JSON data in the body of the request?
* How do you set custom headers like Authorization or Content-Type in a fetch() request?
* What is the mode option in fetch() (e.g., cors, no-cors, same-origin), and when would you use it?
* What is the difference between fetch() requests with credentials: 'same-origin' vs. credentials: 'include'?

* How do you check whether a fetch() request was successful, and why might you still need to handle errors even when the promise resolves?
* How do you convert the Response object into different formats (e.g., JSON, text, Blob, or ArrayBuffer)?
* What is the difference between calling response.json() and response.text()?
* How can you handle large binary data (like images or files) using fetch() and the blob() method?
* How would you handle a response that takes a long time, such as with streaming data or a file download?


* How can you set a timeout for a fetch() request since fetch() does not natively support timeouts?
* What is the purpose of the AbortController and how do you use it to cancel a fetch() request?
* How does fetch() work with asynchronous operations, and how can you handle multiple requests at the same time (e.g., using Promise.all())?
* How would you deal with a paginated API using fetch(), where you need to retrieve data from multiple pages?
* What security concerns should you be aware of when using fetch() (e.g., CORS, CSRF, and security headers like SameSite)?

* How can you upload files (e.g., using FormData) in a fetch() request, and what are the common issues that can arise?
* What is the cache option in fetch(), and how can you control how resources are cached in your application?
* How can you implement retries for a failed fetch() request (for example, retrying on network issues or HTTP 500 errors)?
* How do you handle cross-origin requests with fetch() and ensure that the server supports CORS?
* How would you deal with authorization tokens in fetch(), such as handling JWTs (JSON Web Tokens) in the request headers?