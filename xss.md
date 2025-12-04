
# XSS (Cross-Site Scripting)

- Attack: Injects malicious scripts into web pages `(e.g., via <script> or user input)`.

Types:

- Stored XSS: Malicious script saved in DB (e.g., comments).
- Reflected XSS: Script in URL parameters.
- DOM XSS: Client-side script manipulation.

Prevention:

- Escape Output: Use textContent (not innerHTML).
- Sanitize Input: Libraries like DOMPurify.
- CSP (Content Security Policy): Restricts script sources.
- HttpOnly Cookies: Prevents JS access to sensitive cookies.
