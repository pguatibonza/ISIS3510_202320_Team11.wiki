## Repositories
- [Flutter Repository](https://github.com/pguatibonza/ISIS3510_202320_Team11_flutter)
- [Kotlin Repository](https://github.com/isamgalindo/MiCamion2)
- [Backend Repository](https://github.com/pguatibonza/ISIS3510_202320_Team11_Back)

## Design Solutions
### Design decisions and the why behind them
To ensure the application can handle possible connection problems, we've made design choices focusing on an "eventual connectivity" approach. This means incorporating a strategy that involves retries during critical database operations. The goal is to tackle temporary connection issues that might occur. For example, in situations where reports are being generated or trips are being assigned to trailers, the system retries database actions if it encounters an "OperationalError," which signals a potential loss of connection. We've set a specific number of retry attempts and intervals between attempts to re-establish the connection and execute these operations. We made this decision to create a more resilient and strong system that can manage temporary connection problems without immediately failing. The retry mechanism provides a cushion, allowing the system to recover from short-lived network disruptions and continue essential operations. Additionally, logging these issues after exhausting all retries helps developers track and understand these occurrences, providing insights into the frequency and patterns of connection problems. This helps in continuously enhancing the application's ability to handle such issues.

On the other hand, in case that the user looses internet connection when trying to log in, we decided to notify the user of this change of connection status and for error prevention, stop the log in process until the internet connection comes back. This was an easy solution to this common problem, because either the user knows the state of his/her mobile device connection, and there are no processes executed unless the connectivity status changes.

### Scenario 1: Losing Connection When Trying to Log In

Behavior: When a user tries to logging into the app or signing up, the app detects when there is no connection available to internet. Consequently, the apps notifies the user a change of the connection status.

Eventual Connectivity Strategy: when the user has an available connection once again, he/she is redirected to the log in view for continuing with the process. This front-end feature is possible with the use of the ConnectivityManager component.

Here is the code implemented for this feature:

![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/51ef3bde-d5e3-48f3-bc67-5da23be0dc9f)
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/d630c13f-3178-44f5-b95b-29908efe26c4)
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/a024f614-df02-484b-9c27-fb3226085f58)
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/b546451f-5ea9-4180-a85c-8b3e1e0b58ce)

### Scenario 2: Losing Connection When Generating Report

Behavior: When a user tries to generate a report, the backend endpoint is called (/report), triggering the generateReport() function. Subsequently, the function accesses various sub-functions that interact with the database.



Eventual Connectivity Strategy: Retries were implemented as a workaround to sudden connection loss during database interactions within the sub-functions. If a connection issue arises, the function attempts 3 retries before potentially logging the failure and handling it accordingly.

Here's an example of how the getTop3RoutesByPickupAndDropoff() function manages connection loss using retries:

![code](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/87ecffaa-4aa1-4b71-8f29-328471f33371)


### Scenario 3: Losing Connection When Assigning a Trip to a Trailer

Behavior: When a user assigns a trip to a trailer, the corresponding backend endpoint is called, triggering functions that interact with the database for assignments and updates.

Eventual Connectivity Strategy: Similar to Scenario 1, retries were added as a workaround to sudden connection loss during database interactions when assigning a trip to a trailer.

![code3](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/29c16b0a-693a-4343-aed5-a64670938212)


## Functionalities and Design Details

