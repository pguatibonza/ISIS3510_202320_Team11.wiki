## Repositories
- [Flutter Repository](https://github.com/pguatibonza/ISIS3510_202320_Team11_flutter)
- [Kotlin Repository](https://github.com/isamgalindo/MiCamion2)
- [Backend Repository](https://github.com/pguatibonza/ISIS3510_202320_Team11_Back)

## Value proposition
"Revolutionizing Colombian Logistics! Our platform bridges the logistical gap by connecting cargo transporters directly with those in need of goods distribution. In addition to our digital space that facilitates seamless coordination between distributing companies, traders, and cargo-carrying vehicle owners and drivers, we've introduced offline features to cater to remote areas where trucks often operate. Our system ensures efficient runtime even on limited hardware phones, making it accessible to all. Companies can effortlessly match with ideal cargo transporters, while vehicle owners enjoy a plethora of tailored job opportunities. But that's not all – we've incorporated a robust analytics engine that enables us to understand user behavior, providing personalized benefits and forming strategic alliances with other companies. Experience the future of Colombian commerce with our innovative, efficient, and safe logistics solution. Dive into a logistics revolution today!"

## Micro-optimization strategies implementation within the app


### Use of 'Const' in constant variables to reconstruct less of  the widget tree during a rebuild

Using const for widgets and variables that do not change state is a good practice in Flutter. This helps the framework to reconstruct less of the widget tree during a rebuild, which can lead to performance improvements, particularly in reducing the workload of the garbage collector.

**Scenario:** 

The truck owner starts their journey on the Home page of the application, and from there, they decide to navigate to the "Manage your trucks" section. In this section, they can see a list of their trucks, which includes one that is currently in transit.

With a specific interest in the truck that's on the move, the truck owner selects that particular truck's card, leading them to the dedicated "Truck Details" page.

Inside the "Truck Details" page, they encounter a tab bar that offers three distinct options. The first option provides real-time updates and information about the truck's ongoing trip. The second option grants access to comprehensive details about the truck itself, such as its specifications. Finally, the third option enables them to review the history of past trips, giving insights into the truck's performance over time.

<img width="357" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/acbe1421-98a1-45fc-b0d5-b0a3a1bab9e8"> <img width="357" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/96e647f6-ed9c-4ad6-b8bc-63fef8be0fd7">

**Current state of the implementation:** 

In the application, many of the variables, widgets, and operations that remain static and unchanged over time are not designated as constant variables. This omission places an additional burden on the garbage collector, as it must deal with non-constant elements, thereby prolonging the process of reconstructing the widget tree during a rebuild. This occurs each time the user toggles between pages in the tab bar, resulting in increased app load times and potentially affecting overall performance.

**Profiler showcasing the current state of this scenario:**

_Memory:_

<img width="1467" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/3c25585d-c88a-4f7e-af9a-a038021de39f">

_Performance:_

<img width="1468" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/0b09f3b0-a36c-476a-b289-ca8ca844d828">

**Profiler showcasing the state of the app with the micro-optimization strategy implementation:**

_Memory:_

<img width="1461" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/a10b8fcc-2dee-49b9-82aa-44679b981ac7">

_Performance:_

<img width="1467" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/3619de45-18db-4afa-931f-c5ef6fe71f9e">

**Analysis of the results:**

_Memory Usage Analysis_

Before Optimization:

* Fewer blue dots in the memory usage graph, which represent garbage collector (GC) events.

After Optimization:

* An increased frequency of blue dots, indicating more frequent GC events.

Interpretation:

The increased GC activity post-optimization suggests that the application is creating fewer long-lived objects. By marking widgets and variables as const, these objects become compile-time constants. This means they are instantiated once and shared across rebuilds, rather than being recreated each time the widget rebuilds.

As a result, there's less memory allocation for short-lived objects, leading to more frequent but smaller GC events. This indicates an efficient use of memory, reducing potential memory leaks and improving overall memory management within the app.


_Performance Analysis_

Before Optimization:

* Presence of tall orange columns in the performance graph, indicating frames that took longer to render.

After Optimization:

* Reduced height and number of orange columns, suggesting improved frame rendering times.

Interpretation:

The orange columns in Flutter's performance graph represent the time taken to render each frame. Tall columns indicate frames that are taking longer, potentially leading to jank or stutter in animations.

By converting widgets to const where applicable, you reduce the need for the framework to rebuild these widgets. This leads to less work during the frame rendering process, allowing the application to maintain a more consistent frame rate close to the ideal 60 frames per second.

The reduction in tall orange columns post-optimization indicates that more frames are being rendered within the 16ms threshold, aligning with the 60Hz refresh rate of most screens. This contributes to smoother animations and an overall more responsive UI.

_**Concluding Remarks**_

This analysis demonstrates the effectiveness of using const in Flutter for both memory management and rendering performance. By reducing the need for frequent widget rebuilds and minimizing memory allocation for short-lived objects, the application becomes more efficient and provides a smoother user experience. Such optimizations are crucial, especially for applications with complex UIs and frequent widget updates.


### Changing Unnecessary Stateful Widgets to Stateless Widgets

This is a valuable optimization. Stateless widgets are less resource-intensive than stateful widgets because they don't maintain a state object. If a widget's UI depends only on its configuration and the BuildContext, it should be stateless. This change can improve the performance of your app, particularly in terms of memory usage and widget rebuild efficiency.

In Flutter development, choosing between a StatefulWidget and a StatelessWidget is critical for app performance. While StatefulWidget is essential for widgets that change state, StatelessWidget is more efficient for widgets that don't require mutable state.

**Scenario:**
In the app's "Truck Details" page, the truck owner navigates through different tabs to access various information about their trucks. This page initially uses StatefulWidget for tabs that do not require state changes, specifically the "Truck Information" tab where static details about the truck are displayed.

<img width="357" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/7bb5a84b-ca0d-4d5e-b766-95e21d9317bc">

**Current Implementation Challenges:**
Using StatefulWidget for static content, like in the "Truck Information" tab, leads to unnecessary overhead. Each stateful widget maintains a state object, which consumes more memory and processing resources. Additionally, it can lead to redundant rebuilds of the widget tree whenever the state changes or the widget needs to be redrawn, even if the content is static.

**Optimization Strategy:**
Convert stateful widgets that do not require a mutable state to stateless widgets. For instance, the "Truck Information" tab, which presents static data, can be converted to a StatelessWidget. This change reduces the overhead of state management and minimizes unnecessary widget rebuilds.

**Profiler showcasing the current state of this scenario:**

_Performance:_

<img width="1467" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/1920a4ad-b384-4dcd-9ec7-9bf30a71ad03">

**Profiler showcasing the state of the app with the micro-optimization strategy implementation:**

_Performance:_

<img width="1461" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/950b4383-8a33-4cad-a10e-9fd29db34f7d">

**Analysis of the results:**

_Profiler Observations After Optimization:_

A noticeable reduction in the height of the frame-rendering columns in the performance graph, indicating shorter frame rendering times.
The red shader compilation columns started earlier, suggesting more efficient compilation and rendering processes.

_Interpretation:_

The reduced height of frame-rendering columns post-optimization suggests that the app now renders frames more efficiently. This improvement is likely due to the decreased workload on the framework in managing stateless widgets compared to stateful ones, especially when dealing with static content.

The earlier appearance of shader compilation columns indicates that shaders are being compiled sooner in the app's lifecycle. This earlier compilation contributes to a smoother initial rendering experience, as shaders are prepared in advance for the upcoming rendering tasks.

Overall, these changes contribute to a smoother and more responsive user interface, particularly in sections of the app with static content.

_Conclusion:_

This optimization demonstrates the importance of selecting the appropriate widget type based on the content's nature. By utilizing StatelessWidget for static content, the app benefits from reduced resource usage, optimized frame rendering times, and a more efficient initial loading process. This approach not only enhances the app's performance but also aligns with best practices in Flutter development for creating more maintainable and efficient applications

### Efficient List Building in ListView.builder

**Background:**

Efficient list building in Flutter applications, especially when dealing with dynamic and potentially large datasets, is crucial for maintaining smooth performance and responsiveness. The ListView.builder widget is designed to build list items lazily, only constructing the widgets that are currently visible on the screen. However, further optimizations can be applied to enhance its efficiency.

**Scenario:**

In the "Truck History" page of the app, the truck owner views a history of trips, each represented as a card in a list. This list is dynamically loaded and can potentially contain a significant number of trip records, making efficient list rendering important for app performance.

<img width="357" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/27fdab87-643e-481e-9c44-62cb8f882fc8">

**Profiler Observations Before Optimization:**
Before applying optimizations, the profiler might show longer frame rendering times or increased memory usage during the scrolling and loading of the list, indicating inefficiencies in handling large lists or complex list items.

<img width="1469" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/c400f6e9-d88a-44d2-90f7-a530b4e8499c">

**Optimization Strategy:**

* Efficient List Item Building: Ensuring that the build method of each list item (TruckHistoryCard) is optimized for performance, with minimal complexity and nested widgets.

* Key Usage in List Items: Implementing ValueKey for list items, especially if the list is dynamic. This helps Flutter efficiently identify which items have changed and need to be rebuilt, thus optimizing the rendering process.

* Reduced Placeholder Overhead: Replacing generic Container widgets with SizedBox.shrink() for list items with missing data, reducing the overhead of rendering unnecessary widgets.

**Expected Benefits:**

* Enhanced Scrolling Performance: Smoother and more responsive scrolling experience, especially with large lists.

* Optimized Memory and CPU Usage: Reduced memory footprint and CPU usage due to efficient rendering of list items and minimal widget rebuilds.

* Improved Frame Rendering Time: More consistent frame rendering times, as indicated by shorter frame time spikes in the performance graph.

**Profiler Observations After Optimization:**

* A visible reduction in CPU spikes during list scrolling and loading.

* Shorter frame rendering time spikes, indicating more efficient frame rendering.

* Average PFS passed from 36 FPS to 44 FPS.

<img width="1458" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/258cba06-5691-4ccd-8f46-c0cd3d4e9f8b">

**Conclusion:**

The application of efficient list building strategies in ListView.builder significantly contributes to the overall performance of the app, particularly in sections where large lists of data are displayed. This approach aligns with best practices in Flutter development, emphasizing the importance of efficient rendering techniques and thoughtful widget construction for dynamic content. The resultant performance improvements not only enhance the user experience but also contribute to a more resource-efficient application.

* Current App state: 

When starting the app, we can se the next app performance within the memory usage. In here we can see how from all the attributes that can consume memory, the strongest one is the code, where we can identify that the app when beginning needs to compile must of the code.
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/de304889-e8ac-4d35-8ff8-37b6ec88e650)

Another important aspect to treat is the CPU enhancement within the application startoff. In here we can see the amount of resources the app uses when starting up in our device.

![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/d42adac1-4291-412f-8ec1-d3c5da218301)

Lastly, but not less important, we can also review the app´s energy consume, where we can analyze how the app uses a low energy consume within its startup. This a good signal that our app doesn´t consumes most of the device´s energy, so that the user can use it in the background with some other apps, and having no problems: 

![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/ac197b9e-caca-4ad7-a42a-bfce653b1aed)

* viewBinding Property implementation: 

The 'viewBinding' property in Android, when enabled, leverages the View Binding feature to improve app performance and code efficiency. It makes better the app by generating type safety, where it generates a binding class for each XML layout file in ourproject. This binding class contains direct references to all the views with proper types. This eliminates the need for manual type casting that is often required when using findViewById. As a result, the code becomes more type-safe, reducing the chances of runtime errors.

In the other hand, Since View Binding generates direct references to views, there is no need to check for null values, as opposed to findViewById, which can return null if the view is not found. View Binding eliminates the possibility of null pointer exceptions related to view references. 

In addition,  it enhances code readability by providing a more concise and clear syntax for accessing views. Instead of using verbose findViewById calls, we can directly reference views using the generated binding class, making the code more readable and maintainable. However, View Binding can also perform compile-time checks to ensure that our layout references are valid. This means that if we make a typo or reference a non-existing view in your layout, the build process will fail, providing early feedback on potential issues. Also,this can contribute to more efficient CPU usage during the development process.

Talking about memory usage, View Binding reduces the amount of boilerplate code needed for view initialization. This reduction in code can lead to lower memory consumption, especially in larger projects with numerous layout files. The null safety property also affects this attribute. The energy consumption is affected by the efficient View Access,  potentially reducing the energy consumption associated with view initialization and rendering. Also, the type safety offered by View Binding ensures that the correct types are used when accessing views. This can prevent type-related errors at runtime, contributing to a more stable and energy-efficient application. This is how we implement this property in our build.gradle file: 

![binding](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/74050ab1-8956-4332-bafe-f66ace11ced4)

* After viewBinding implementation:

<img width="646" alt="pantalla 2023-12-04 235910" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/35320b90-998f-45c9-b07a-ed0eec7fea0e">



## Functionalities and Design Details

### Features delivered in this Sprint
|Sprint| # |Name | Description | Screenshot| Feature Type |
|---|---|---|---|---|---|
|2| 1 | Registration | The persona inserts his data and authenticates as user(load owner, driver, truck owner). This functionality is connected to the backend |<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/e6d819a4-c8d1-43a1-ab0b-340b0caf3903"> <img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/ddff42f3-4c35-473b-9665-862f9b293d9b">| Allows Users Authentication|
|2|2 |Login |The user inserts his credentials and can access to the his respective functionalities. This functionality is connected to the backend|<img width="263" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/b906d1cf-bd80-4d5c-b05e-601948f24a3c"> <img width="271" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/ae221741-3484-4fe2-8c81-028811290124">| Allows Users Authentication |
|2|3|Dark mode |Changes automatically home's theme between light mode and dark mode. If it is between 6 pm and 6 am, dark mode is applied, else is light mode.|<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/d10980f1-462b-4eee-a667-4604c8d67442">|Smart feature.|
|2|4 |City shown on home |The city where the user is located is shown on home so he can know where his trips can start from|<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/5155aaca-5c50-410b-b564-2c095050c805">|Context aware|
|2| 5|GPS for localization |The app retrieves via GPS on the phone the exact longitude and latitude of the user in order to be able the city where he is|<img width="282" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/18dc3b9d-a623-4edd-b7ba-9bcc427e28d3">|Uses one sensor|
|2| 6 | List Trips | The load owner can see all the historic data of the trips he has created | <img width="216" alt="Screenshot 2023-11-06 at 7 04 14 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/b73bb0e8-567e-474f-a79f-7d8ff8dff342">| * |
|3| 7 | Create AccessPoint | The load owner creates an accesspoint where the load is going to be picked or dropped  |<img width="205" alt="Screenshot 2023-11-06 at 7 00 00 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/ce9e8301-a7ed-4efd-b123-b371bd1f2d6c">| Context aware |
|3| 8 | Location | The user can see his location |<img width="215" alt="Screenshot 2023-11-06 at 7 01 42 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/e4c2fc4c-7062-4a71-a95b-51a6dbea1eab">| Sensor |
|3| 9 | Smart feature : Fill fields of location automatically | The user can see his location |<img width="214" alt="Screenshot 2023-11-06 at 7 02 32 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/a65a7b25-1624-44a0-8559-fa66b15e831e">| * |
|3| 10 | List trucks for a truck owner | A truck owner can get a list of his trucks, in case that there is a lack of internet connection, then the cached trips will be displayed. The truck owner will be notified when cached data is being shown and when backend data is.  | <img width="347" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/8df62b73-fb56-4bee-a434-d8ad4d2feec4"> <img width="357" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/ea3e7725-b4d4-445b-ab0c-80d31056833e"> | Eventual connectivity and cache management |
|3| 11 | Create a truck | The truck owner can create a truck. The truck will be created only if he has internet connection. | <img width="347" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/1fdb5530-55dc-4312-bea4-a950045799b1"> | Eventual connectivity. |
|3| 12 | See location of the pickup and dropoff points | The driver can see the pickup and dropoff points of his trip in de detailed part |<img width="312" alt="Screenshot 2023-12-04 at 8 55 52 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/9c4bc72b-5fa2-408e-9f84-c41c9efedd70"> | context aware |
|4| 13 | See current trip| The driver can see the current trip |<img width="311" alt="Screenshot 2023-12-04 at 9 00 09 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/4a4b58b6-17ab-4f0e-85a7-d58fdae7043a"> <img width="299" alt="Screenshot 2023-12-04 at 8 59 18 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/57ffe4e2-5a60-4bf0-b82b-a4993c60486c">|
|4| 14 | Complete current trip| The driver can complete the current trip|<img width="317" alt="Screenshot 2023-12-04 at 9 01 26 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/7c247867-b6b1-45ce-b203-c2dd57a44756">|
|4| 15 | See assigned trailer| The driver can see the trailer that has been assigned to him|<img width="317" alt="Screenshot 2023-12-04 at 9 01 26 PM" <img width="286" alt="Screenshot 2023-12-04 at 9 02 18 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/0a5d6f95-4ff6-46f9-bcf6-cdbb2be28d44"> <img width="296" alt="Screenshot 2023-12-04 at 9 04 14 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/fe9b6eb1-5470-4363-b0cc-30fb927eddf4">|
|4| 16 | Assign a trailer| The driver can assign himself a trailer if he doesn't have one yet |<img width="297" alt="Screenshot 2023-12-04 at 9 05 25 PM" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/141882033/98a4043f-40b5-4c5f-b2ec-5e25e66006f8">|
|4| 17 | See the truck's information | Display the truck's information on the truck owner's page |<img width="357" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/0bacd5dc-2b50-4755-a5a9-2ee005eb9d9b">|
|4| 18 | See the truck's current trip| Display the information of the current trip and a map with the pick up and drop off |<img width="357" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/d06a8771-7188-4921-a03f-fdfd0dcab318">|
|4| 19 | See the truck's trips history| Display all the truck's trip history in a list |<img width="357" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/d4b722b0-a7de-44a6-9a17-cfef14456618">|
|4| 20 | Log out | Log out by deleting the user preferences and having to log in again |<img width="357" alt="image" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/54145170/2097dd2b-d2cb-4f72-9650-03386e87d3a9">|



### BQs for this Sprint
|Sprint | Implemented in | Type | Question | Rational |
|---|---|---|---|---|
|2| App as a feature | 2 - Direct user experience improvement | Which city is the load owner located at ? | To efficiently match transporters with users, reducing wait times and optimizing the transportation process. |
|2|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)|What are the top 3 cargo types transported in the last month?|To gain insights into market trends and preferences, which can guide business strategies and partnerships.|
|2|Analytics Engine|4. Benefits from Data|What are the most preferred truck brands among truck drivers?|To better understand driver preferences, which can inform promotions and recommendations for truck owners partnering with truck factories, we can explore opportunities to generate additional income for the app.|
|2|Analytics Engine|5 (1. Feature analysis/ 4. Benefits from Data)|Which routes have the highest demand for cargo transportation in the past three months?|Understanding the most popular routes can help in optimizing the allocation of resources, planning for future expansions, and potentially offering discounts or promotions to stimulate business in less popular areas.|
|3| Analytics Engine | 1: App's Telemetry | What are the function calls in the backend services that take the longest? | To identify potential bottlenecks or issues in the app that may hinder user experience and require optimization. |
|3|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)| What are the most common places where loads are picked up? |To identify popular pick-up locations, empowering data-driven decisions for business growth, targeted marketing, and strategic partnerships within high-demand areas|
|3|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)|What are the most common places where loads are dropped off?|To uncover drop-off patterns, enabling strategic business decisions and partnership opportunities based on market demand and user behavior. |
|4|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)| Who are the users who have not used the app within the last month? | To gather useful information for marketing and customer journey campaigns in order to reconvert users.|
|4|Analytics Engine|4. Benefits from Data |What are the trailers that have done the most amount of journeys? |To gather useful information about the life cycle of the vehicle since it joined the company. This will be useful to sell to companies that sell car maintenance.|
|4|Analytics Engine|4. Benefits from Data |What are the trailers that have transported the heaviest total of load weight in their journeys? |To gather useful information about the life cycle of the vehicle since it joined the company. This will be useful to sell to companies that sell car maintenance.|
|3|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)|What is the most common status of trips currently?| To obtain real-time insights into trip statuses drive operational efficiency, ensuring timely deliveries and addressing logistics issues promptly. |
|3|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)|What is the most common status of trailer currently?| To track prevalent trailer statuses optimizes maintenance, reduces downtime, and aids in efficient resource allocation for both distributing companies and vehicle owners. |
|3|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)|What is the most common type of users registered in the app?| To identify the predominant user type informs targeted marketing and service customization, enhancing user experience and platform growth.|


