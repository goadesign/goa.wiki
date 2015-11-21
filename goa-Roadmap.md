This document lists the items of the goa Roadmap. The intent is to provide inspiration for contributions, this is by no mean an exhaustive list.

## Documentation

A great way to start contributing would be to add to the existing documentation. There are currently three sources for documentation: the source code / [GoDoc](https://godoc.org/github.com/raphael/goa), the [website](http://goa.design) and the [goagen markdown document](https://github.com/raphael/goa/blob/master/goagen.md). The latter should be replaced with pages on the website.

The source for the website lives in the [gh-pages branch](https://github.com/raphael/goa/tree/gh-pages) of the goa repo. The best way to contribute is to send PRs to that repo.

## Generation Targets

There are a couple of other artifacts that `goagen` should be able to generate natively:

* Client tool which exposes command line parameters that are specific to the service API.
* Client Go package which makes it possible to call the service API using data structures that are specific to it. The tool would probably be implemented on top.
* Service integration tests which call each API actions using randomly generated values with the proper data types.

On top of these built-in targets other code generation targets can be written by leveraging the [`goagen gen` command](https://godoc.org/github.com/raphael/goa/goagen/gen_gen). There should be a central repository for 3rd party generators.

## Integrations

* NewRelic: add NewRelic middleware (see [gorelic](https://github.com/yvasiyarov/gorelic))
* Errbit: add errbit middleware which forwards panics to errbit (and maybe exposes functions to send custom errbit reports)

## Misc. Enhancements

* Configuration: goa currently does nothing to help with configuring the service. Should it stay that way or should there be some built-in functionality to help with that? (a la [beego](https://github.com/astaxie/beego/tree/master/config))
* Add examples to generated swagger. The examples would contain random data but the same random data for a given design each time the swagger is generated.
* Versioning: add API versioning support to the DSL and runtime.
* Encoding handlers (produces, consumes): make it possible to consume and potentially produce different encodings (only JSON is supported at this time). This could be done in the DSL using the `consumes` and `produces` fields defined by swagger.
* Parameterize traits: make it possible for traits to accept parameters.
* Add swagger-like CollectionFormat
* Add swagger-like support for security definitions
* Add swagger-like support for deprecated
