This document will explain cppship's configuration system. Actually, things are not fully designed, and are mostly copied from [Rust Cargo](https://doc.rust-lang.org/cargo/reference/config.html).

# Profile
You can use `[profile]` to configure options for all profile, you can use `[profile.debug]` or `[profile.release]` to configure in debug or release mode. `[profile]` and `[profile.debug]` will be merged in order.

## Options
+ cxxflags: a list
+ linkflags: a list
+ definitions: a list, macro definitions, eg. `["NDEBUG"]`
+ asan: true or false, enable address sanitizer or not, default is false, cannot be combined with tsan
+ tsan: true or false, enable thread sanitizer or not, default is false, cannot be combined with asan or leak
+ ubsan: true or false, enable undefined sanitizer or not, default is false
+ leak: true or false, enable leak sanitizer or not, default is false, cannot be combined with tsan

## Default values
+ `[profile.debug]`
    + cxxflags: ["-g"]
+ `[profile.release]`
    + cxxflags: ["-O3"]
    + definitions: ["NDEBUG"]

## Special defaults
+ ubsan: if you don't specify it, profile.debug will set it to true. if it is specified in any configuration(including conditional configuration, defaults will not be generated)

# Conditional configuration
After making cppship workable in Windows MSVC, I realized that conditional configuration is unavoidable in C++. Now conditional. configuration is accomplished via the following:

```toml
# target.<cfg>.profile
[target.'cfg(not(compiler = "msvc"))'.profile]
cxxflags = ["-Wall", "-Wextra", "-Werror", "-Wno-unused-parameter", "-Wno-missing-field-initializers"]

[target.'cfg(compiler = "msvc")'.profile]
cxxflags = ["/Zc:__cplusplus", "/Zc:preprocessor", "/MP"]
```

## cfg grammar
Note: currently nested predicate is not supported.

> **<sup>Syntax</sup>**\
> _ConfigurationPredicate_ :\
> &nbsp;&nbsp; &nbsp;&nbsp; _ConfigurationOption_\
> &nbsp;&nbsp; | _ConfigurationAll_\
> &nbsp;&nbsp; | _ConfigurationAny_\
> &nbsp;&nbsp; | _ConfigurationNot_
>
> _ConfigurationOption_ :\
> &nbsp;&nbsp; [IDENTIFIER]&nbsp;(`=` ([STRING_LITERAL] | [RAW_STRING_LITERAL]))<sup>?</sup>
>
> _ConfigurationAll_\
> &nbsp;&nbsp; `all` `(` _ConfigurationPredicateList_<sup>?</sup> `)`
>
> _ConfigurationAny_\
> &nbsp;&nbsp; `any` `(` _ConfigurationPredicateList_<sup>?</sup> `)`
>
> _ConfigurationNot_\
> &nbsp;&nbsp; `not` `(` _ConfigurationPredicate_ `)`
>
> _ConfigurationPredicateList_\
> &nbsp;&nbsp; _ConfigurationPredicate_ (`,` _ConfigurationPredicate_)<sup>\*</sup> `,`<sup>?</sup>

## Configuration options
+ os:
    + windows
    + macos
    + linux
+ compiler:
    + gcc
    + msvc
    + clang
    + apple_clang
