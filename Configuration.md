This document will explain cppship's configuration system. Actually, things are not fully designed, and are mostly copied from [Rust Cargo](https://doc.rust-lang.org/cargo/reference/config.html).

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
+ arch:
    + arm
    + x86
    + x86_64
+ os:
    + windows
    + macos
    + linux
+ os_version
+ compiler:
    + gcc
    + msvc
    + clang
    + apple_clang
+ compiler_version
+ libcxx
    + libc++
    + libstdc++