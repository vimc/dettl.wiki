As a researcher I can add new data supplied by funders to the database so that they can be used in reporting.

Xiang is a researcher who has been given a set of demographic data for Gabon by GAVI which needs to be tidied and imported into the production database so that it can be used in reports. The data has been given as a set of xls files. 

Xiang creates a new project in montagu-data using the `create_import("gabon-demographic")` function. This creates a new RStudio project as a subdirectory matching the argument name prepended with the date. It also creates a file for each step of the import process and a `run.R` script which ties these together.

Opening the `extract.R` script Xiang can see an empty `extract` function which takes a database connection. He updates the function so that it reads the xls file into a data frame and also runs a SQL query to extract some data as another dataframe. These are returned as 2 items in a list.

Next Xiang opens the `transform.R` script and again has an empty function he needs to complete. He creates other R scripts containing helper functions he will use to transform the data. He adds testthat unit tests for the helper functions he has writes which he verifies work by testing the R project from RStudio. Xiang also wants to use some common functions which he has developed previously. He opens the `run.R` script and adds the required functions  to the `resources` block in the file. He knows that this will make the functions available to the `transform` script. 

Xiang completes the transform script, ensuring that the output is a list of data frames which represents database tables. Xiang wants to check the data import process so far so he runs `extract <- dettl::extract()` and `trans <- dettl::transform()` functions on the directory. In his R session he can look at the output of the transform step to check that the data is sensible and that it conforms to the database schema. 

Satisfied with the extract and transform stages Xiang opens the `test.R` and completes the `test` function. He adds a set of checks to this function which will be run on the database during a transaction to verify that the database update is behaving as expected. As he is expecting the update to add new columns to the `demographic_statistic` table he adds a check that the number of rows increases by 10. He then uses the `dettl::test()` function to ensure that the tests pass.

Xiang now wants to check his import process end to end to ensure that it is working as expected. He runs the import process in dry run mode and can see that the output printed to the console is as he expected and that all the tests pass. 

He pushes his changes to repository ready for the reviewer to check and run on the database.
