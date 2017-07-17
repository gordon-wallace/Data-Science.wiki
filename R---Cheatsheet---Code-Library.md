This is a work in progress - a collection of code/tricks useful as a reminder of the syntax

|Area              | Action                                                         | 
|------------------| -------------------------------------------------------------- |
|**General**       | [Installing Packages from CRAN](#installing-packages-from-cran)| 
|                  | [Using Packages / Libraries](#using-packages--libraries)       | 
|                  | [Set Working Directory](#set-working-directory)                |
|**Data Import**   | [Import CSV](#import-csv)                                      |
|                  | [Import Delimited](#import-delimited)                          |
|                  | [Import Excel](#import-excel)                                  |
|                  | [Import JSON](#import-json)                                    | 
|**Data Wrangling**| [Describing Dataframe and Variables](#describing-dataframe-and-variables)|
|                  | [Select rows and columns](#select-rows-and-columns)            |
|                  | [Make variable names Database friendly](#make-variable-names-database-friendly)|
|                  | [Change Variable Type](#change-variable-type)                  |
|                  | [Drop Variable](#drop-variable)                                |
|                  | [Fill in Missing Values](#fill-in-missing-values)              |
|                  | [Rank and Sort](#rank-and-sort)                                |
|                  | [Turn Columns into Rows](#turn-columns-into-rows)              |
|                  | [Combine rows from 2 Dataframes](#combine-rows-from-2-dataframes)|
|                  | [SQL to Manipulate Dataframes](#sql-to-manipulate-dataframes)  |
|                  | [SQL connection to Databases](#sql-connection-to-databases)    |
|                  | [Create Macro](#create-macro)                                  |
|                  | [Substrings](#substrings)                                      |
|**Data Visualization**| [Table - Crosstab - Two Variables](#table---crosstab---two-variables)    |
|                  | [Table - Crosstab - Multiple Variables](#table---crosstab---multiple-variables) |
|                  | [Chart - Grouped Bar](#chart---grouped-bar)                    |
|**Machine Learning**| [Create Training and Testing dataframes](#create-training-and-testing-dataframes) |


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

### Set Working Directory
```r
# Display current location of Working Directory 
getwd()

# Set Working Directory - use / or \\ in path as \ is an escape character in R
setwd("C:/Users/.../Data")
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

### Change Variable Type
```r
# Transform mis-imported Character fields to Numeric
my_data <- transform(my_data, donation_2017 = as.numeric(donation_2017), donation_2016 = as.numeric(donation_2016))

# Change Character to Factor (vars with categories) to avoid problems when modelling
# Nominal (no order)
my_data$Gender <- factor(my_data$Gender)

# Ordinal (ordered)
my_data$Donation_category <- factor(my_data$Donation_category, levels = c("low","medium","high"), ordered = TRUE)

# Change ALL Character Variables to Factors
my_data[sapply(my_data, is.character)] <- lapply(my_data[sapply(my_data, is.character)], as.factor)
```

### Drop Variable	
The following code drops the variable ```Surname```
```r 
train_data <- train_data[ , !(names(train_data) %in% "Surname")]
```
### Fill in Missing Values
```r
# If Age is missing, replace with median Age, otherwise leave as is 
my_data$Age <- ifelse(is.na(my_data$Age), median(my_data$Age, na.rm = TRUE), my_data$Age)
```

### Rank and Sort
```r
# Create Rank variable based on donations_sum within each Category of group_var
my_data$donations_rank <- ave(my_data$donations_sum, my_data$group_var, FUN=rank)

# Sort Dataframe by group_var and new Rank variable
my_data <- my_data[order(sims_sumy$group_var, sims_sumy$donations_rank),] 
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

### Combine rows from 2 Dataframes
Columns are matched by name, and any missing columns with be filled with NA
```r
library('dplyr')
all_data <- bind_rows("Data1" = my_data1, "Data2" = my_data2, .id = "Dataset")
```

### SQL to Manipulate Dataframes
The awesome ```sqldf``` library allows you to use SQL with any datasource. 
This allows you to manipulate an R Dataframe using SQL via a virtual SQLite database
```r
library(sqldf)
my_data_new <- sqldf("
                     SELECT 
                        new_id
                       ,total 
                     FROM my_data     # R Dataframe
                     WHERE total >0
                     ",drv="SQLite", dbname=":memory:"   # This tells R to use the virtual SQLite db
                     )

# NOTE: Installing Postgres library (RPostgreSQL) makes it the default db, so explicitly tell SQLDF to use the normal SQLite driver.
```
### SQL connection to Databases
The awesome ```sqldf``` library allows you to use SQL with any datasource, including RDBMS. 
Here is some pass-through SQL that creates (or replaces) two views in a PostgreSQL database
```r
library(sqldf)
sqldf("
      /* create view that transposes the date fields into rows */
      create or replace view prototype.test as
            select 
            new_id 
            ,unnest(array['2017-12-31', '2016-12-31', '2015-12-31', '2014-12-31', '2013-12-31', '2012-12-31', '2011-12-31', '2010-12-31', '2009-12-31']) as event_date
            ,unnest(array[date1 ,date2 ,date3 ,date4 ,date5 ,date6 ,date7 ,date8 ,date9]) as amount
            from prototype.raw_data
      ;
      
      /* create view that cleans and summarises data for all supporters */
      create or replace view prototype.summary as
      select
      a.new_id
      ,case when…

      ",user="postgres", password=""
       ,host="localhost", port=5432, drv="PostgreSQL", dbname="TEST_DB")
```
### Create Macro
```r
library(gtools)
cross_tab <- defmacro(df, xvar, yvar,
                      expr={
                            prop.table(table(df[,c(xvar,yvar)]), 2)  # 2 = Table of column percentages, 1= row percentages
                           }
                      )

cross_tab(my_data,"Survived","Pclass")  # dataframe, X variable, Y variable
```
### Substrings
To carve up strings, use ```gsub```. This code from [Megan Risdal - Exploring Survival on the Titanic
](https://www.kaggle.com/mrisdal/exploring-survival-on-the-titanic)
<br>Names are in the form ```Wallace, Mr. Gordon```
```r
# Returns 'Mr' (replace any number of chars [.*] before ', ' with '' and keep everything before the first '.')
my_data$Title  <- gsub('(.*, )|(\\..*)', '', my_data$Name)   

# Returns 'Mr. Gordon' the characters after ', ' (replace any number of chars [.*] before ', ' with '')
my_data$Title2 <- gsub('(.*, )', '', my_data$Name)  

# Returns 'Wallace, Mr' the characters before '.' (keep everything before the first '.' [\\.] then replace any number of chars [.*] afterwards with '')
my_data$Title3 <- gsub('(\\..*)', '', my_data$Name) 
```

## Data Visualization
### Table - Crosstab - Two Variables
This produces a simple X vs Y text table in the Console.
Adding a third (or more) variables, ie: ```c("Gender","Ticket_class","Adult_flag")``` creates a separate table for each level of the extra variables.
```r
# Counts
table(my_data[,c("Gender","Ticket_class")])

        Ticket_class
Gender     1   2   3
  female  94  76 144
  male   122 108 347
```

```r
# Percentages
# 1 = row percentages,  2 = column percentages, blank = table percentages 
prop.table(table(my_data[,c("Gender","Ticket_class")]), 2) 

         Ticket_class
Gender           1         2         3
  female 0.4351852 0.4130435 0.2932790
  male   0.5648148 0.5869565 0.7067210
```

### Table - Crosstab - Multiple Variables
This uses standard R formula notation to creates a text table displayed like an Excel Pivot table
```r
# The last variable defines the columns, the previous vars the nested rows
ftable(xtabs(~ Gender + Ticket_class + Adult_flag, data=my_data)) 

             Adult_flag No Yes
Gender Ticket_class                 
female 1                 3  91
       2                 6  70
       3                72  72
male   1                77  45
       2                91  17
       3               300  47
```

### Chart - Bar Chart - 100% Stacked
```ggplot2``` can do some pretty cool things.
```r
library(ggplot2)
library(ggthemes) 
library(scales) 
# 100% Stacked Bar chart: Sex & Survival
ggplot(my_data[my_data$dataset == 'Train',], aes(x = Sex, y = 100, fill = factor(Survived_flag))) +
  geom_bar(position = "fill",stat = "identity") +
  scale_y_continuous(labels = percent_format()) +
  labs(x = 'Sex', y = 'Proportion') +
  theme_few()
```


### Chart - Grouped Bar
```r
library(ggplot2)
library(ggthemes) 
library(scales) 
# Use ggplot2 to visualize the relationship between Age Band & survival of Males
ggplot(my_data[my_data$Sex=='male',], aes(x = Age_band, fill = factor(Survived))) +
  geom_bar(stat='count', position='dodge') +   # position ='dodge' puts bars side by side. Remove this for stacked
  scale_x_continuous(breaks=c(1:11)) +
  labs(x = 'Age Band') +
  theme_few()

```





## Machine Learning
### Create Training and Testing dataframes
```r
# Create new variable 'train' and assign 1 or 0 in 80/20 proportion via random uniform dist
my_data$train <- ifelse(runif(nrow(my_data)) <0.8, 1, 0)

# Create separate Training and Test dataframes and remove 'train' variable 
my_data_train <- my_data[my_data$train == 1, !(names(my_data) %in% "train")]
my_data_test  <- my_data[my_data$train == 0, !(names(my_data) %in% "train")]
```