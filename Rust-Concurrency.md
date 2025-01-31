Handling concurrent programming safely and efficiently is another of Rust’s major goals. By leveraging ownership and type checking, many concurrency errors are compile-time errors in Rust rather than runtime errors.

Rust offers a variety of tools for modeling problems in whatever way is appropriate for your situation and requirements.

* How to create [threads](https://github.com/rFronteddu/general_wiki/wiki/Rust-Threads) to run multiple pieces of code at the same time
* [Message-passing](https://github.com/rFronteddu/general_wiki/wiki/Rust-Message-Passing) concurrency, where channels send messages between threads
* Shared-state concurrency, where multiple threads have access to some piece of data using [mutex](https://github.com/rFronteddu/general_wiki/wiki/Rust-Shared-State)
* The [Sync and Send traits](https://github.com/rFronteddu/general_wiki/wiki/Rust-Sync-and-Send-Traits), which extend Rust’s concurrency guarantees to user-defined types as well as types provided by the standard library