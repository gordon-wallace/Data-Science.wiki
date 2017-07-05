This is a work in progress - a collection of code/tricks useful as a reminder of the syntax


|Area           | Action                           | R                                        |
|---------------| -------------------------------- | ---------------------------------------- |
|**General**    | **Installing Packages from CRAN**| One of the features of R is that whatever you are wanting to do, it is likely someone has already written a package that makes it easier. These are hosted on [CRAN](https://cran.r-project.org/web/views/) and can be downloaded and installed by :<br> ```install.packages("readxl")```<br> If there are problems with the download, you can specify the repository URL:<br> ```install.packages("rattle", repos="http://rattle.togaware.com")```|
|               |**Using Packages / Libraries**    | Once a package is installed, you will still need to call it before using it (*note - no quotes!)*:<br> ```library(readxl)```|
|**Data Import**| **Import CSV**                   |To import column names use ```header = TRUE``` <br>  ```csv_data <- read.table("C:/Users/.../csv_data.csv", sep = ",", header = TRUE)```  |
|               | **Import Delimited**             |To import column names use ```header = TRUE``` <br>  ```delimited_data <- read.table("C:/Users/.../csv_data.csv", sep = ";", header = TRUE)```  |
|               | **Import Excel**                 | ```library(readxl)``` <br> ```excel_data < read_excel("C:/Users/.../excel_data.xlsx", skip = 1, na = "null")``` |
|               | **Import JSON**                  | Importing from JSON is easy using a package like ```jsonlite``` <br> To flatten out Nested data use ```flatten = TRUE```  <br>```library(jsonlite)``` <br>```json_data  <- fromJSON("C:/Users/.../json_data.json", flatten = TRUE)```   |
| | |