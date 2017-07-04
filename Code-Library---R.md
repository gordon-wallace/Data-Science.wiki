Welcome to the Data-Science wiki!


| Action  | R |
| ------------- | ------------- |
| **Installing Packages from CRAN**| One of the features of R is that whatever you are wanting to do, it is likely someone has already written a package that makes it easier. These are all hosted on [CRAN](https://cran.r-project.org/web/views/) and can be downloaded and installed by :<br> ```install.packages("readxl")```<br> If there are problems with the download, you can specify the URL:<br> ```install.packages("rattle", repos="http://rattle.togaware.com")```|
|**Using Packages / Libraries**| Once a package is installed, you will still need to call it before using it (*note - no quotes!)*:<br> ```library(readxl)```|
| **Import CSV**  | ```csv_data <- read.table("C:/Users/.../csv_data.csv", sep = ",", header = TRUE)```  |
| **Import Excel**  | ```library(readxl)``` <br> ```excel_data < read_excel("C:/Users/.../excel_data.xlsx", skip = 1, na = "null")``` |
| **Import JSON** | Importing from JSON is easy using a package like ```jsonlite``` flatten = TRUE flattens out Nested data <br>```library(jsonlite)``` <br>```json_data  <- fromJSON("C:/Users/.../json_data.json", flatten = TRUE)```   |