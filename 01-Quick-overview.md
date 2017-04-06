## Technical requirements
* Java 8.111
* Docker (optional)

## The factory structure
This has been developed with IntelliJ, but your could use Eclipse.<br>
The tests and the libs are in a Test folder `java/com/fanaticaltest/test_factory_demo`. So you could have your main in a Java folder. But ideally, you should have in a separate project.

### Root of the Test folder
CukesRunner.java : Is the glue for Cucumber and the test entry point

### "api" folder
Are the commun function used to interact with the api.

### "cucumber" folder
Is the implementation of each steps defines in the cucumber file.

### "lib" folder
There are severals library that handles the main features: 
* BasePage.java : Is a Selenium helper.
* LogTest.java : Allows to record the test result in a database. The service is also availble in github FataticalTest/ft-test-log.
* Property.java : manages the application properties.
* RestApi.java : is a RestAssured helper.
* Stats.java : handles the statistic per scenario.
* Tags.java : handles the cucumber tags.

### "page" folder
Are the commun function used to interact with the HTML page


