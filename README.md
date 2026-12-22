# Car-Project

A command-line vehicle inventory system written in Python with SQLite, plus Bash and Perl helper scripts.

## Features
- Interactive prompt with commands: `help`, `register`, `login`, `logout`, `display`, `insert`, `update`, `delete`, `search`, `searchfile`, `sort`, `backup`, `auto_add`, `quit`.
- User registration and login; inventory commands require a login. Accounts are kept in a local JSON file.
- Create, read, update and delete vehicle records (type, make, model, year, mileage, VIN, license plate) in a SQLite database.
- Sorting by any column, done by a Perl script (`sortdb.pl`).
- `searchfile` runs `awk` to find a word in a text file.
- Bash scripts create the database table (`mkdatabase`), back it up (`cpdatabase`: SQL dump plus a copy of the `.db` file in `backup_folder/`), and bulk-insert 5 sample vehicles (`adddb`).

## Known limitations: 
- This was a class project focused on command-line basics, not security.
- Passwords are stored in plain text and some commands pass user input to shell scripts, so it isn't safe for real use.
- If I rebuilt it, I'd hash passwords (e.g. bcrypt) and use argument lists instead of building shell commands from input.


## Tech stack
Python 3 (`sqlite3`, `json`, `subprocess`), SQLite, Bash, Perl, awk.

## How to run
Prerequisites: Python 3, the `sqlite3` command-line tool, Perl, and a Bash environment (Linux, macOS, WSL or Git Bash).

```
chmod +x mkdatabase adddb cpdatabase sortdb.pl
python3 main.py
```

On first start the program runs `./mkdatabase` to create `vehicle.db`. Type `help` at the prompt for the command list. Local files created at runtime: `vehicle.db`, `usr_cred.json`, `executed.flag`.

## Project structure
```
main.py       command loop, login, database operations
mkdatabase    Bash: creates the Vehicle table
adddb         Bash: inserts sample vehicles
cpdatabase    Bash: backup (dump + copy into backup_folder/)
sortdb.pl     Perl: prints the table sorted by a column
```

## What I learned 
- Combining Python with Bash and Perl scripts through `subprocess`.
- Basic SQLite schema design and parameterized queries.
- Building a menu-driven command-line program.
