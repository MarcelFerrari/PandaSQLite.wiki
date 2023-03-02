The PandaSQLiteDB class is the main interface for managing and storing data in the underlying SQLite database. 

## Constructor
```py
PandaSQLite(db_path: str, auto_commit: bool = True, verbose: bool = False)
```
- `db_path`: path to the database. If the database does not exist it will be created.
- `auto_commit`: auto commit after each operation on the database. This option ensures that the updates to the database are saved periodically after each operation. If this feature is disable it is important to call the `commit()` method before the program terminates (or the Jupyter notebook is closed).
- 'verbose': enable verbosity. This option enables print statements when executing SQL queries.
## Functions
### Query operations
- [query(query: str) -> pd.DataFrame](https://github.com/MarcelFerrari/PandaSQLite/wiki/query(query:-str)): query database and return result as DataFrame
- [execute(statement: str) -> None](https://github.com/MarcelFerrari/PandaSQLite/wiki/execute(statement:-str)): execute SQL statement with no return data
### Table operations
- [get_table(tname: str) -> pd.DataFrame](https://github.com/MarcelFerrari/PandaSQLite/wiki/get_table(tname:-str)): get whole table. Equivalent to querying `SELECT * FROM tname`.    
- [create_table(tname: str, df: pd.DataFrame, if_exists='fail') -> None](https://github.com/MarcelFerrari/PandaSQLite/wiki/create_table(tname:-str,-df:-pd.DataFrame,-if_exists='fail')): create table from DataFrame.
- [update_table(tname: str, df: pd.DataFrame) -> None](https://github.com/MarcelFerrari/PandaSQLite/wiki/update_table(tname:-str,-df:-pd.DataFrame)): update table with values in DataFrame.
- [replace_table(tname: str, df: pd.DataFrame) -> None](https://github.com/MarcelFerrari/PandaSQLite/wiki/replace_table(tname:-str,-df:-pd.DataFrame)): replace table with new table from Dataframe.
- [append_to_table(tname: str, df: pd.DataFrame) -> None](https://github.com/MarcelFerrari/PandaSQLite/wiki/append_to_table(tname:-str,-df:-pd.DataFrame)): append data from DataFrame to table.
- [delete_table(tname: str) -> None](https://github.com/MarcelFerrari/PandaSQLite/wiki/delete_table(tname:-str)): Delete table.
- [show_tables() -> pd.DataFrame](https://github.com/MarcelFerrari/PandaSQLite/wiki/show_tables()): show all names of tables in the database.
### Database operations
- [commit() -> None](https://github.com/MarcelFerrari/PandaSQLite/wiki/commit()): commit changes to database.
- [import_data(tname: str, fpath: str, format: str, if_exists='fail', **kwargs) -> None](https://github.com/MarcelFerrari/PandaSQLite/wiki/import_data(tname:-str,-fpath:-str,-format:-str,-if_exists='fail',-**kwargs)): import data from file.
- [import_db(other, if_exists = 'fail', **kwargs)](https://github.com/MarcelFerrari/PandaSQLite/wiki/import_db(other,-if_exists-=-'fail',-**kwargs):): import external database

## Example

```py
# Open database "example.sql"
db = PandaSQLDB("example.sql")

# Open database "example.sql" with auto-commit disabled and verbosity enabled
db = PandaSQLDB("example.sql", auto_commit = False, verbose = True)
```