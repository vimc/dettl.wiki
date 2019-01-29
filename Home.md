### Data extract, transform, test and load

* [Overview](overview)
* [Usage](usage) move into README, vignettes etc. when appropriate
* Steps
   * [Extract](extract)
   * [Transform](transform)
   * [Test](test)
   * [Load](load)
* Features
   * [First cut ETL process](etlProcess)
   * Transform step automatically ensures output conforms to DB schema
   * Process can be run up to a certain point
   * Output from extract step can be tested
   * Files for end-to-end process can be automatically generated
   * Extract data from local files step can be automatically generated
   * Process can be rolled back
   * Tests can be written in a DSL