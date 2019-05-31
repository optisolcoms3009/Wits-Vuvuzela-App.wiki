# Software Architecture and Design

The software architecture which has been identified to be best suited for the Wits Vuvuzela App is the 3-tier Architecture hybrid which also incorporates the Model-View-Controller Design.

This architecture includes the Presentation Tier which has been identified as the User Interface of the application, the Logic Tier which has been identified to be the Firebase API which facilitates the communication between the the App and Firebase and lastly the data tier which has been identified as the data which is stored in the Firebase database.

The Model-View-Controller architectural style exists within the app which is available for view by the client. The Model Layer consists of the classes present in the app which communicate with the database, the View Layer which consists of the layers displayed to the user and the Controller Layer which is responsible for taking user input from the view layer and coordinating how it will be used in the model layer.

## Wits Vuvuzela App Architectural Diagram

![Wits Vuvuzela Architecture](https://user-images.githubusercontent.com/47749200/55683937-d43e9f00-5945-11e9-9058-f99d4d686e66.png)

### COMPONENT VIEW: Wits Vuvuzela Component Diagram
The following diagram provides a representation of the component view of the MVC pattern which is present on the Wits Vuvuzela App. It provides a depiction of the components which work together to realise the functionalities offered by the Wits Vuvuzela Application as well as the interfaces which offer interaction pathways between said components.

![Wits Vuvuzela Component Diagram](https://user-images.githubusercontent.com/47749200/58654671-bf183800-8318-11e9-935b-5147a062f960.png)

### Wits Vuvuzela Application Use Case Diagram
The following diagram provides a representation of the functionality the Wits Vuvuzela App may offer users. It provides a brief overview of how an actor, in this case a reader, may interact with the system as well as showcasing how functionalities are related t each other. Use Cases are further subdivided by Sprint in order to show which use cases were completed in which sprint cycle.

![Wits Vuvuzela Use Case Diagram](https://user-images.githubusercontent.com/47749200/58643824-591fb680-8300-11e9-9b03-b02ce84167da.png)

### PHYSICAL VIEW: Wits Vuvuzela Application Deployment Diagram
The following diagram provides a depiction of the hardware devices active in the implementation of the Wits Vuvuzela App as well as the components which are present on each of these devices.

![Wits Vuvuzela Deployment Diagram](https://user-images.githubusercontent.com/47749200/58655064-980e3600-8319-11e9-9fd1-07c71b785d34.png)

### PROCESS VIEW: Wits Vuvuzela Application Activity Diagram
The following diagram provides a high level overview of the flow on control between actors (in this case an reader, the wits vuvuzela application itself and the Firebase database) as well as the flow of data between these actors. This diagram follows the typical processes involved with the usage of the Wits Vuvuzela Application.

![Wits Vuvuzela Activity Diagram](https://user-images.githubusercontent.com/47749200/58644262-33df7800-8301-11e9-99e5-c41bfe97df2d.png)

### CLASS VIEW: Wits Vuvuzela Application Class Diagram
The following diagram provides a depiction of the various entities which have been identified within the Wits Vuvuzela Application domain as well as the relationships between these entities. 

![Wits Vuvuzela Class Diagram](https://user-images.githubusercontent.com/47749200/58653957-28974700-8317-11e9-85c4-3e7a3df6105d.png)



