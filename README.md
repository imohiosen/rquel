# Rquel

A minimal, educational SQLite-like database engine written in Rust. Rquel is designed to help you understand how databases work from the ground up, including storage, indexing, transactions, and a basic SQL interface.

## Features (Planned)
- Single-file storage engine (page-based)
- B-Tree indexes for tables and secondary keys
- Write-Ahead Logging (WAL) for durability
- Simple SQL parser and AST (CREATE, INSERT, SELECT, UPDATE, DELETE)
- Query planner and execution engine
- REPL/CLI for interactive queries

## Project Structure
```
src/
  main.rs         # CLI entrypoint
  lib.rs          # Library root, module declarations
  storage/        # File/page system, record serialization
  index/          # B-Tree and cursor
  txn/            # Transactions, WAL, locks
  sql/            # SQL parser, AST, lexer
  planner/        # Query planning and optimization
  executor/       # Query execution engine
  repl/           # Command-line shell
```

## Build & Run
```sh
cargo build
cargo run
```

## Example Usage
```
Welcome to RustLite!
> CREATE TABLE users (id INT, name TEXT);
> INSERT INTO users VALUES (1, 'Alice');
> SELECT * FROM users;
+----+-------+
| id | name  |
+----+-------+
| 1  | Alice |
+----+-------+
```

## Development Roadmap
1. In-memory table with Vec<Row> storage
2. Page-based file format
3. B-Tree for table and index storage
4. SQL parser (basic subset)
5. Query executor (scan, filter, project)
6. Transactions and WAL
7. Query planner and optimizer

## Contributing
Contributions, bug reports, and suggestions are welcome! Open an issue or submit a pull request.

## License
MIT
