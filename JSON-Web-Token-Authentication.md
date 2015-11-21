# JWT based Authentication - [jwt.io](http://jwt.io)

This document describes a proposal for adding JWT support to goa. There are two parts involved in adding support to JWT:

1. There needs to be a way for user code to easily generate JWT tokens given a payload and a secret.
2. A new middleware parses and verifies JWT tokens included in incoming request headers. Once verified the tokens payload is made available to controllers via the context object.

The middleware allows specifying the name of the header used to transmit tokens, the default could be the OAuth `Authorization` header (prefixing the token with `Bearer `). TBD: Should it also allow using cookies?

## `jwt` Package

As this introduces a dependency on another package (`jwt-go` probably) and requires a function as well as a middleware it might make sense to create a separate package for it. This package lives under the `goa` package (how about `jwt` for originality?). It exposes a factory function which accepts static information (e.g. secret) as well as a error handler and returns a JWT manager (ugh, need a better name) object.

The manager exposes two functions, one to create tokens and one that returns a goa middleware. An open question is whether to expose the underlying JWT package objects directly (i.e. `jwt.Token`) or whether to create a facade on top allowing goa to switch implementation in the future (might be overkill - not sure).

The middleware populates the request context with the deserialized token payload on success and calls back the error handler in case of failure (should there be a default handler that returns e.g. 401? should the error handler be optional so actions can handle the abscence of token themselves?).