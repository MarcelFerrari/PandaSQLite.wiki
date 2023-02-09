Import data from a file into a table.
### Function
```py
import_data(tname: str, fpath: str, format: str, if_exists='fail', **kwargs) -> None
```
- `tname`: name of the table to import data into.
- `fpath`: path to the file containing the data.
- `format`: format of the file. The supported formats are csv, fwf, excel, json.
- `if_exists`: behavior if the table already exists: 'fail', 'replace' or 'append'.
- `**kwargs`: Internally, `import_data` relies on the pandas I/O functions. `**kwargs` allows to pass additional options to those functions.
### Example
```py
# Import data from file 'data.csv' into a new table 'my_table'
db.import_data('my_table', 'data.csv', format='csv', if_exists='fail')
```