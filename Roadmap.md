## The Route to v1

Here is the list of items that should be implemented before the release of goa v1 (on top of fixing all known bugs).

### :white_medium_small_square: Pluggable Logger

It should be possible to plug an existing logger into goa. "Battery included" model.

### :white_medium_small_square: HTTP2 Support

See what it takes to support HTTP2 (or wait for Go 1.6?)

### :white_check_mark: Nullable Media Type Fields

As described in issue #127.

## Post v1 Items

### :white_check_mark: Support for Different Encodings

Make it possible to define supported encodings in the DSL and change generators accordingly.

### :white_medium_small_square: Support for Different Transports

See whether it's possible to plug `go-kit` transports for example? Heard multiple mentions of `gRPC` as being an interesting target.

###

## Documentation

A great way to start contributing would be to add to the existing documentation. There are two sources for documentation: the source code / [GoDoc](https://godoc.org/github.com/raphael/goa) and the [website](http://goa.design).

The source for the website lives in the [gh-pages branch](https://github.com/raphael/goa/tree/gh-pages) of the goa repo. The best way to contribute is to send PRs to that repo.

## Generation Targets

Service integration tests which call each API actions using randomly generated values with the proper data types.

On top of these built-in targets other code generation targets can be written by leveraging the [`goagen gen` command](https://godoc.org/github.com/raphael/goa/goagen/gen_gen). There should be a central repository for 3rd party generators.

## Integrations

* NewRelic: add NewRelic middleware (see [gorelic](https://github.com/yvasiyarov/gorelic))
* Errbit: add errbit middleware which forwards panics to errbit (and maybe exposes functions to send custom errbit reports)

## Misc. Enhancements

* Configuration: goa currently does nothing to help with configuring the service. Should it stay that way or should there be some built-in functionality to help with that? (a la [beego](https://github.com/astaxie/beego/tree/master/config))
* Add examples to generated swagger. The examples would contain random data but the same random data for a given design each time the swagger is generated.
* Encoding handlers (produces, consumes): make it possible to consume and potentially produce different encodings (only JSON is supported at this time). This could be done in the DSL using the `consumes` and `produces` fields defined by swagger.  (Issue #149)
* Parameterize traits: make it possible for traits to accept parameters.
* Add swagger-like CollectionFormat
* Add swagger-like support for security definitions (Issue #47)
* Add swagger-like support for deprecated
* Add support for file upload
* Add support for websockets
* Add support for server sent events (SSE)