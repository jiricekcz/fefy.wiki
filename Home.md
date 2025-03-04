The fefy CLI wiki.

Fefy provides a set of subprograms to work with fef files.- the high level subprogram code is in a dedicated function in the `tasks.rs` file. Structure of the user interface is described by `clap` structures in the `arguments.rs` file and its implementation (handling of arguments and calling the respective task) is in the `cli.rs` file.

## Parsing

Fefy parses a char stream into a token stream - parsing is implemented as an `Iterator<Item = Token>` in the `./parser/tokenizer.rs` file. Tokens are defined in the `./parser/token.rs` file. Some tokens are defined but not used - this is mostly to provide readable error messages for users and to prevent usage of operators in identifiers in a defined and extendable way.

After parsing to a tokens stream, unary operators are handled with the highest priority, then binary operators are converted into a suffix form using the Shunting Yard algorithm. Then a direct conversion to an AST (fef `ExprTree`) is done using reverse iteration.

## Evaluation

Fefy includes a simple binary 64-bit float evaluator. The evaluator it self is defined as a `Composer<f64>` from fef, reading the fef formula byte by byte. 

When evaluating a formula, user is prompted to provide values for variables with names specified in the formula metadata. Since the name is necessary for this processing, variables without name are not supported and will result in termination of the evaluation.