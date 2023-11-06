## Repositories
- [Flutter Repository](https://github.com/pguatibonza/ISIS3510_202320_Team11_flutter)
- [Kotlin Repository](https://github.com/isamgalindo/MiCamion2)
- [Backend Repository](https://github.com/pguatibonza/ISIS3510_202320_Team11_Back)

## Design Solutions
### Design decisions and the why behind them
To ensure the application can handle possible connection problems, we've made design choices focusing on an "eventual connectivity" approach. This means incorporating a strategy that involves retries during critical database operations. The goal is to tackle temporary connection issues that might occur. For example, in situations where reports are being generated or trips are being assigned to trailers, the system retries database actions if it encounters an "OperationalError," which signals a potential loss of connection. We've set a specific number of retry attempts and intervals between attempts to re-establish the connection and execute these operations. We made this decision to create a more resilient and strong system that can manage temporary connection problems without immediately failing. The retry mechanism provides a cushion, allowing the system to recover from short-lived network disruptions and continue essential operations. Additionally, logging these issues after exhausting all retries helps developers track and understand these occurrences, providing insights into the frequency and patterns of connection problems. This helps in continuously enhancing the application's ability to handle such issues.

### Scenario 1: Losing Connection When Generating Report

Behavior: When a user tries to generate a report, the backend endpoint is called (/report), triggering the generateReport() function. Subsequently, the function accesses various sub-functions that interact with the database.

Eventual Connectivity Strategy: Retries were implemented as a workaround to sudden connection loss during database interactions within the sub-functions. If a connection issue arises, the function attempts 3 retries before potentially logging the failure and handling it accordingly.

Here's an example of how the getTop3RoutesByPickupAndDropoff() function manages connection loss using retries:

<img width="883" alt="Captura de pantalla 2023-11-06 a la(s) 3 53 30 p  m" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/ae6f87bb-4997-4b5b-b654-455ea214b347">

### Scenario 2: Losing Connection When Assigning a Trip to a Trailer

Behavior: When a user assigns a trip to a trailer, the corresponding backend endpoint is called, triggering functions that interact with the database for assignments and updates.

Eventual Connectivity Strategy: Similar to Scenario 1, retries were added as a workaround to sudden connection loss during database interactions when assigning a trip to a trailer.

<img width="891" alt="Captura de pantalla 2023-11-06 a la(s) 3 54 33 p  m" src="https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/3086b9e8-8e25-41c7-bfa3-e63b4795dc24">


## Functionalities and Design Details
TODO

### Features delivered in this Sprint
TODO

### BQs for this Sprint
| Implemented in | Type | Question | Rational |
|---|---|---|---|
| Analytics Engine | 1: App's Telemetry | What are the function calls in the backend services that take the longest? | To identify potential bottlenecks or issues in the app that may hinder user experience and require optimization. |
|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)| What are the most common places where loads are picked up? |To identify popular pick-up locations, empowering data-driven decisions for business growth, targeted marketing, and strategic partnerships within high-demand areas|
|Analytics Engine|5. (1. App's Telemetry / 4. Benefits from Data)|What are the most common places where loads are dropped off?|To uncover drop-off patterns, enabling strategic business decisions and partnership opportunities based on market demand and user behavior. |
|Analytics Engine|5 (1. Feature analysis/ 4. Benefits from Data)|What is the mean trip time?|To analyze average trip durations, providing valuable insights for optimizing routes, enhancing user experience, and fostering efficient logistics strategies.|

### Eventual Connectivity Strategies
TODO

### Local Storage Strategies
TODO

### Multi-threading Strategies
TODO

### Caching Strategies
TODO

## Ethics

https://github.com/pguatibonza/ISIS3510_202320_Team11/assets/20101153/7e852770-5918-4028-8171-85b9f5a700d5

