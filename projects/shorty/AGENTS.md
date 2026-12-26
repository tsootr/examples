# Notes for AI assistants working on shorty

- Run `tsootr test` after every change, and `tsootr fmt` before finishing.
- Database changes go in a new file in `migrations/`; never edit an applied one.
- Code that reads or writes links goes through the `LinkStore` capability (`src/links/store.tsr`).
- The walkthrough of this project is chapter 20 of the Tsootr book: keep its excerpts in step with the code.
