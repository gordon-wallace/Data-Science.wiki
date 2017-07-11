This is a work in progress - a collection of code/tricks useful as a reminder of the syntax

|Area              | Action                           | 
|------------------| -------------------------------- |
|**General**       | [Installing Packages from CRAN](#installing-packages-from-cran)| 
|                  |[Using Packages / Libraries](using-packages-libraries)    | 
|**Data Import**   | [Import CSV](import-csv)         |
|                  | [Import Delimited] (import-delimeted)            |
|                  | [Import Excel](import-excel)                 |
|                  | [Import JSON]                  | 
|**Data Wrangling**|[Select rows and columns] |
|                  |[Make variable names Database friendly]|
|                   |[Drop Variable]               |
|                   |[Describing Dataframe and Variables]|
|                   |[Turn Columns into Rows]      |

[create an anchor](#anchors-in-markdown)

## General	
### Installing Packages from CRAN	
One of the features of R is that whatever you are wanting to do, it is likely someone has already written a package that makes it easier. These are hosted on [CRAN](https://cran.r-project.org/web/views/) and can be downloaded and installed by :
```r
install.packages("readxl")
```
If there are problems with the download, you can specify the repository URL:
```r
install.packages("rattle", repos="http://rattle.togaware.com")
```

### Using Packages / Libraries	
Once a package is installed, you will still need to call it before using it (note - no quotes!):
```r
library(readxl)
```

## Data Import	
### Import CSV	
To import column names use ```header = TRUE```
```r 
csv_data <- read.table("C:/Users/.../csv_data.csv", sep = ",", header = TRUE)
```

### Import Delimited	
To import column names use ```header = TRUE```
```r 
delimited_data <- read.table("C:/Users/.../csv_data.csv", sep = ";", header = TRUE)
```

### Import Excel	
First rows (Headings etc) can be skipped using ```skip =``` More info about importing specific ranges etc available at [CRAN](https://cran.r-project.org/web/packages/readxl/README.html)
```r
library(readxl) 
excel_data <- read_excel("C:/Users/.../excel_data.xlsx", skip = 0, na = "null")
```

### Import JSON	
Importing from JSON is easy using a package like ```jsonlite``` 
To flatten out Nested data use ```flatten = TRUE ```
```r
library(jsonlite) 
json_data <- fromJSON("C:/Users/.../json_data.json", flatten = TRUE)
```

## Data Wrangling	
### Select rows and columns	
In both the examples below, the first set of conditions applies to rows while the second applies to columns/variables
Using standard R syntax (need to identify the dataframe and put $ before variable 
```r
charity_data_subset <- charity_data[charity_data$donation_total > 5000 & charity_data$state == ‘NSW’, c("id","donation_total")] 
```

...or use subset function 
```r
charity_data_subset2 <- subset(charity_data, donation_total > 5000 & state == ‘NSW’, select = c(id, donation_total))
```

### Make variable names Database friendly	
This changes variable names to lower case and removes all those nasty characters that can freak out databases (including R's beloved '.'). Code from ???
```r
dbSafeNames = function(names) { 
    names = gsub('[^a-z0-9]+','_',tolower(names)) 
    names = make.names(names, unique=TRUE, allow_=TRUE) 
    names = gsub('.','_',names, fixed=TRUE) 
    names 
    } 
colnames(my_data) = dbSafeNames(colnames(my_data)) 
summary(my_data)
```

### Drop Variable	
The following code drops the variable ```Surname```
```r 
train_data <- train_data[ , !(names(train_data) %in% "Surname")]
```
### Describing Dataframe and Variables	
Tabular view of data (like spreadsheet) 
```r
View(my_data) 
```
Print first few rows of data as text in console. Use ```tail()``` to see last few rows 
```r
head(my_data) 
```
Structure lists all Variables, their type and the first few rows of data 
```r
str(my_data) 
```
List Variable names 
```r
colnames(my_data) 
```
Summary Statistics of Variables and counts of NAs 
```r
summary(my_data, na.rm=TRUE)
```

### Turn Columns into Rows	
Transpose (Reshape) columns into rows. 
This code reshapes a dataframe of charity data with one row per supporter and multiple columns (with variable names looking like dates, which contain donation amounts), into a dataframe with one row per supporter for each old 'date variable' and new variables donation_date which contain the old 'date variable' values, and donations which contain the donation amounts that used to be in the multiple columns 
```r
# transpose (reshape) columns into rows          
my_data_trans <- reshape(my_data, 
                # fields to be transposed
                varying = c("31-12-2017", "31-12-2016", "31-12-2015", "31-12-2014", "31-12-2013", "31-12-2012", "31-12-2011", "31-12-2010", "31-12-2009"),
                # field for transposed data values
                v.names = 'donations',
                # field name for field identifying the transposed columns in rows
                timevar = 'donation_date', 
                # values for the above (ie original field names in above column)
                times = c("31-12-2017", "31-12-2016", "31-12-2015", "31-12-2014", "31-12-2013", "31-12-2012", "31-12-2011", "31-12-2010", "31-12-2009"),
                idvar = "supporter",
                # shape of the data
                direction = "long", 
                # fields to drop
                drop = "telephone"
                )

```





