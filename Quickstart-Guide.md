# Quickstart
First, you'll need to get an executable (executable binary on linux/MacOS, `.exe` on Windows). You can look in the `bin/` directory for pre-compiled binaries, but they may be out of date. If you want the latest features, you'll need to recompile.

## Pre-compiled Binaries
Clone this repository and run the appropriate executable from your command prompt (terminal on Linux/MacOS or `cmd` on windows). You should see some basic informational output and the program should continue running.

## Compiling

You can compile for yourself using `cargo`, Rust's build tool. You can [install it here](https://rustup.rs/). It should walk you through installing everything.

Once cargo is installed, just run

```
$ cargo run
```

from within the project. This will rebuild (if necessary) and run the code.

## Setting Up the Database
You'll need to create a database file and run a migration on it to create the proper tables. We'll use the `sqlx-cli` tool to do that

```
# First, install sqlx-cli if you haven't already
$ cargo install sqlx-cli

# Just create an empty file with a .db extension
$ touch modkit.db

# Use sqlx to create the database table
$ sqlx migrate run --database-url sqlite:modkit.db
```

you'll also need to set the database url environment variable like this: `export DATABASE_URL=sqlite:modkit.db`

## Problems
You may need to install `sqlite3` if you get repeated database errors. I'm not sure if this is required. You may also need `openssl` installed. Let Luke know if you run into issues.