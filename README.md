# immich-go-sdk

Auto-generated Go SDK for the [Immich](https://immich.app) API.

[![Go Reference](https://pkg.go.dev/badge/harrisonhjones.com/immich-go-sdk/v4.svg)](https://pkg.go.dev/harrisonhjones.com/immich-go-sdk/v4)

Generated using
[openapi-generator](https://openapi-generator.tech/docs/generators/go/) against
the
[Immich OpenAPI spec](https://github.com/immich-app/immich/blob/main/open-api/immich-openapi-specs.json).

## Status

| File                   | Value                                    |
| ---------------------- | ---------------------------------------- |
| Tracked Immich version | See [`.immich-version`](.immich-version) |
| Spec SHA-256           | See [`.spec-hash`](.spec-hash)           |

The SDK is regenerated automatically every day via GitHub Actions. A new commit
and tag are pushed only when the upstream spec or release version changes.

## Install

```sh
go get harrisonhjones.com/immich-go-sdk/v4@latest
```

The module path's major version follows Immich's major version (Go's
[semantic import versioning](https://go.dev/ref/mod#major-version-suffixes)).
This SDK tracks Immich v4, so the path ends in `/v4`. When Immich releases a new
major version, the SDK moves to the matching path (for example `/v5`) and you
need to update your imports. Immich majors 0 and 1 use the path with no suffix.

Tags look like `v4.0.1-r.1.<spec sha256>`: the Immich release, then a revision
counter (`r.N`) that increases each time the SDK is regenerated for that
release, then the hash of the Immich spec used.

## Usage

```go
import immich "harrisonhjones.com/immich-go-sdk/v4/sdk"
```

A working example can be found in
[immich-go-sdk-example](https://github.com/harrisonhjones/immich-go-sdk-example).

The generated code lives in the `sdk/` directory. Refer to the
[openapi-generator Go client docs](https://openapi-generator.tech/docs/generators/go/)
for configuration and usage patterns.
