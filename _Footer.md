* note: last boundary has to have -- appended
* cURL and the **Expect: 100-continue** header:
```
When sending a POST request with curl it sometimes automatically adds an Expect: 100-continue header. The following summarizes under which conditions curl/libcurl adds this header.

Background:
The Expect: 100-continue header is specified in HTTP 1.1 and allows the server to acknowledge or reject a POST/PUT request immediately after the headers are send but before the client starts sending potentially large amounts of actual data (body of the request). Thus, a conforming client must then wait for a HTTP/1.1 100 Continue before sending the data. This scheme is advantageous for larger POST/PUT requests since in the case of rejection the client and server don't waste their time with superfluous network communication.

Curl Logic:
Curl doesn't touch the 'Expect' header if it is explicitly set.

Otherwise, curl automatically sets it, if either

the request is a PUT, or
the request is a POST and the data size is larger than 1024 bytes
By default, curl waits up to 1 second for a reply to the 100-continue expectation. This timeout is configurable (e.g. via --expect100-timeout SECS).
```
* JMeter needs this header to be explicit!