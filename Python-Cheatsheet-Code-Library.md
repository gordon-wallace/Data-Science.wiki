This is a work in progress - a collection of code/tricks useful as a reminder of the syntax.

|Area              | Action                                                         | 
|------------------| -------------------------------------------------------------- |
|**Data Import**   | [Import CSV](#import-csv)                                      |
|                  | [Import Delimited](#import-delimited)                          |
|                  | [Import Excel](#import-excel)                                  | 
|**Data Export**   | [Export CSV](#export-csv)                                      | 
|                  | [Export delimited](#export-delimited)                          |
|                  | [Export Excel](#export-excel)                                  | 


## Data Import	
This is generally done using pandas, which imports to a DataFrame. The following options are commonly used:

If your file has no variable names use ```header = None```, you can manually create variable names using ```names=('Var1', 'Var2', 'Var3', 'Var4')```
Rows can be skipped with ```skiprows = ```
More info about importing specific ranges etc available at [pandas](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_excel.html)

### Import CSV	
```python
import pandas as pd
csv_data = pd.read_csv("C:/Users/.../csv_data.csv")  # commas are default delimiter for read_csv, so you don't need to specify
```

### Import Delimited	
Any whitespace (spaces or Tab) ```sep='\s+'```

Tab ```sep='\t'``` or use ```pd.read_table``` where tab is the default delimiter

Multiple delimiters in regular expression [] ```sep='[:,|_]'```

Custom delimiter ```sep='__'```

```python
import pandas as pd
csv_data = pd.read_csv("C:/Users/.../csv_data.csv", sep='__'  , engine='python')
```

### Import Excel	

```python
import pandas as pd
excel_data = pd.read_excel('C:/Users/.../File.xlsx', sheetname='Sheet1')
```


## Data Export
### Export CSV
Use ```index = False``` to prevent export of row index (which exports as a column)

Use ```header = False``` to prevent export of column index (which exports as the first row)
```python
import pandas as pd
my_dataframe.to_csv('C:/Users/.../data_export.csv', index = False, header=False )
```

### Export delimited
Delimiter can be defined using ```sep = ''```, in this case pipe
```python
import pandas as pd
my_dataframe.to_csv('C:/Users/.../data_txt_export.txt', sep ='|', index = False )
```


### Export Excel
Use ```index = False``` to prevent export of row index (which exports as a column)

Some other funky things like ```freeze_panes=(1,1)``` or restrict variables exported with ```columns=["Var1", "Var2"]```

```python
import pandas as pd
my_dataframe.to_excel('C:/Users/.../data_excel_export.xlsx', sheet_name="My Sheet", index = False, columns=["Var1", "Var2"] )
```