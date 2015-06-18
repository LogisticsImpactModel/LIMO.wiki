# LIMO application and modules<a name="top"/>
## Structure of LIMO
In LIMO a layer strucutre is realised.7

View and Functionality
          ↓
       Service
          ↓
 Database access through DAOs

The LIMO application consist of one main project. This project is called [LIMO-parent](#parent) and contains 10 Netbeans module projects.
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
The LIMO-API module is the general Application Interface for LIMO. These general interfaces are describe the implentation of the service layer and the database access layer.
The database access layer contains DAO for each enitity that can be stored in the database. 
On top of this layer is the service layer. It contains for each DAO interface a Service Interface.
An example is that there is an HubDAO that handles all database request related to Hub. On the ServiceLayer there is HubService that should handel all acces to the HubDAO.

[Go back to top](#top)
##<a name="orientDB">LIMO-orientDB</a>
[Go back to top](#top)
##<a name="view">LIMO-view</a>
[Go back to top](#top)
##<a name="dependencyWrapper">LIMO-dependencyWrapper</a>
[Go back to top](#top)
##<a name="domain">LIMO-domain</a>
[Go back to top](#top)
##<a name="service">LIMO-service</a>
[Go back to top](#top)
##<a name="simulation">LIMO-simulation</a>
[Go back to top](#top)
##<a name="externalTrader">LIMO-externalTrader</a>
[Go back to top](#top)
