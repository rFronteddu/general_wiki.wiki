## Managing Code
Managing Code in Rust: Summary
Rust's module system helps organize and manage code, determining scope, privacy, and naming conventions. The main elements include packages, crates, modules, and paths:

* package > crate > module

### Packages
* Bundles one or more crates with functionality.
* Contains a Cargo.toml file to manage builds.
* Created using cargo new <project-name>.

### Crates
* Smallest unit compiled by Rust, producing a library or executable.
* Binary crates:
  * Have a main function and compile to executables (e.g., command-line tools).
* Library crates:
  * Define reusable functionality and don’t include a main function.
* Crates can include modules and submodules.

### Modules
* Organize code hierarchically within crates.
* Defined with the mod keyword, e.g., mod garden.
* Can contain items like structs, enums, traits, functions, and constants.
* Control privacy:
  * Default is private (internal use only).
  * Use pub to make modules or items public.
* Declared inline, in files (e.g., src/garden.rs), or nested under directories.

### Paths
* Used to access module contents:
  * Absolute paths start from the crate root, e.g., crate::module::item.
  * Relative paths start from the current module, using self, super, or an identifier.
* Privacy restricts item access based on location in the module tree.

### Key Module Features
* Declaring Submodules: Modules can have submodules declared inline or in separate files.
* use Keyword: Creates shortcuts to reduce repetition for long paths. Supports aliases with as.
* Re-exporting: Combine pub with use to make imported items accessible to external code.
* Glob Imports: Use * to bring all public items into scope.

### Packages with Both Binary and Library Crates
* Use src/main.rs for the binary crate and src/lib.rs for the library crate.
* Best practice: keep minimal code in the binary crate, delegating functionality to the library crate to enable reuse.

### File Organization
* Modules don’t compile individually; only crates are compiled.
* Rust expects files and directories to mirror the module tree.
* mod declarations are not like "includes" in other languages; they define the structure for the compiler to follow.