## Reduce Memory Footprint

### Code Vectors to Reference

We should create a `CodeStore`, which returns the same reference and jump dest validity map for duplicate codes. This is being worked on in EASM.

### Data Vectors to Reference

This can be done by using linked-list-like Machine call stack. It is planned after initial release as there's no attack to be carried out using this.