Cppship use [conan2](https://conan.io/center/) as package manager. Currently, cppship won't maintain its own package registry to avoid further diverge c++ package manager community. It's highly recommended to contribute your packages to conan to be reusable.

## Adding a dependency
If your `cppship.toml` doesn't already have a `[dependencies]` section, add that, then list the package name and version that you would like to use. This example adds a dependency of the `fmt` package:

```toml
[dependencies]
fmt = "9.1.0"
```

## Dev dependencies
You can add dependencies only for tests/examples/benches via `[dev-dependencies]`

```toml
[dev-dependencies]
catch2 = "3.3.2"
```

## Implicit dev-dependencies
There are some implicit dev-dependencies you can directly use in tests/examples/benches:

* gtest/cci.20210126: for unittests
* benchmark/1.7.1: for benchmarks

