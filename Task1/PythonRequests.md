Python's requests library is a widely used standard tool for interacting with web services

## Core Operations and Response Handling

1. Installation: pip install requests

2. Making Requests: requests.get(url) -> This function retrieves data from a specified URL.
3. Status Codes: response = requests.get(url) -> response.status_code gives 200 for success, 404 for not found Exceptions. response can also be used as a boolean expression where it returns True for status codes < 400 and falso otherwise. Also response.raise_for_status() automatically raises an HTTPError for failure codes 400–600.
* Status code 204 -> No Content and 304 ->Not Modified

4. Payload Extraction: Response bodies can be accessed in three primary ways:
> .content: Returns raw bytes.
> .text: Returns a string in UTF-8 (Unicode Transformation Format). It can be converted into json using json.loads()
> .json(): Deserializes JSON payloads directly into Python dictionaries.
* By default, requests.encoding will try to guess the encoding scheme based on the response headers. Also it can be set explicitly by using response.encoding = "utf-8"

* Headers: response.headers returns a dictionary-like object, allowing you to access header values by key.

* Aside from GET, other popular HTTP methods include POST, PUT, DELETE, HEAD, PATCH, and OPTIONS. For each of these HTTP methods, Requests provides a function with a similar signature to get().

* HTTP methods like POST, PUT and PATCH pass their data through the message body rather than through parameters in the query string. With requests, you pass this payload to the corresponding function’s data parameter.

## Custom Request Headers

* Custom parameters: By passing a dictionary of parameters to the params argument we can modify the results that we get back from the search API.
* Custom Headers: Pass a dictionary to the headers parameter to specify acceptable media types. E.g. {"Accept": "application/json"}
* Message Bodies: For methods like POST, PUT, PATCH, data is passed in the body of the request:
    * Use the data={"key": "value"} parameter to data as a dictionary or list of tuples. Use data={"key": "value"} to send JSON data.
    * Use the json={"key": "value"} parameter to send JSON data

## Inspecting the prepared Request Object
We can view the PreparedRequest object by accessing .request on the response object. Request preparation includes things like validating headers and serializing JSON content. response.request.headers["Content-Type"] gives the headers of the json payload. .url and .body returns the url and body attributes of the request object.

## Authentication and Security

Protected APIs require proper authentication.

* HTTPBasicAuth: Pass a (username, password) tuple directly to the auth parameter of the requests object
* Custom Authentication: For token-based auth like Github API Bearer tokens insted of auth=("", token), implement a __call__ method to inject the token into the Authorization header of requests using request.headers["Authorization"] = f"Bearer {self.token}"
* Other HTTP Authentication methods:-
1. HTTPDigestAuth: The actual password is never passed to the server. When the client attempts to access a protected resource the server denies access by returning a 401 Unauthorized status code along with a nonce (a randomly generated number used once) and other parameters. The client hashes together the username, password, the server's nonce, the HTTP method (GET, POST), and the requested URI
2. HTTPProxyAuth: Proxy Authentication proves your identity to the middleman routing your traffic. Instead of using the standard Authorization header, it uses the Proxy-Authorization header. The proxy server takes this header, verifies the client's access, strips the header out, and then forwards the client's actual HTTP request to the target website.

## Secure server connections
> Use verify="/path/to/company-ca.pem": The .pem (Privacy-Enhanced Mail) file must contain the public key of the Certificate Authority that signed the server's certificate, else verify=False can also be used but is poses significant security risks.

*  Transport Layer Security (TLS) is the more effecient, secure and modern alternative to Secure Sockets Layer (SSL).

## Performance Optimization

* Timeouts: By default, requests wait indefinitely.By passing a value to timeout (e.g. timeout=3) we are specifying the request object to wait for that many seconds for receiving the data from the server. When we pass a tuple to timeout we pass (Connect timeout, Read timeout). Connect timeout is the no. of seconds request object will wait for connection establishment to server and Read timeout is the no. of seconds request object will wait for receiving data from the server after connection has been established. The request object will raise connectTimeout or readTimeout Exception for the respective timeout if either of them goes beyond the specified limit.
* Session Objects: Session maintains a connection pool, reusing connections on the pool if repeated requests to the same host are made instead of creating a new one.
* Retries: We set up the session so that it’ll retry a maximum no. of times if the request to the server doesn’t work as expected. The Retry object can be used to specify the exact status codes that must trigger a retry connection. The max_retries argument takes either an integer or a Retry object.
* When the HTTPAdapter is mounted to the session, then the session will stick to its configuration for each request.