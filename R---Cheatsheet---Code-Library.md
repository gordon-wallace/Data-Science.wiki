This is a work in progress - a collection of code/tricks useful as a reminder of the syntax.
There is a great collection of [official RStudio Cheatsheets](https://www.rstudio.com/resources/cheatsheets/) 

|Area              | Action                                                         | 
|------------------| -------------------------------------------------------------- |
|**General**       | [Updating R and RStudio](#updating-r-and-rstudio)              |
|                  | [Installing Packages from CRAN](#installing-packages-from-cran)| 
|                  | [Using Packages / Libraries](#using-packages--libraries)       | 
|                  | [Set Working Directory](#set-working-directory)                |
|                  | [Clean up Working Environment](#clean-up-working-environment)  |
|**Data Import**   | [Import CSV](#import-csv)                                      |
|                  | [Import Delimited](#import-delimited)                          |
|                  | [Import Excel](#import-excel)                                  |
|                  | [Import JSON](#import-json)                                    | 
|**Data Export**   | [Export CSV](#export-csv)                                      |
|**Data Wrangling**| [Describing Dataframe and Variables](#describing-dataframe-and-variables)|
|                  | [Select rows and columns](#select-rows-and-columns)            |
|                  | [Rename column](#rename-column)                                |
|                  | [Make variable names Database friendly](#make-variable-names-database-friendly)|
|                  | [Change Variable Type](#change-variable-type)                  |
|                  | [Drop Variable](#drop-variable)                                |
|                  | [Remove Null Rows and Columns](#remove-null-rows-and-columns)  |
|                  | [Fill in Missing Values](#fill-in-missing-values)              |
|                  | [Recode Variables](#recode-variables)                          |
|                  | [Rank and Sort](#rank-and-sort)                                |
|                  | [Turn Columns into Rows](#turn-columns-into-rows)              |
|                  | [Combine rows from 2 Dataframes](#combine-rows-from-2-dataframes)|
|                  | [Combine columns from 2 Dataframes](#combine-columns-from-2-dataframes)|
|                  | [SQL to Manipulate Dataframes](#sql-to-manipulate-dataframes)  |
|                  | [SQL connection to Databases](#sql-connection-to-databases)    |
|                  | [Create Macro](#create-macro)                                  |
|                  | [Substrings](#substrings)                                      |
|**Data Visualization**| [Table - Crosstab - Two Variables](#table---crosstab---two-variables)    |
|                  | [Table - Crosstab - Multiple Variables](#table---crosstab---multiple-variables) |
|                  | [Chart - Bar Chart - Stacked](#chart---bar-chart---stacked)  |
|                  | [Chart - Bar Chart - Grouped](#chart---bar-chart---grouped)            |
|                  | [Chart - Histogram](#chart---histogram)                         |
|                  | [Chart - Scatter Plot](#chart---scatter-plot)                   |
|                  | [Chart - Boxplot](#chart---boxplot)                             | 
|                  | [Map - Choropleth](#map---choropleth)                             | 
|**Machine Learning**| [Create Training and Testing dataframes](#create-training-and-testing-dataframes) |
|                    | [Decision Trees - CART](#decision-trees---cart)               |
|                    | [Principal Components and Factor Analysis](#principal-components-and-factor-analysis) |

## General	
### Updating R and RStudio
You can update R from within RStudio using the ```installr``` package
```r
install.packages("installr")
require(installr)
updateR() # checks for newer versions of R
```
To update RStudio, in the Help menu select 'Check for Updates'

### Installing Packages from CRAN	
One of the features of R is that whatever you are wanting to do, it is likely someone has already written a package that makes it easier. These are hosted on [CRAN](https://cran.r-project.org/web/views/) and can be downloaded and installed by :
```r
install.packages("readxl")
```
If there are problems with the download, you can specify the repository URL:
```r
install.packages("rattle", repos="http://rattle.togaware.com")
```
Sometimes there may be more than one location (libPaths) set up for installed packages. You can check these with the following:
```r
.libPaths()
```
If there are multiple libPaths, you can specify which to install packages into using the `lib` statement:
```r
install.packages("sqldf", lib="D:/ProgramData/R-3.4.1/library")
```
You can create a new Library Path with:
```r
.libPaths("D:/ProgramData/R-3.4.1/library")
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
### Clean up Working Environment
This will remove pretty much everything from the Working Environment
```r
rm(list = ls())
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
excel_data <- read_excel("C:/Users/.../excel_data.xlsx", sheet = "My Sheet", skip = 0, na = "null")
```

### Import JSON	
Importing from JSON is easy using a package like ```jsonlite``` 
To flatten out Nested data use ```flatten = TRUE ```
```r
library(jsonlite) 
json_data <- fromJSON("C:/Users/.../json_data.json", flatten = TRUE)
```
## Data Export
### Export CSV
```r
write.table(my_data, file = "my_data.csv", col.names = TRUE, row.names = FALSE, sep = ",")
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

### Rename column
```r
names(my_data)[names(my_data) == 'old variable name'] <- 'new variable name'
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

### Remove Null Rows and Columns
This code removes rows and columns that only have null values.
```r
df <- df[!apply(is.na(df) | df == "", 1, all), !apply(is.na(df) | df == "", 2, all) ] # 1 = rows, 2 = columns
```

### Fill in Missing Values
To impute missing values with a mean, median etc
```r
# If Age is missing, replace with median Age, otherwise leave as is 
my_data$Age <- ifelse(is.na(my_data$Age), median(my_data$Age, na.rm = TRUE), my_data$Age)
```

To fill in all blank rows in a column by copying the last non-null value down until the next non-null row then repeating
```r
 # This requires tidyr library. Applies fill to 3 columns
  df2 <- df1 %>% fill("Column1","Column2","Column3")
```

### Recode Variables
This is the equivalent of a ```case when``` in SQL
```r
# Age Band
my_data$Age_band <- 'NA'
my_data$Age_band[my_data$Age >= 40] <- '40+'
my_data$Age_band[my_data$Age <  40] <- '10-39'
my_data$Age_band[my_data$Age <  10] <- '0-9'
my_data$Age_band <- factor(my_data$Age_band)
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

### Combine columns from 2 Dataframes
Basically like an SQL inner join, ie:
```sql
create table all_data as
select
   a.*
  ,b.*
from my_data1 a
inner join my_data2 b
  on a.id1 = b.id2
```
but where columns with the same name in both dataframes get suffixes
```r
library('dplyr')
all_data <- inner_join(my_data1, my_data2, by = c("id1" = "id2"), copy = TRUE, suffix = c(".x", ".y"))
```

### SQL to Manipulate Dataframes
The ```sqldf``` library allows you to manipulate an R Dataframe using SQL via a virtual SQLite database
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
You can connect to an RDBMS using ```dplyr``` package. You can create a popup for entering your password to avoid having to hardcode it using the ```rstudioapi``` package.
```r
# Setup connection to Netezza Database
my_db_connection <- dbConnect(odbc::odbc(),
                 driver = "NetezzaSQL",
                 database = "my_database",
                 uid = "my_login",
                 password = rstudioapi::askForPassword("Database password"), # creates popup that requests password
                 server = "my_server",
                 port = 5480)
```
If you just need to copy a table as is you can use the shortcut
```r
my_data <- as.data.frame(tbl(my_db_connection, sql('my_schema.my_table')))
```
If you want to write the SQL you can use the ```dplyr::sql``` command
```r
my_data <- as.data.frame(tbl(my_db_connection, dplyr::sql('SELECT * FROM my_schema.my_table where x = 1')))
```


The ```sqldf``` library allows you to connect to certain RDBMS (PostgreSQL, SQLite, MySQL, h2, pgSQL). 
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
Another useful function is `strsplit` This example by Leon Z.
```r
# Get date from file name (eg 'Sales monthly report Aug 17.xlsx')
date <- strsplit("C:/Desktop/Sales monthly report Aug 17.xlsx", "report ")[[1]]   # splits by "report" into [1] "Sales monthly " and [2] "Aug 17.xlsx"
date <- strsplit(date[2], "\\.")[[1]]    # splits "Aug 17.xlsx" by the first "." into [1] "Aug 17" and [2] "xlsx"
date <- date[1]                          # keeps only "Aug 17"
date <- as.Date(paste0("20", strsplit(as.character(date),' ')[[1]][2], "-", match(strsplit(as.character(date),' ')[[1]][1], month.abb),"-1"))   
# splits "Aug 17" by " " into [1] "Aug" and [2] "17" and creates a date by concatenating "20" to "17" for year, using month.abb to convert "Aug" to "8" for month, and setting day = 1
# this returns "2017-08-01"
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

### Chart - Bar Chart - Stacked
```ggplot2``` can do some pretty cool things, especially when combined with these libraries:
```r
library(ggplot2)
library(ggthemes) 
library(scales) 
```
For 100% Stacked Bar Chart
```r
ggplot(my_data[my_data$dataset == 'Train',], aes(x = Sex, y = 100, fill = factor(Survived_flag))) +
  geom_bar(position = "fill",stat = "identity") +
  scale_y_continuous(labels = percent_format()) +
  labs(x = 'Sex', y = 'Proportion') +
  theme_few()
```
![100% Stacked Bar Chart](https://user-images.githubusercontent.com/29695706/28253339-179bca66-6ae6-11e7-8427-885a2e814ae4.png)

For Stacked Bar Chart by Gender
```r
ggplot(train_data_plus, aes(x = Age_band, fill = factor(Survived))) +
  geom_bar(stat='count') +   
  scale_x_continuous(breaks=c(1:11)) +
  facet_grid(.~Sex) +      # create separate plots in boxes
  labs(x = 'Age Band') +
  theme_few()
```
![Stacked Bar Chart by Gender](https://user-images.githubusercontent.com/29695706/28254394-cd1410d4-6aef-11e7-971b-0a9fa3b0a3e5.png)

### Chart - Bar Chart - Grouped
```r
# Use ggplot2 to visualize the relationship between Age Band & survival of Males
ggplot(my_data[my_data$Sex=='male',], aes(x = Age_band, fill = factor(Survived))) +
  geom_bar(stat='count', position='dodge') +   # position ='dodge' puts bars side by side. Remove this for stacked
  scale_x_continuous(breaks=c(1:11)) +
  labs(x = 'Age Band') +
  theme_few()
```
![Grouped Bar Chart](https://user-images.githubusercontent.com/29695706/28253471-aac4a2a8-6ae7-11e7-834f-41cf49d9479c.png)

or to create a Bar Chart from a Table...
```r
# First create the table
table1 <- table(my_data[,c("Gender","Ticket_class")])

# Then plot the table
barplot(table1
        , main="Counts of Gender by Ticket Class"
        , xlab="Ticket Class", ylab="Frequency", col=c("darkblue","red")
        , legend = rownames(table1), beside=TRUE
        )
```
![](https://user-images.githubusercontent.com/29695706/28254011-492a8e0e-6aec-11e7-9b9e-c7bdd3f5400d.png)

### Chart - Histogram
This produces a single, smooth Density Plot
```r
ggplot(all_data[train_data$Sex == 'male' & train_data$Survived == 1, ], 
       aes(x = Age)) +
  geom_density(fill = '#99d6ff', alpha=0.4) + 
  geom_vline(aes(xintercept=median(Age, na.rm=T)),
             colour='red', linetype='dashed', lwd=1) +
  labs(x = 'Male age of Survivors') +
  theme_few()
```
![density plot](https://user-images.githubusercontent.com/29695706/28253678-9b13fbc2-6ae9-11e7-95f5-4515f4dbb6b7.png)

This produces two Histograms, side by side
```r
# Set Parameter to print graphs side-by-side
par(mfrow=c(1,2)) 

hist(all_data[all_data$Survived == '1' & all_data$Sex == 'male',"Age"]
           , freq=F, main='Age: Male Survivors', xlab = 'Age', col='darkgreen', ylim=c(0,0.04)
     )

hist(all_data[all_data$Survived == '0' & all_data$Sex == 'male',"Age"]
           , freq=F, main='Age: Male Non-Survivors', xlab = 'Age', col='lightgreen', ylim=c(0,0.04)
     )

# Reset Parameter to single output
par(mfrow=c(1,1)) 
```
![histogram](https://user-images.githubusercontent.com/29695706/28253688-b01a6d8a-6ae9-11e7-95e1-eb5220aa0b89.png)

### Chart - Scatter Plot
This example uses Quick Plot 
```r
qplot(Age, Fare, colour = Survived, shape = Sex, data = my_data[my_data$Sex == 'male',])
```
![Scatter Plot](https://user-images.githubusercontent.com/29695706/28254242-5890f070-6aee-11e7-8dab-4fd305ce1fd2.png)

### Chart - Boxplot

```r
ggplot(train_data_plus, aes(x = Sex, y = Fare, fill = factor(Pclass))) +
  geom_boxplot() +
  geom_hline(aes(yintercept=80), 
             colour='red', linetype='dashed', lwd=2) +
  scale_y_continuous(labels=dollar_format()) +
  theme_few()
```
![Boxplot](https://user-images.githubusercontent.com/29695706/28254551-1aa8cf32-6af1-11e7-9548-6dedd0adcbff.png)


### Map - Choropleth

```r
### read in Australian Census SA1 areas shapefile
areas <- here("R", "boundaries", "SA1_2016_AUST.shp") %>%
  st_read()

### restrict to SA1s to region of interest
areas_beaches <- areas[areas$SA4_NAME16 == "Sydney - Northern Beaches",]

### get data that will be used to colour SA1 polygons by which sales rep services the area
sales_rep <- read.table("sales_rep.csv", sep = ",", header = TRUE)
sales_rep$SA1 <- factor(sales_rep$SA1)

### inner join dataframes for map
areas_beaches_map <- inner_join(areas_beaches, sales_rep, by = c("SA1_7DIG16" = "SA1"), copy = TRUE, suffix = c(".x", ".y"))

### Colour palette - apply to sales rep names in alphabetical order: Ben, Carol, Elise, no rep, 
factpal <- colorFactor(
  palette = c('yellow', 'red', 'cyan', 'grey27'),
  domain = areas_beaches_map$sales_rep_name
)

### Prepare the text for tooltips:
mytext <- paste(
  "<strong>", "SA1:              " ,"</strong>", areas_beaches_map$SA1_7DIG16        , "<br/>", 
  "<strong>", "SA2:              " ,"</strong>", areas_beaches_map$SA2_NAME16        , "<br/>", 
  "<strong>", "Sales Rep:        " ,"</strong>", areas_beaches_map$sales_rep_name    , "<br/>", 
  "<strong>", "Sales:            " ,"</strong>", areas_beaches_map$sales_number      , "<br/><br/>",
  sep="") %>%
  lapply(htmltools::HTML)

### Map over OpenStreetMaps
leaflet(data = areas_beaches_map) %>%
  addTiles() %>%                # use OpenStreetMaps tiles
  addPolygons(fillColor = ~factpal(sales_rep_name),
              color = "#444444",
              weight = 1,
              smoothFactor = 0.5,
              opacity = 1.0,
              fillOpacity = 0.3,
              highlightOptions = highlightOptions(color = "white",
                                                  weight = 2,
                                                  fillOpacity = 0.2,
                                                  bringToFront = TRUE),
              label = mytext,
              labelOptions = labelOptions( 
                                          style = list("font-weight" = "normal", padding = "3px 8px"), 
                                          textsize = "13px", 
                                          direction = "auto"
                                          )
              ) %>%
  addLegend(pal = factpal,
            values = ~sales_rep_name,
            opacity = 0.7,
            title = NULL,
            position = "bottomright")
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

### Decision Trees - CART
Easy to follow description of Trees, Random Forest, Boosting [here](https://www.analyticsvidhya.com/blog/2016/04/complete-tutorial-tree-based-modeling-scratch-in-python/#six)<br>
Detailed pdf with lots of code Decision Trees in R and Rattle [here](http://onepager.togaware.com/DTreesR.pdf)

You will need the following libraries:
```r
library(rpart)
library(caret)
library(rpart.plot)
```

```caret``` is a machine learning library that implements different algorithms, but with a consistent interface
```
# Set the seed for Cross-Validation so different models can be compared
set.seed(42)

# Create model called 'model3' using caret
model3 <- train(Survived_flag ~ Pclass + Age_imputed + Sex + Fare + SibSp, # Modelling Survived_flag from other vars
                data = all_data[all_data$dataset=='Train',],        # Use only the training data
                method = "rpart",                                   # Use the CART algorithm (single Decision Tree)
                tuneLength = 5,                                     # Maximum number of levels           
                trControl = trainControl( method = "cv"             # Use cross-validation
                                          ,number = 5               # Use 5 folds for cross-validation
                                          ,classProbs = TRUE)
                )
```
To Create the Tree Plot
```r
rpart.plot(model3$finalModel)
```
![CART Tree Plot](https://user-images.githubusercontent.com/29695706/28257308-25810502-6b0d-11e7-8596-49a9d03a6f19.png)

To get an idea of how well the model predicts, based on the Cross-Validation, just print the model
```r
model3
```
This returns:
```
CART 

891 samples
  5 predictor
  2 classes: 'No', 'Yes' 

No pre-processing
Resampling: Cross-Validated (5 fold) 
Summary of sample sizes: 712, 713, 714, 713, 712 
Resampling results across tuning parameters:

  cp          Accuracy   Kappa    
  0.00877193  0.8182075  0.6029042
  0.01169591  0.8204674  0.6069500
  0.01461988  0.8114468  0.5892096
  0.03070175  0.7890122  0.5477680
  0.44444444  0.6690198  0.1837189

Accuracy was used to select the optimal model using  the largest value.
The final value used for the model was cp = 0.01169591.
```

To get an idea of how well the model worked on the Training data
```r
train_data_plus$Survived_model3 <- predict(model3, newdata = train_data_plus)
table(train_data_plus[,c("survived_flag","Survived_model3")])
```

To see what variables are being used in the predictions, use:
```predictors(model3)```

Which returns:
```r
[1] "Sexmale"     "Age_imputed" "SibSp"       "Pclass"      "Fare"   
```

To use the model to classify/predict the Test data
```r
test_data$model3 <- predict(model3, newdata = test_data)
```
### Decision Trees - Random Forest
```r
model4 <- train(Survived_flag ~ Pclass + Age_imputed + Sex + Fare + SibSp, # Modelling Survived_flag from other vars
               data = all_data[all_data$dataset=='Train',],    # Use only the training data
               method = "rf",                                  # Use the "random forest" algorithm
               trControl = trainControl(method = "cv",         # Use cross-validation
                                        number = 5)            # Use 5 folds for cross-validation
               )
```
To get an idea of how well the model predicts, based on the Cross-Validation, just print the model
```r
model4
```

```
Random Forest 

891 samples
  6 predictor
  2 classes: '0', '1' 

No pre-processing
Resampling: Cross-Validated (5 fold) 
Summary of sample sizes: 713, 712, 714, 713, 712 
Resampling results across tuning parameters:

  mtry  Accuracy   Kappa    
  2     0.8249743  0.6208563
  4     0.8339192  0.6401668
  6     0.8203601  0.6174904

Accuracy was used to select the optimal model using  the largest value.
The final value used for the model was mtry = 4.
```
To plot the Classification error by number of trees (overall and for each of the categories of the variable to be predicted)
```r
plot(model4$finalModel)
```
![Random Forest Model Error Plot](https://user-images.githubusercontent.com/29695706/28257801-bf06c25e-6b10-11e7-95c5-098857878551.png)

### Principal Components and Factor Analysis
A quick introduction is available on [Quick-R](https://www.statmethods.net/advstats/factor.html) using the [psych](https://cran.r-project.org/web/packages/psych/index.html) package.








