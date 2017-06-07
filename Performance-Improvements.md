## Reduce Memory Footprint

### Code Vectors to Reference

We should create a `CodeStore`, which returns the same reference and jump dest validity map for duplicate codes. This is being worked on in EASM.

### Data Vectors to Reference

This can be done by using linked-list-like Machine call stack. It is planned after initial release as there's no attack to be carried out using this.

## Miscellaneous

### Use `const fn` or lazy statics

Right now as we build on stable Rust, `const fn` is not available. Thus struct like `Gas` are constructed on the fly (the config file only store a `u64`). Performance can be improved if we utilize `lazy_static` or `const fn`, if the latter ever stabilize (https://github.com/rust-lang/rust/issues/24111).