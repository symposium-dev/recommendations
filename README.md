# Symposium plugin repo

"If you know, you know"

## Dependency matching

Use `cargo:toasty` in `depends-on` for a recommendation about the Rust crate.
A bare `toasty` also matches a package of the same name from another package manager.

CI warns about bare dependencies. To check locally, run
`cargo agents plugin validate . --require-qualified-dependencies`.
