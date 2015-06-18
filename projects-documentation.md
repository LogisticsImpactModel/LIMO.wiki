# LIMO application and modules<a name="top"/>
## Structure of LIMO
The LIMO application contains of three layers. In Fig1 you can see layers and the hirachice of the layers.
```
View and Functionality(VFL)
          ↓
       Service(SL)
          ↓
 Database access through DAOs(DAL)
```
Fig1: LIMO layers

The lowest layer is the Database access layer(DAL). It provides DAOs which provides access methods like select, delete, add and update entries.

In Figure 1 you can see that the Service layer is on top of the Database access layer. It is responsible for the communication between Database access layer and the view and functionality layer.
All request form the view to acces the database are handled by a Service implementation. For each DAO there is a service class.
In which extra functionality is added e.g. notify user that deletion of entity was successfull.
## LIMO projects
The LIMO application consist of one Maven POM project. This project is called [LIMO-parent](#parent) and defines 10 Netbeans module projects as its modules.
This modules are:
- [LIMO-branding](#branding)
- [LIMO-app](#app)
- [LIMO-API](#API)
- [LIMO-orientDB](#orientDB)
- [LIMO-view](#view)
- [LIMO-dependencyWrapper](#dependencyWrapper)
- [LIMO-domain](#domain)
- [LIMO-service](#service)
- [LIMO-simulation](#simulation)
- [LIMO-externalTrader](#externalTrader)

##<a name="parent">LIMO-parent</a>
The parent projects is a Maven Pom Project. That means it contains only a POM file which provides all information of the project. Beyond, that it define all child projects as modules. With that, all modules can be build by building the child projects.

[Go back to top](#top)
##<a name="branding">LIMO-branding</a>
Logicless module providing branding (e.g. the splash screen). Standard module for a NetBeans platform application.

[Go back to top](#top)
##<a name="app">LIMO-app</a>
Standart module for Maven based Netbeans Platfrom projects. This project is used to run the application. It loads on start all other modules.

[Go back to top](#top)
##<a name="API">LIMO-API</a>
The LIMO-API module is the general Application Interface for LIMO. These general interfaces describe the design of the service layer and the database access layer.
The database access layer contains DAO for each enitity that can be stored in the database. These DAOs are defined by the api project. For exmaple there is a HubDAO.
In addition to that, the api project contains the definition of the Service classes.

[Go back to top](#top)
##<a name="orientDB">LIMO-orientDB</a>
The orientDB projects is the implementation of the database access layers. In this projects all DAO interfaces from the LIMO-API project are implemented.
Beyond that, it contains a class which handles the creation and closing of database connection. The current implemented connector use OrientDB as database.

[Go back to top](#top)
##<a name="view">LIMO-view</a>
The View project and the Simulation project are the implementation of the View and Functionality Layer. It contains Netbeans specific GUI implementation like Wizard. Additonaly, it provides most parts of the functionality of LIMO. With this project new hubs, legs, supply chain etc. can be created and displayed in a GUI.

[Go back to top](#top)
##<a name="dependencyWrapper">LIMO-dependencyWrapper</a>
The dependencyWrapper is used to share the same jar file for dependencies between modules. If you add a dependency to two modules directly, Maven will add a jar for the dependecy to each module. This can cause problems when sharing objects between modules that are manipulated at runtime, as is done by OrientDB. To be able to share a dependency, its packages need to be declared public in the POM file.

[Go back to top](#top)
##<a name="domain">LIMO-domain</a>
The domain projects contains all domain specific objects from the LIMO application. These objects are used to create a supply chain.
 For example there are implementations for Hub, different Legs, distrubution possibilities,etc. 

[Go back to top](#top)
##<a name="service">LIMO-service</a>
The service projects is the implementation of the Service Layer. All classes are implementation of the service interface which were defined in the API project. 

[Go back to top](#top)
##<a name="simulation">LIMO-simulation</a>
The simulation project is the scecond part of the GUI and Functionality layer implementation. In the project the simulation of one or more supplied changes is implemented.

[Go back to top](#top)
##<a name="externalTrader">LIMO-externalTrader</a>
The external project contains a CSV and a JSON exporter implementation. Moreover, it contains a JSON importer implementation. 
[Go back to top](#top)