### Eventual Connectivity Strategies

**Backend - Python - Retries when database operation fails** 

In our system, the eventual connectivity strategy primarily relied on implementing retry mechanisms for critical database operations to manage and recover from sudden connection losses. This approach specifically focused on scenarios involving the generation of reports and the assignment of trips to trailers. The implemented strategy involved retry attempts at predetermined intervals when connection issues, indicated by the OperationalError, occurred during database interactions. The system automatically initiated these retries to re-establish the connection, ensuring the continuity of essential operations. This general strategy of retry attempts was vital in enabling the system to effectively handle transient connectivity problems, reducing the immediate impact of connection losses and providing a more robust and fault-tolerant system. By employing these retry mechanisms, the system aimed to ensure the smooth functioning of critical processes despite temporary connection disruptions, ultimately improving the user experience and system reliability. 

**Frontend - Flutter - Connection status verification and informative message**

Our strategy consists of, when performing tasks that require connectivity, check for internet connection. If access to internet is ensured, then the action flow continues normally. If not, it will show a dialog to the user informing the lack of connectivity. This dialog is removed once internet connection is detected again. Following are the components implemented to perform this:

Connectivity Controller: it defines a class responsible for monitoring and updating the internet connection status. It utilizes the Connectivity package to check for changes in connectivity. If there is no internet connection, it sets the hasInternet variable to false and displays a red Snackbar notifying the user to connect to the internet. When the connection is restored, the Snackbar is closed. The onInit method ensures that the connectivity status is monitored when the controller is initialized.
![connectivity_controller](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/5467b35d-b6cb-44c8-8d6c-dcb5347d6576)

