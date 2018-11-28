## High-Level Architecture Overview

![rfid-clone-inspector](https://user-images.githubusercontent.com/43246330/49175834-5dfbb180-f341-11e8-8ae5-73f056726a87.png)

## CORE
Core is the building blocks not specific to any domain or technology, containing generic building blocks like lists, case classes and actors. It will never include technological concepts, e.g. REST or databases.

### DOMAIN (COMMON)
Domain is where all business logic resides with classes and methods named using the ubiquitous language for the domain. By controlling the domain through the API and putting all business logic into the domain the application becomes portable, all technical bits can be extracted without losing any business logic.

### NOTIFIER
Notifier is responsible for communication with other applications following the [Observer pattern](https://dzone.com/articles/observer-pattern-java).

### LOCATOR
Responsible for locating a device (RFID panel), but also measuring distances between two device locations.

### CLONE DETECTION
Responsible for measuring a probability that a cloned card usage card has occurred. Potential use of AI/machine learning algorithms and building a knowledge base. Uses LOCATOR for locating a device and finding other access request that have occurred outside probable(humanly possible) distance. If a cloned card usage probability is high, a notification is sent to other applications using a NOTIFIER.

### RESTAPI
RESTAPI acts as the entry point to the domain, using terms and objects from the domain. The API should only expose immutable objects to prevent developers from using the exposed objects to gain access to the underlying domain, thus manipulating the domain. The API is were we would often start writing code, a method as a skeleton with a high level functional test around it, thereafter adding logic to make the tests pass thus driving the implementation of the domain.

### JAVASCRIPT UI
Trend Analysis over time, Outlier Detection, Visualization of the working solution through a UI.

references:[https://www.infoq.com/news/2014/10/ddd-onion-architecture](https://www.infoq.com/news/2014/10/ddd-onion-architecture) 
## Deployment
 
