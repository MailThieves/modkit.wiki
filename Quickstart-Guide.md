# Quickstart
There are a few things you need to do:
* Install dependencies
* Clone the project
* Set up the database
* Compile

## Install Dependencies
You'll need the following
* `cargo` and `rustup` -- [follow the directions here](https://rustup.rs/). This may take several minutes.
* `sqlx-cli` -- This is to set up the database. You install it using cargo. After the above step is done, run `cargo install sqlx-cli`. This will also take a minute or two.

## Clone the project
Clone the project with Git. Everyone should have access to clone.

```
$ git clone git@github.com:MailThieves/modkit.git
$ cd modkit
```

## Set up the database
Make a new `modkit.db` file in the root of the project. This can be done several different ways, but on linux you can do the following. Be sure not to change the name

```
$ touch modkit.db
```

Now we need to set an environment variable to tell SQLx where the database is. We do that like this

```
$ export DATABASE_URL=sqlite:modkit.db
```

Now we can use SQLx to create the necessary tables in the database. Just run

```
$ sqlx migrate run
```

it should show a success message that it applied the migration and creates the events table.

## Compiling
To compile, just run

```
$ cargo run
```

from within the project. Note that this may take several minutes the first time as it compiles all the dependencies, but from now on it will be instant unless you make changes. Cargo only recompiles the changes that you make to the project, not the whole thing.

You should see a lot of informational output. This means the server is running. Try to edit `sensor.txt` to be a `1` or `0` and save it and see what happens. you can also open the front end and it should connect automatically.

## Problems
You may need to install `sqlite3` if you get repeated database errors. I'm not sure if this is required. Let Luke know if you run into issues.