The CustomAlertDialog is a customizable dialog to inform the user about a lack of internet connectivity. The showAlertDialog method is a static function to easily display this alert dialog when needed. This dialog is a more formal way to notify the user, presenting a pop-up with a title, content, and an "OK" button to acknowledge the message.
![custom_alert_dialog](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/2d41d39b-c9e3-4ca2-8846-2d435a4a6f71)

Now, some of the scenarios and snippets when this strategy is implemented:

When user tries to login: the login takes place only if the conditional of internet connection is true, else the custom dialog is shown.

![ev_con_login](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/663d1af9-49d6-4cc4-b1a5-5f9738198654)

When user tries to sign-up: the sign-up takes place only if the conditional of internet connection is true, else the custom dialog is shown.

![ev_con_signup](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/ae5fb238-0a90-429c-b450-5a8a2773f46f)

When user tries to add a truck: the addition takes place only if the conditional of internet connection is true, else the custom dialog is shown.

![ev_con_addtruck](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/94ca47ab-2fdc-44d6-ade1-d18f034b3492)

When user adds an AccessPoint: the addition takes place only if the conditional of internet connection is true, else the custom dialog is shown.

![ev_con_add_acc_points](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/7289adc2-2d36-49ef-906e-15df9fd7a107)

When user tries to see a trip detail: this action takes place only if the conditional of internet connection is true, else the custom dialog is shown.

