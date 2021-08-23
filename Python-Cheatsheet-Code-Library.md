This is a work in progress - a collection of code/tricks useful as a reminder of the syntax.

|Area              | Action                                                         | 
|------------------| -------------------------------------------------------------- |
|**Data Import**   | [Import CSV](#import-csv)                                      |
|                  | [Import Delimited](#import-delimited)                          |
|                  | [Import Excel](#import-excel)                                  | 
|**Data Export**   | [Export CSV](#export-csv)                                      |

## Data Import	
### Import CSV	
Read in the CSV as a DataFrame
```python
import pandas as pd
csv_data = pd.read_csv("C:/Users/.../csv_data.csv")
```

### Import Delimited	
White space or Tab ```sep='\s+'```

Multiple delimiters in regular expression [] ```sep='[:,|_]'```

Custom delimiter ```sep='__'```

```python
csv_data = pd.read_csv("C:/Users/.../csv_data.csv", sep='__'  , engine='python')
```

### Import Excel	
If there are no headings use ```header = None``` 
Rows can be skipped with ```skiprows = ```
More info about importing specific ranges etc available at [pandas](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_excel.html)
```python
import pandas as pd
excel_data = pd.read_excel('C:/Users/.../File.xlsx', sheetname='Sheet1')
```


## Data Export
### Export CSV
