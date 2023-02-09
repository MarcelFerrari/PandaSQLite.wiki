The get_table function is used to retrieve the entire contents of a table. It takes a single argument, the name of the table, and returns the result as a pandas DataFrame.
### Function
```py
def get_table(self, tname: str) -> pd.DataFrame:
    """
    Get whole table. Equivalent to querying "SELECT * FROM tname".

    Parameters:
    - tname (str): name of the table

    Returns:
    - pd.DataFrame: contents of the table
    """
```
### Example

```py
# Connect to the database
db = PandaSQLiteDB("example.sql")

# Get all data from the "my_table" table
table = db.get_table("my_table")

print(table)
```