![ev_con_trip_details](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/fd8a7a16-da2e-4fb8-b98d-31c57bb18f70)

**Frontend - Kotlin - Connection status verification and informative message**
This approach was made to attack the scenario where the user lost connectivity during the log in process. For that purpose we implemented the following components:

The NetworkConnection class in the provided code efficiently monitors changes in internet connectivity in an Android application. It extends LiveData<Boolean>, allowing for reactive observation of connectivity status. The onActive and onInactive methods handle the registration and unregistration of network callbacks based on observer presence. The connectivityManager property accesses the ConnectivityManager service for network monitoring. The connectionCallback method creates a NetworkCallback to respond to network availability and loss events, while the updateNetworkConnection method checks and updates the network connectivity status. For pre-N Android versions, a networkReceiver registers a broadcast receiver to listen for connectivity changes and update the LiveData. 
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/51ef3bde-d5e3-48f3-bc67-5da23be0dc9f)
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/d630c13f-3178-44f5-b95b-29908efe26c4)
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/a024f614-df02-484b-9c27-fb3226085f58)
For implementing it in our MainActivity.kt, we create an instance of the NetworkConnection class, which encapsulates the logic for checking the network connection status. It takes the application context as a parameter, which is typically used for accessing application-level resources. The networkConnection.observe() statement watches the network connection status using a callback or lambda function. We use it for  indicating that the system is listening for changes in the network connection status, and if it changes, it shows a message to the user advicing the change of status connection.
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/b546451f-5ea9-4180-a85c-8b3e1e0b58ce)
Below we can see how the system reacts when the internet connection is lost and the messages it shows to the user to improve the user experience:
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/5dd797bf-0b1f-46f2-abb3-3f3eb31a4713)
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/896aaa70-eae3-4be2-a77d-fe74dab98af5)

