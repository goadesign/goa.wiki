## The Route to v1

Here is the list of items that should be implemented before the release of goa v1 (on top of fixing all known bugs).

### Versioning Support

A single goa service should be able to serve multiple versions of the same API. It should also be possible to declare a version as being the "default" version if no version information is carried in the incoming request. This makes it possible to version APIs when the need comes up (the "default" version becomes the oldest supported version, clients must opt-in into the newer versions).

The work for supporting versioning is underway in the `versioning_support` branch. The current design is:

* Versions are described in the DSL using the `Version` function. This function accepts the same DSL as the `API` function making it possible to version the global API properties and responses. The Version DSL also makes it possible to declare a default version (optional).
* The (existing) `Version` function part of the resources DSL must refer to one of the versions defined via the top-level `Version` function.
* The goa package makes it possible to register version specific routers (e.g. `NewRouter(version string)`). The routers  expose the `NewController` method instead of the `Service` interface.
* The Service interface expose a new "SetVersionGetter" method that accepts an instance of an interface that exposes a single method (e.g. `GetVersion(req *http.Request) string`). This interface method produces a version string from a given request. The default implementation of the `VersionGetter` interface looks for the version in the `X-API-Version` header and `api_version` querystring value.
* The `gen_app` generator is updated to produce code that registers a router per version on startup. New code also invokes the service version getter upon receiving a request and dispatches the request to the appropriate router. This additional code is only generated if there are versions defined in the API DSL. 

### Pluggable Logger

It should be possible to plug an existing logger into goa. "Battery included" model.

### HTTP2 Support

See what it takes to support HTTP2 (or wait for Go 1.6?)

### Nullable Media Type Fields

As described in issue #127.

## Post v1 Items

### Support for Different Encodings

Make it possible to define supported encodings in the DSL and change generators accordingly.

### Support for Different Transports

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
* Versioning: add API versioning support to the DSL and runtime.
* Encoding handlers (produces, consumes): make it possible to consume and potentially produce different encodings (only JSON is supported at this time). This could be done in the DSL using the `consumes` and `produces` fields defined by swagger.
* Parameterize traits: make it possible for traits to accept parameters.
* Add swagger-like CollectionFormat
* Add swagger-like support for security definitions
* Add swagger-like support for deprecated
* Add support for file upload
* Add support for websockets
