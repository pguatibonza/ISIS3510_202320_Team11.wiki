## Repositories
- [Flutter Repository](https://github.com/pguatibonza/ISIS3510_202320_Team11_flutter)
- [Kotlin Repository](https://github.com/isamgalindo/MiCamion2)
- [Backend Repository](https://github.com/pguatibonza/ISIS3510_202320_Team11_Back)

## Business questions to implement

### BQ as feature in the app

| ID | Implemented in | Type | Question | Rational |
|---|---|---|---|---|
|3| App as a feature | 2 - Direct user experience improvement | Which city is the load owner located at ? | To efficiently match transporters with users, reducing wait times and optimizing the transportation process. |
|10|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)|What are the top 3 cargo types transported in the last month?|To gain insights into market trends and preferences, which can guide business strategies and partnerships.|
|11|Analytics Engine|4. Benefits from Data|What are the most preferred truck brands among truck drivers?|To better understand driver preferences, which can inform promotions and recommendations for truck owners partnering with truck factories, we can explore opportunities to generate additional income for the app.|
|13|Analytics Engine|5 (1. Feature analysis/ 4. Benefits from Data)|Which routes have the highest demand for cargo transportation in the past three months?|Understanding the most popular routes can help in optimizing the allocation of resources, planning for future expansions, and potentially offering discounts or promotions to stimulate business in less popular areas.|


## Analytics Pipeline
![sprint2-diagrama](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/aa35b0b0-e77c-4e52-875f-602d3cc24a2c)

### Data Source Layer:
Our dynamic data source primarily stems from real-time user interactions within our mobile application. Each time the app communicates with our backend, whether it's for data retrieval or submission, it taps into the API. Meanwhile, all enduring data, which includes user profiles, app settings, and historical records, finds its residence in SQLite databases, ensuring swift and seamless access.

### Ingestion and Integration Layer:
At the moment, our data ingestion mechanism requires manual initiation. This is achieved by sending a POST request to our designated /api/report endpoint. Recognizing the limitations of this manual approach, we're actively researching ways to upgrade this process. One promising avenue is leveraging a cloud-based solution like Cloud Scheduler, which would automate these data ingestion tasks and reduce potential human error.

### Storage Layer:
While embarking on development tasks, SQLite databases serve as our cornerstone for data storage. Their lightweight structure and reliability make them an excellent choice for local testing and preliminary data handling.

### Processing/Computation Layer:
Our data analytics prowess is centralized within the /api/report endpoint of our Django backend. This intricate component shoulders the responsibility of data extraction, processing, and eventual report formation. It's engineered to efficiently sift through our SQLite database, execute sophisticated data algorithms, and curate insightful reports that capture the essence of our data.

### Presentation Layer:
The culmination of our intricate data processing is elegantly presented to our user base via email communications. These timely emails, dispatched using the robust SMTP protocol, not only encompass the crafted reports but also highlight the timestamp of their creation, ensuring users are always updated with the latest insights.

### Prospective Enhancements:

* Transition to Cloud Paradigms: By adopting cloud-driven storage and database solutions, we stand to gain unparalleled scalability and bolstered data integrity. This migration would also fortify our data security protocols and guarantee seamless data access, irrespective of traffic surges.
* Revolutionize Report Generation: Tapping into cloud-centric data processing platforms, such as AWS Lambda or Google Cloud Functions, would profoundly transform our report generation processes. This shift promises efficiency, accuracy, and a notable reduction in manual oversight.
* Introduce Interactive Visualization Tools: Elevating our user engagement, the introduction of dynamic dashboards or visualization platforms would grant users the autonomy to delve into the reports. Such tools would facilitate interactive data exploration, enabling users to derive richer, more personalized insights from our amassed data.

## UML diagram

![Clase UML](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/69604116/95af1cae-54d2-43d0-ba99-51534414cd91)

## Architectural design 
![Clase UML - ArchitecturalDesign](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/69604116/55f8af8f-b475-4e9e-8777-5d9f19c3527c)

#### Singleton Pattern 
The Singleton pattern ensures that there is only one instance of the class in the entire application. This centralized control can be beneficial for managing resources, configuration settings, or any global state. Since there is only one instance, it provides a global point of access to that instance. This is useful when a single object needs to coordinate actions across the system or when a common resource needs to be shared among multiple parts of the program. In our architecture, the singleton pattern is useful to manage the authentication services in the controller and the API to access the location services.

#### MVC
MVC enforces a clear separation of concerns, dividing the application into three interconnected components: Model, View, and Controller. This separation makes the codebase more modular, easier to understand, and maintain. MVC promotes several attribute requirements, like modularity, scalability, Maintainability, Testability,etc. The pattern ensures an organized codebase, making it easy to navigate, and allows for user interface updates without affecting the underlying logic. Adaptability to change is a key feature, and MVC is compatible with various platforms, making it suitable for different types of applications. Therefore, we used this pattern to ensure that all the non-functional requirements are accomplished.

#### Observer
 In summary, the Observer pattern facilitates the creation of systems where objects can dynamically subscribe to and receive updates about changes in another object. It promotes flexibility, maintainability, and decoupling in software architectures. We use the observer pattern in our code to notify users(load owners, drivers and truck owners) the status of the trip. Besides, the observer pattern is used to change the design of the app to dark mode. As soon as the phone reaches 6:00 pm (night), the observer notifies the controller, and it changes the light theme of the page to dark theme. The observer also notifies when it is 6:00 am (day), so the controller changes the theme again.

## Implemented Features

| # |Name | Description | Screenshot| Feature Type |
|---|---|---|---|---|
| 1 | Registration | The persona inserts his data and authenticates as user(load owner, driver, truck owner). This functionality is connected to the backend |<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/e6d819a4-c8d1-43a1-ab0b-340b0caf3903"> <img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/ddff42f3-4c35-473b-9665-862f9b293d9b">| Allows Users Authentication|
|2 |Login |The user inserts his credentials and can access to the his respective functionalities. This functionality is connected to the backend|<img width="263" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/b906d1cf-bd80-4d5c-b05e-601948f24a3c"> <img width="271" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/ae221741-3484-4fe2-8c81-028811290124">| Allows Users Authentication |
|3|Dark mode |Changes automatically home's theme between light mode and dark mode. If it is between 6 pm and 6 am, dark mode is applied, else is light mode.|<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/d10980f1-462b-4eee-a667-4604c8d67442">|Smart feature.|
|4 |City shown on home |The city where the user is located is shown on home so he can know where his trips can start from|<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/5155aaca-5c50-410b-b564-2c095050c805">|Context aware|
| 5|GPS for localization |The app retrieves via GPS on the phone the exact longitude and latitude of the user in order to be able the city where he is|
<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/18dc3b9d-a623-4edd-b7ba-9bcc427e28d3">|Uses one sensor|

| |List Trips |The load owner can see all the historic data of the trips he has created|---||
|| Create AccessPoint |The load owner creates an accesspoint where the load is going to be picked or dropped ||Context aware|
| |Location |The user can see his location |---|Sensor|


### Ethics

https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/34f6bf7a-79e8-456d-b036-842060a4224b