In the application, the app sends the user multiple alerts of lost connectivity in every feature for notifying the user that the internet connection is lost and it cannot pull information from the database or upload data. For example, in the driver view, if the driver wants to look at his/her trip history, first of all, the trip history can´t update, and then the application sends the user a message similar to this one: 


<img width="692" alt="eventual2" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/150b3b05-7534-4f0d-aea3-8a5bdc9e5383">


This is made with the next code component at the HistoryTripDetailed.kt file, where if the application couldn´t finish it tasks, the app sends a toast message for notifying the user the situation: 

 
![eventual](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/70666774/4602014e-dfbc-4957-99a8-7c4a85c651e0)



### Local Storage Strategies

#### Shared Preferences Package
Shared Preferences, as a local storage strategy in the frontend, allows the persistent storage of simple key-value pairs on the device. It's commonly utilized for retaining small amounts of data like user preferences, settings, or cached information. In our implementation, we utilize Shared Preferences to store user data, enabling its display in the Profile View. Additionally, this tool is employed for storing characteristics during the creation of a load, presenting these details in the final trip information. Leveraging Shared Preferences helps streamline the user experience by storing crucial user information, reducing the need to repeatedly retrieve this data from the backend, especially when creating new trips.
- Flutter : 
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/69604116/8efb4843-b4fc-44f1-a7e5-d552ec422061)
Local Storage strategy implemented in Sprint 4:
![local_storage_trailer_shared_preferences](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/61283255-cf10-438f-97a9-3f87a5b4e3d8)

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

