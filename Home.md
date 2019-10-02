Welcome to the showcase-app wiki!


## organization on github
https://github.com/darc-blue-book

Possibly replaced by a different orga for the Hackaton

## Azure subscription
https://portal.azure.com/#@csabameszarosyahoocom.onmicrosoft.com/resource/subscriptions/ee46e542-fbff-4bf1-9ef3-5b280952c252/overview

This shall be replaced by the subscription from the Hackaton.


## jHipster
https://spring.io/blog/2015/02/10/introducing-jhipster

ON developing react and boot in jHipster
https://github.com/jhipster/jhipster-sample-app-react

The properties of the backend spring boot
https://www.jhipster.tech/common-application-properties/


The presets used when generating the application
```
? Which *type* of application would you like to create? Monolithic application (recommended for simple projects)
? What is the base name of your application? bluebook
? What is your default Java package name? showcase.bluebook
? Do you want to use the JHipster Registry to configure, monitor and scale your application? No
? Which *type* of authentication would you like to use? JWT authentication (stateless, with a token)
? Which *type* of database would you like to use? MongoDB
? Do you want to use the Spring cache abstraction? No - Warning, when using an SQL database, this will disable the Hibernate 2nd level cache!
? Would you like to use Maven or Gradle for building the backend? Maven
? Which other technologies would you like to use? (Press <space> to select, <a> to toggle all, <i> to invert selection)
? Which *Framework* would you like to use for the client? React
? Would you like to use a Bootswatch theme (https://bootswatch.com/)? Cerulean
? Choose a Bootswatch variant navbar theme (https://bootswatch.com/)? Dark
? Would you like to enable internationalization support? No
? Besides JUnit and Jest, which testing frameworks would you like to use? (Press <space> to select, <a> to toggle all, <i> to invert selection)
? Would you like to install other generators from the JHipster Marketplace? No
```

## The database
Mongo DB hosted on Azure Cosmos
* https://docs.microsoft.com/en-us/java/azure/spring-framework/configure-spring-data-mongodb-with-cosmos-db?view=azure-java-stable
* https://www.jhipster.tech/using-mongodb/
* dev is accessing the mongo database on the Azure subscription on 
https://portal.azure.com/#@csabameszarosyahoocom.onmicrosoft.com/resource/subscriptions/ee46e542-fbff-4bf1-9ef3-5b280952c252/resourceGroups/WithDB/providers/Microsoft.DocumentDb/databaseAccounts/abax-cosmos-account/overview

## The backend
Spring boot 2.1 service with Spring Security for React access

## Web Frontend
https://www.jhipster.tech/using-react/

## The editor
https://www.primefaces.org/primereact/#/editor

Generates html document, which can be saved in the mongo db.

