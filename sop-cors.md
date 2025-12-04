# SOP (Same-Origin Policy) and CORS (Cross-Origin Resource Sharing)

- SOP: Restricts web pages from making requests to different origins.
- CORS: Allows controlled access between origins.


## Points:

- SOP: Restricts scripts from accessing resources from a different origin (protocol + domain + port must match).
- CORS: Mechanism to bypass SOP via HTTP headers (Access-Control-Allow-Origin).
- Key Headers:
  - Request: Origin (browser auto-adds).
  - Response: Access-Control-Allow-Origin: * (or specific domain).
- Preflight: Browser sends OPTIONS request for non-simple requests (e.g., PUT, custom headers).
