## System Architecture  

![System Architecture](https://i.ibb.co/QdwRjdz/architecture.png)

Architecturally, the application consists of two backend databases running on the MariaDB platform. All data surrounding user account access and authentication will be stored in a separate database. All application and housing related data is stored in a further database.

## Code Architecture  

![Application Archtecture](https://i.ibb.co/PQbGmXg/code-architecture.png)  

The above application architecture should be adhered to for the OpenHouse.Core.Web module

### View Layer

All presentation of user interface will be handled by the view layer, which will return data from the model as identified in the controllers.

### Controller Layer 

The controller layer will call the methods defined by the interfaces for the service layer to collate the necessary data for each view, as well as handle routing to make available the required actions at each HTTP request type to provide the current view. 

### Interface Layer 

The interface layer will define a list of operations to be accessed and referenced in the controller level using dependency injection. By only referencing an interface layer in the controller level itself, this will implement the dependency inversion principle of software design, increasing the maintainability of the code base.

### Service Layer 

This service layer will implement all interfaces identified in the interface layer. This layer will define the business logic for the application in order to retrieve data using a data context class, as well as providing all other relevant system operations. Using this layer will provide a benefit of decoupling the business logic of the application from the web application itself. This ensures any back end or business logic changes are only required at this level, making them independent of the web application itself.

### Data Context & Model 

The Data context and model layer is implemented using [Entity Framework Core 3.1](https://docs.microsoft.com/en-us/ef/core/). This layer is used solely to define model classes and perform database interactions. This should remain separate from the main web application in a class library.
