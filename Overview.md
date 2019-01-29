### Overview

![flowchart](https://github.com/vimc/dettl/blob/master/images/dettlFlowchard.png)

The goal of the repository is to provide a way for making data ingestion easier, more testable and more robust. We aim to that by employing an ETL (extract, transform, load) like workflow. Extract, transform, test and load. This will enable developers of import to separate their code into separate sections. They will be able to test at each stage of the process including defining a suite of acceptance tests that the data upload should conform to.

**Extract** - Step accesses any required data from the relevant sources (local files or DB queries). The read data can be verified by running set of tests after this step has complete. Data will be output as a list of data frames. Expect that in future reading from local files can be generated automatically.

**Transform** - Step is responsible for turning the extracted data into a format matching the database schema. This will be a list of data frames, each data frame representing a table in the database to be updated. The code which does the transform can be unit tested in the package it is written in. We can automatically test that the output from the transform conforms to the database schema.

**Test** - A suite of acceptance tests which the DB update must satisfy. Expect we run a query before doing the update. Then run the update in a transaction, run the test query again and check that the differences satisfy the test. For example we can then check things like the updated has added 10 rows etc.

**Load** - Step is responsible for actually loading the transformed data into the database. Expect this will be a set of update queries which get run on the database.

You will be able to run steps individually or run the process up to a certain step. Meaning you can run the extract and transform against a read only version of the DB and can check that the output of the transform looks good.