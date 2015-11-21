# JWT based Authentication - [jwt.io](http://jwt.io)

This document describes a proposal for adding JWT support to goa. There are two parts involved in adding support to JWT:

1. There needs to be a way for user code to easily generate JWT tokens given a payload and a secret.
2. A new middleware should parse and verify JWT tokens included in the incoming request headers.

The middleware should allow specifying the name of the header used to transmit tokens, the default could be using the OAuth `Authorization` header (prefixing the token with `Bearer `). Should it also allow using cookies?

As this introduces a dependency on another package (`jwt-go` probably) and requires a function as well as a middleware it might make sense to create a separate package for it. This package would live under the `goa` package (how about `jwt` for originality?) and would expose a factory function taking static information (e.g. secret) and returning a JWT middleware object. This object would expose two functions, one to create tokens and one that returns a goa middleware. An open question is whether to expose the underlying JWT package objects directly (e.g. `jwt.Token`) or whether to create a facade on top allowing goa to switch implementation in the future (might be overkill - not sure).