This is another example of accessing the backend. This strategy was implemented during the Sprint 4 and it allows to retrieve a trailer given a user identifier. 
![multi_threading_traler_get_trailer](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/39b623db-e04e-4ec1-ba25-c1c3a0f88692)


#### Kotlin

#### CoroutineScope
Coroutines are used for asynchronous programming and CoroutineScope defines the scope in which the coroutines are executed. This concept is primarily related to threading and concurrency rather than memory or caching strategies.
The use of Dispatchers.Main and Dispatchers.IO within the coroutine scope indicates the utilization of different threads for different types of operations:
Dispatchers.Main: This dispatcher is used to run coroutines on the main thread, which is crucial for UI-related tasks in Android applications.
Dispatchers.IO: This dispatcher is used for offloading blocking IO tasks to a shared pool of threads, thus keeping the UI thread responsive.

CoroutineScope(Dispatchers.Main) ensures that the coroutine is tied to the main thread for UI updates, while withContext(Dispatchers.IO) switches the context to a background thread for executing network operations or other IO tasks.

```kotlin
private fun loadTrips() {
        CoroutineScope(Dispatchers.Main).launch {
            try {
                val trips = withContext(Dispatchers.IO) {
                    userService.getAllTrips().execute().body() ?: listOf()
                }

                trips.forEach { trip ->
                    val tripCard = LayoutInflater.from(this@HistoryView)
                        .inflate(R.layout.trip_card, container, false)
                    setupTripCard(tripCard, trip)
                    container.addView(tripCard)
                }
            } catch (e: Exception) {
                Toast.makeText(applicationContext, "Error: ${e.message}", Toast.LENGTH_SHORT).show()
                Log.e("HistoryView", "Failed to load trips", e)
            }
        }
    }
```


