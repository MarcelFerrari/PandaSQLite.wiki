update_table Function

py
Copy code
Updates the contents of an existing table in the database with the contents of a Pandas DataFrame.

### Function
```py
update_table(tname: str, df: pd.DataFrame) -> None
```

- `tname`: name of the table to update.
- `df`: Pandas DataFrame containing the updated data.

### Example
```py
# Connect to the database
db = PandaSQLiteDB("example.sql")

# Create a Pandas DataFrame with updated data
df = pd.DataFrame({
    'column1': [1, 2, 3],
    'column2': ['D', 'E', 'F']
})

# Update the contents of an existing table named "my_table"
db.update_table('my_table', df)
```