### Features delivered in this Sprint
| # |Name | Description | Screenshot| Feature Type |
|---|---|---|---|---|
| 1 | Registration | The persona inserts his data and authenticates as user(load owner, driver, truck owner). This functionality is connected to the backend |<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/e6d819a4-c8d1-43a1-ab0b-340b0caf3903"> <img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/ddff42f3-4c35-473b-9665-862f9b293d9b">| Allows Users Authentication|
|2 |Login |The user inserts his credentials and can access to the his respective functionalities. This functionality is connected to the backend|<img width="263" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/b906d1cf-bd80-4d5c-b05e-601948f24a3c"> <img width="271" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/ae221741-3484-4fe2-8c81-028811290124">| Allows Users Authentication |
|3|Dark mode |Changes automatically home's theme between light mode and dark mode. If it is between 6 pm and 6 am, dark mode is applied, else is light mode.|<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/d10980f1-462b-4eee-a667-4604c8d67442">|Smart feature.|
|4 |City shown on home |The city where the user is located is shown on home so he can know where his trips can start from|<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/5155aaca-5c50-410b-b564-2c095050c805">|Context aware|
| 5|GPS for localization |The app retrieves via GPS on the phone the exact longitude and latitude of the user in order to be able the city where he is|<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/18dc3b9d-a623-4edd-b7ba-9bcc427e28d3">|Uses one sensor|
| 6 | List Trips | The load owner can see all the historic data of the trips he has created | <img width="216" alt="Screenshot 2023-11-06 at 7 04 14 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/b73bb0e8-567e-474f-a79f-7d8ff8dff342">| * |
| 7 | Create AccessPoint | The load owner creates an accesspoint where the load is going to be picked or dropped  |<img width="205" alt="Screenshot 2023-11-06 at 7 00 00 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/ce9e8301-a7ed-4efd-b123-b371bd1f2d6c">| Context aware |
| 8 | Location | The user can see his location |<img width="215" alt="Screenshot 2023-11-06 at 7 01 42 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/e4c2fc4c-7062-4a71-a95b-51a6dbea1eab">| Sensor |
| 9 | Smart feature : Fill fields of location automatically | The user can see his location |<img width="214" alt="Screenshot 2023-11-06 at 7 02 32 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/a65a7b25-1624-44a0-8559-fa66b15e831e">| * |
| 10 | List trucks for a truck owner | A truck owner can get a list of his trucks, in case that there is a lack of internet connection, then the cached trips will be displayed. The truck owner will be notified when cached data is being shown and when backend data is.  | <img width="347" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/8df62b73-fb56-4bee-a434-d8ad4d2feec4"> <img width="357" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/ea3e7725-b4d4-445b-ab0c-80d31056833e"> | Eventual connectivity and cache management |
| 11 | Create a truck | The truck owner can create a truck. The truck will be created only if he has internet connection. | <img width="347" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/1fdb5530-55dc-4312-bea4-a950045799b1"> | Eventual connectivity. |
| 12 | Trip Detail | The user can see his location | * | * |
| 13 | See location of the pickup and dropoff points | * | * | * |


### BQs for this Sprint
| Implemented in | Type | Question | Rational |
|---|---|---|---|
| Analytics Engine | 1: App's Telemetry | What are the function calls in the backend services that take the longest? | To identify potential bottlenecks or issues in the app that may hinder user experience and require optimization. |
|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)| What are the most common places where loads are picked up? |To identify popular pick-up locations, empowering data-driven decisions for business growth, targeted marketing, and strategic partnerships within high-demand areas|
|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)|What are the most common places where loads are dropped off?|To uncover drop-off patterns, enabling strategic business decisions and partnership opportunities based on market demand and user behavior. |


### Eventual Connectivity Strategies

In our system, the eventual connectivity strategy primarily relied on implementing retry mechanisms for critical database operations to manage and recover from sudden connection losses. This approach specifically focused on scenarios involving the generation of reports and the assignment of trips to trailers. The implemented strategy involved retry attempts at predetermined intervals when connection issues, indicated by the OperationalError, occurred during database interactions. The system automatically initiated these retries to re-establish the connection, ensuring the continuity of essential operations. This general strategy of retry attempts was vital in enabling the system to effectively handle transient connectivity problems, reducing the immediate impact of connection losses and providing a more robust and fault-tolerant system. By employing these retry mechanisms, the system aimed to ensure the smooth functioning of critical processes despite temporary connection disruptions, ultimately improving the user experience and system reliability. Below we will see with details how this strategies were implemented.

For our first eventual connectivity scenario, where the user lost connectivity during the log in process, we use the next components:

