Appends the contents of a Pandas DataFrame to an existing table in the database.
### Function
```py
append_to_table(tname: str, df: pd.DataFrame) -> None
```
- `tname`: name of the table to append the data to.
- `df`: Pandas DataFrame containing the data to append to the existing table.

### Example

```py
# Connect to database
db = PandaSQLiteDB("example.sql")

# Create a Pandas DataFrame
df = pd.DataFrame({
    'column1': [4, 5, 6],
    'column2': ['J', 'K', 'L']
})

# Append the contents of the DataFrame to an existing table named "my_table"
db.append_to_table("my_table", df)
```