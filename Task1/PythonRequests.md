Python's `requests` library is a widely used third-party package that abstracts low-level HTTP details behind a clear API. While not part of the standard Python library (which relies on `urllib.request`), it is the standard tool for interacting with web services and APIs.

## Core Operations and Response Handling

Install the library with `pip install requests`. Once imported, you can send requests using standard HTTP methods.

* **Making Requests:** The `requests.get(url)` function retrieves data from a specified URL. Other standard methods like `post()`, `put()`, `delete()`, `patch()`, and `head()` work the same way.
* **Status Codes:** The `Response` object contains a `.status_code` attribute (e.g., 200 for success, 404 for not found). You can use `.raise_for_status()` to automatically raise an `HTTPError` for failure codes (400–600).
* **Payload Extraction:** Response bodies can be accessed in three primary ways:
* `.content`: Returns raw bytes.
* `.text`: Returns a string decoded using UTF-8 (or an inferred encoding).
* `.json()`: Deserializes JSON payloads directly into Python dictionaries.


* **Headers:** Server response headers are stored in `.headers`, a case-insensitive dictionary for reading metadata like `Content-Type`.

## Request Customization and Data Transmission

The library includes parameters to control how data is sent to the server.

* **Query Strings:** Instead of manually formatting URLs, pass a dictionary of parameters to the `params` argument. The library handles the URL encoding automatically.
* **Custom Headers:** Pass a dictionary to the `headers` parameter to specify acceptable media types (e.g., `{"Accept": "application/json"}`) or custom client information.
* **Message Bodies:** For methods like POST or PUT, data is passed in the body of the request:
* Use the `data` parameter to send form-encoded data (as a dictionary or list of tuples).
* Use the `json` parameter to send JSON data. `requests` will automatically serialize the dictionary and apply the correct `Content-Type` header.



## Authentication and Security

Protected APIs require proper authentication.

* **Basic Authentication:** Pass a `(username, password)` tuple directly to the `auth` parameter, which `requests` sends via HTTP Basic Authentication.
* **Custom Authentication:** For token-based auth (like Bearer tokens), subclass `AuthBase` and implement a `__call__` method to inject the token into the `Authorization` header.
* **TLS/SSL Verification:** By default, `requests` verifies SSL/TLS certificates using `certifi`. Disabling this (`verify=False`) bypasses security checks and exposes the connection to man-in-the-middle attacks. Pass custom certificate paths to `verify` for internal environments.

## Performance Optimization

For production-grade applications, relying on default configurations can lead to hanging processes or resource exhaustion.

* **Timeouts:** By default, requests wait indefinitely. Always pass a value to the `timeout` parameter to enforce a strict deadline. This can be a single number or a `(connect, read)` tuple to set distinct limits for connection establishment and data reception.
* **Session Objects:** Using `requests.Session()` within a context manager persists settings (like authentication or headers) across multiple requests. Sessions also maintain a connection pool, reusing TCP connections to reduce latency on repeated requests to the same host.
* **Retries:** Network instability can cause intermittent failures. By configuring an `HTTPAdapter` with a `urllib3` `Retry` object, you can instruct a `Session` to automatically retry requests when encountering specific server-side errors (like 500, 502, 503, or 504).

Combining timeouts, persistent sessions, and retry logic keeps Python applications reliable under network load.