### Caching Strategies

#### Flutter
#### Cache Manager Package
Regarding caching strategies in the frontend, our approach involves using a package, such as Cache Manager, which allows us to store and manage data efficiently. Initially, we check for the existence of the 'trips' file in the cache. If this file is null and already synchronized, indicating a lack of cached data, we then retrieve the necessary information from the backend. Upon receiving the data from the backend, it's stored asynchronously in the cache with the 'trips' key. Subsequently, when this key is not empty, the file content is read as a string and then processed to display the relevant information to the 'load owner'. This caching method helps streamline data retrieval and display, optimizing the user experience by reducing backend calls when cached data is available.
Flutter: 
![image](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/69604116/d9b8243f-479e-489a-b6ab-a99172ac237b)

For the Sprint 4 this strategy was implemented in order to keep track of the historic of trips.
![cache_historic_trips](https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/d6e84b70-512b-4af6-a4b4-6653f865ecba)



### Kotlin
#### Lazy Loading with In-Memory Caching
In-Memory Caching:
The code uses two MutableMap objects, loadCache and accessPointCache, as in-memory caches. These maps store Load and AccessPoint objects, respectively, keyed by their identifiers (assumed to be String in this case).

Lazy Loading:
When the application needs a Load or an AccessPoint object, it first checks if the object is already in the cache (i.e., previously fetched and stored).

If the object is in the cache (getOrPut finds it), it is retrieved directly from the cache, avoiding a network call.
If the object is not in the cache (getOrPut does not find it), a network request is made to fetch the object, which is then stored in the cache for future use.

```kotlin
val loadCache = mutableMapOf<String, Load>()
        val accessPointCache = mutableMapOf<String, AccessPoint>()

        GlobalScope.launch(Dispatchers.Main) {
            val tripsResponse = userService.getAllTrips().awaitResponse()
            if (tripsResponse.isSuccessful) {
                val trips = tripsResponse.body()
                trips?.firstOrNull { it.status == "IP" }?.let { trip ->
                    val load = loadCache.getOrPut(trip.load.toString()) {
                        userService.getLoadById(trip.load).awaitResponse().body()!!
                    }

                    findViewById<TextView>(R.id.loadTypeDetail).text = load.type
                    findViewById<TextView>(R.id.weightDetail).text = load.weight.toString()

                    val pickUpAccessPoint = accessPointCache.getOrPut(trip.pickup.toString()) {
                        userService.getAccessPointById(trip.pickup).awaitResponse().body()!!
                    }
```

## Ethics

https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/f661c0ff-f54d-4130-9671-32bb24ebe297



