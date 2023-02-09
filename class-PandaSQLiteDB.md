# class PandaSQLiteDB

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
- query(query: str) -> pd.DataFrame: query database and return result as DataFrame
- execute(statement: str) -> None: execute SQL statement with no return data
### Table operations
- get_table(self, tname: str) -> pd.DataFrame: get whole table. Equivalent to querying "SELECT * FROM tname".    
- create_table(self, tname: str, df: pd.DataFrame, if_exists='fail') -> None: create table from DataFrame.
- update_table(self, tname: str, df: pd.DataFrame) -> None: update table with values in DataFrame.
- replace_table(self, tname: str, df: pd.DataFrame) -> None: replace table with new table from Dataframe.
- append_to_table(self, tname: str, df: pd.DataFrame) -> None: append data from DataFrame to table.
- delete_table(self, tname: str) -> None: Delete table.
- delete_table(self, tname: str) -> None: Delete table.
- show_tables(self) -> pd.DataFrame:
### Database operations
- commit(self) -> None: commit changes to database.
- import_data(self, tname: str, fpath: str, format: str, if_exists='fail', **kwargs) -> None: import data from file.

## Example

```py
# Open database "example.sql"
db = PandaSQLDB("example.sql")

# Open database "example.sql" with auto-commit disabled and verbosity enabled
db = PandaSQLDB("example.sql", auto_commit = False, verbose = True)
```