The NetworkConnection class in the provided code efficiently monitors changes in internet connectivity in an Android application. It extends LiveData<Boolean>, allowing for reactive observation of connectivity status. The onActive and onInactive methods handle the registration and unregistration of network callbacks based on observer presence. The connectivityManager property accesses the ConnectivityManager service for network monitoring. The connectionCallback method creates a NetworkCallback to respond to network availability and loss events, while the updateNetworkConnection method checks and updates the network connectivity status. For pre-N Android versions, a networkReceiver registers a broadcast receiver to listen for connectivity changes and update the LiveData. 
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/51ef3bde-d5e3-48f3-bc67-5da23be0dc9f)
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/d630c13f-3178-44f5-b95b-29908efe26c4)
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/a024f614-df02-484b-9c27-fb3226085f58)
For implementing it in our MainActivity.kt, we create an instance of the NetworkConnection class, which encapsulates the logic for checking the network connection status. It takes the application context as a parameter, which is typically used for accessing application-level resources. The networkConnection.observe() statement watches the network connection status using a callback or lambda function. We use it for  indicating that the system is listening for changes in the network connection status, and if it changes, it shows a message to the user advicing the change of status connection.
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/b546451f-5ea9-4180-a85c-8b3e1e0b58ce)
Below we can see how the system reacts when the internet connection is lost and the messages it shows to the user to improve the user experience:
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/5dd797bf-0b1f-46f2-abb3-3f3eb31a4713)
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/896aaa70-eae3-4be2-a77d-fe74dab98af5)




### Local Storage Strategies

#### Shared Preferences Package
Shared Preferences, as a local storage strategy in the frontend, allows the persistent storage of simple key-value pairs on the device. It's commonly utilized for retaining small amounts of data like user preferences, settings, or cached information. In our implementation, we utilize Shared Preferences to store user data, enabling its display in the Profile View. Additionally, this tool is employed for storing characteristics during the creation of a load, presenting these details in the final trip information. Leveraging Shared Preferences helps streamline the user experience by storing crucial user information, reducing the need to repeatedly retrieve this data from the backend, especially when creating new trips.
- Flutter : 
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/69604116/8efb4843-b4fc-44f1-a7e5-d552ec422061)
- Kotlin: 
!['CodeSnap Editor Login](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/74e3ca93-d9fb-48ff-bbb3-a63ab471fbcb)
![Profile View](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/f5fcafca-95f9-4ff4-bfe3-1f952ab9a9a4)


### Multi-threading Strategies

#### Concurrency Design Pattern
For multithreading techniques we used the concurrency design pattern. In the case of Kotlin, we used coroutines and its libraries. The way we used them was to create a coroutine apart from the main “thread” to do the long tasks while using the main thread to let the user know that something is going on in the back and that he has to wait or that he can keep using the app while something is being fetched. This is used in the authentication: while the main thread displays a loading screen, the coroutine goes to the back to authenticate the user. It is also used to fetch the Load Owner trips without stopping the main thread.

In the case of Flutter, multithreading strategies are utilized in various parts of the application. First and foremost, it is used for connecting to the backend, which can be divided into several occasions. Initially, it is employed during the authentication process. When a user logs in, it checks and retrieves the corresponding token.

![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/69604116/387e4c6d-bb6c-4519-ba7f-44319ffe79fb)


Subsequently, the application employs multithreading when accessing information about trips displayed on the home screen for the "load owner." Similarly, when creating a new trip, there are two stages involved. First, a point of access needs to be created, which includes two multithreading strategies. The first strategy involves mapping the user's location and converting it into an address, while the second one is responsible for posting the point of access to the backend. The second stage involves posting cargo information to finally create the trip.

![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/69604116/b2987e52-5317-49f5-8aea-4040008012a5)


Lastly, in the trip detail view, it is necessary to display the locations of both the pickup and drop-off points on a map using Google services. To ensure that the information is displayed seamlessly and the screen doesn't wait for Google services' responses, multithreading strategies are employed to enhance the user experience.

![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/69604116/ecb735d0-ac10-48fd-bcb9-5f80e93b782e)



### Caching Strategies

#### Cache Manager Package
Regarding caching strategies in the frontend, our approach involves using a package, such as Cache Manager, which allows us to store and manage data efficiently. Initially, we check for the existence of the 'trips' file in the cache. If this file is null and already synchronized, indicating a lack of cached data, we then retrieve the necessary information from the backend. Upon receiving the data from the backend, it's stored asynchronously in the cache with the 'trips' key. Subsequently, when this key is not empty, the file content is read as a string and then processed to display the relevant information to the 'load owner'. This caching method helps streamline data retrieval and display, optimizing the user experience by reducing backend calls when cached data is available.
Flutter: 
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/69604116/d9b8243f-479e-489a-b6ab-a99172ac237b)


## Ethics

https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/7e852770-5918-4028-8171-85b9f5a700d5

