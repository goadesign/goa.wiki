> **NOTE**: This document describes work in progress in the `versioning_support` branch. This does not work yet!

TBD:
- [ ] Make it possible to version user types / media types
- [ ] Handle versions in the client generator
- [ ] Handle versions in the JSON schema generator
- [ ] Handle versions in the JavaScript generator

# Versioning APIs in goa

A single goa service can serve multiple versions of an API. Each version defines global properties (API name, title, description etc.) and resources it exposes. The controllers corresponding to the versioned resources are generated in different packages. This makes it possible to keep consistent resource names while providing multiple implementations for their actions.

Note that versioning an API is entirely optional and that it can be done "after the fact" once the need for v2 comes up. It is however good practice to version APIs from the get go so that clients always have to specify the version they target explicitly.

## Design

The `Version` DSL function allows declaring an API version. Its syntax is identical to the `API` function with the exception that the string passed as first argument is the version number - not the API name. Here is an example of a version definition:
```go
Version("2.0", func() {
	Title("This is the winecellar API 2.0") // Version title used in documentation
	Description("description")              // Version description used in documentation
	TermsOfService("terms")                 // Each version can define its own terms
	Contact(func() {                        // and contact information
		Name("contact name")
		Email("contact email")
		URL("contact URL")
	})
	License(func() {                        // Different versions may use different licenses
		Name("license name")
		URL("license URL")
	})
 	Docs(func() {                           // Version documentation
		Description("doc description")
		URL("doc URL")
	})
	Host("goa.design")                      // Version hostname
	Scheme("http")                          // Supported HTTP methods
	BasePath("/base/:param")                // Common base path to all API actions for this version
	BaseParams(func() {                     // Common parameters to all API actions for this version
		Param("param")
	})
	ResponseTemplate("static", func() {     // Response template for use by actions
		Description("description")
		Status(404)
		MediaType("application/json")
	})
	Trait("Authenticated", func() {         // Traits define DSL that can be run anywhere
		Headers(func() {
			Header("header")
			Required("header")
		})
	})
```
Note that only the fields that differ from those defined in the `API` DSL need to be declared. So if for example the scheme used to access the API is the same across all version it is sufficient to only define it in the `API` DSL.

Once the API versions are defined each resource definition may specify one or more versions that support it using the `APIVersion` function:
```go
Resource("bottle", func() {
	Description("A wine bottle") 
	DefaultMedia(BottleMedia)    
	BasePath("/bottles")         
	APIVersion("1.0") // API version exposing this resource, can appear more than once.
        // ...
})
```

## Runtime

`goagen app` generates one package under the target package (`app` by default) for each version. So if for example an API defines both a "1.0" and "2.0" versions and the default `app` package is used the generated file layout looks like this:
```
├── app
│   ├── media_types.go
│   ├── user_types.go
│   ├── 1.0
│   │   ├── contexts.go
│   │   ├── controllers.go
│   │   └── hrefs.go
│   └── 2.0
│       ├── contexts.go
│       ├── controllers.go
│       └── hrefs.go
```
It is possible to mix unversioned and versioned resources. An unversion resource is a resource whose definition does not use `APIVersion`. In this case the corresponding files (`contexts.go`, `controllers.go` and `hrefs.go`) get generated directly under the target package:
```
├── app
│   │── contexts.go
│   │── controllers.go
│   │── hrefs.go
│   ├── media_types.go
│   ├── user_types.go
│   ├── 1.0
.   ...
```
The generated code takes advantage of the goa [ServeMux](https://godoc.org/github.com/raphael/goa#ServeMux) HTTP request mux and its ability to mount different muxes for different versions, the code for mounting a versioned controller looks something like:
```go
	mux := service.ServeMux().Version("1.0")
	if mux == nil {
		panic("no mux for version 1.0")
	}
        // ...
	mux.Handle("POST", "/cellar/accounts", ctrl.HandleFunc("Create", h))
```
The default implementation of the goa mux uses an instance of [httprouter](https://github.com/julienschimdt/httprouter).Router for each version. It uses a [SelectVersionFunc](https://godoc.org/github.com/raphael/goa#SelectVersionFunc) for computing the API version targeted by each request. The default implementation looks for the version as path prefix. Custom implementations of the function can be provided to the [SelectVersion](https://godoc.org/github.com/raphael/goa#SelectVersion) to use different strategies. The goa package includes several `SelectVersionFunc` factories that make it possible to look for the version in the request path, headers or querystring. Multiple `SelectVersionFunc` can also be combined using the `CombineSelectVersionFunc` function so for example:
```go
       service.SelectVersion(goa.CombineSelectVersionFunc(
              goa.HeaderSelectVersionFunc("X-API-Version"),
              goa.QuerySelectVersionFunc("api_version"))
       )
```
looks for the version in the `X-API-Version` header and - if not found - in the `api_version` querystring.

## Other Generators

Other generators take advantage of the versioning information as well. For example the Swagger generator sets the correct version for each operation.