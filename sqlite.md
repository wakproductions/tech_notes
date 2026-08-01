To connect to a SQLite database from the `sqlite3` command line, run:

```bash
sqlite3 your_database.db
```

That opens the database file if it exists, or creates it if it doesn’t. [kb.hosting](https://kb.hosting.com/docs/connect-to-sqlite-from-the-command-line)

## From inside the SQLite shell

If you already started `sqlite3` without a file, open a database with:

```sql
.open your_database.db
```

You can check which databases are attached with:

```sql
.databases
```

## Example

On Windows, for a database in `C:\sqlite\db\chinook.db`:

```bash
sqlite3 C:\sqlite\db\chinook.db
```

Or from inside the shell:

```sql
.open C:\sqlite\db\chinook.db
```

## Notes

- If the path has spaces, wrap it in quotes.
- On Windows, you can usually use backslashes in the command prompt, but inside SQLite commands, forward slashes are often safer for paths. [stackoverflow](https://stackoverflow.com/questions/9057787/opening-database-file-from-within-sqlite-command-line-shell)
- Once connected, you can run SQL directly at the `sqlite>` prompt. [sqlitetutorial](https://www.sqlitetutorial.net/sqlite-commands/)

Would you like the exact commands for Windows, macOS, or Linux?