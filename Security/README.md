# Security

## In practice

A storefront that uses session cookies can require a CSRF token when a customer changes their delivery address. The server validates the submitted token before applying the change, so an authenticated session cookie by itself cannot authorize the request. [CSRF demo](csrf-demo/README.md)

## Content of this section

- **csrf-demo**
