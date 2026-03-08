# Phase 1

## Goals

The Software Laboratory project consists of the analysis, design and implementation of an information system to manage **house rentals**.  
Its development is divided into 4 phases, with incremental requirements published before the beginning of each phase.

---

## Domain

* A _user_ is characterized by:
  * a unique number (identifier)
  * a name
  * a unique email



* A _location_ represents a geographical entity and is characterized by:

  * a unique number (identifier)
  * a name
  * a type
  * an optional parent location

  Locations are organized hierarchically using a parent-child
relationship.\
Each location may have a parent location, except root locations (e.g.,
countries).

  The type of a location must be one of the following:

  * `COUNTRY`
  * `REGION`
  * `DISTRICT`
  * `MUNICIPALITY`
  * `LOCALITY`

  Example hierarchy:

    Portugal (COUNTRY)\
    └── Lisboa (DISTRICT)\
      └── Oeiras (MUNICIPALITY)\
        └── Paço de Arcos (LOCALITY)

  A location may contain other locations, forming a tree structure.

* A _house_ is characterized by:
  * a unique number (identifier)
  * a title (short name)
  * a location (identifier)
  * a area in square meters
  * a price per night in euros
  * a description

* A _booking_ is characterized by:
  * a unique number (identifier)
  * a start date
  * an end date
  * and is associated to a user and a house

**NOTE:**  
All houses are available every day unless they are booked for a given period.

---

## Phase 1 Requirements

Development of the backend service.  
The service must expose an HTTP API to frontend client applications.  
The API should provide the following functionalities:

---

### User Management

* Create a new user, given the following parameters:
  * `name` – the user's name  
  * `email` – the user's unique email  

  Returns:
  * the user token  
  * the user identifier

* Get the details of a user.

---

### Location Management

-   Create a new location, given:

    -   `name`
    -   `type`
    -   `parentId` (optional)

    Returns:

    -   the location identifier

-   Get the details of a location.

-   Get the list of child locations of a given location.

-   Get the full hierarchical path of a location\
    (e.g., Portugal → Lisboa → Oeiras → Paço de Arcos).


---

### House Management

* Create a new house, given the following parameters:
  * `title` – house title  
  * `location` – location identifier  
  * `areaSqMt` – area in square meters  
  * `pricePerNight` – price per night  
  * `description` – short description  

  Returns the house identifier.

* Get the detailed information of a house.

* Get a list with all houses.

---

### Booking Management

* Create a booking, given the following parameters:
  * `hid` – house identifier  
  * `startDate` – booking start date  
  * `endDate` – booking end date  

* Get the detailed information of a booking.

* Get a list with the bookings, given the following parameters:
  * `hid` – house identifier  
  * `date` – date (returns all bookings that include this date)

* Get a list with the available houses for a given period:
  * `startDate`  
  * `endDate`

---

### Paging

All Web API `GET` operations that return a sequence should support paging, defined by:

* `limit` – length of the subsequence to return  
* `skip` – start position of the subsequence  

Example:  
`GET /houses?skip=10&limit=5` returns houses from position 11 to 15.

---

### Authentication

For all operations that require authentication, a user token must be sent in the  
Authorization header using a **Bearer Token**.

This token is generated at user creation and consists of a UUID string  
(use `kotlin.uuid.Uuid` for ID generation).

Students should decide which functionalities require authentication and authorization.

---

### Price Prediction (Optional)

#### Predict rental price for a house

Predict the rental price of a house based on its characteristics, given:

* `areaSqMt` – area of the house in square meters  
* `location` – location (city or zone)  
* `nights` – number of nights  

Returns:

* `predictedPricePerNight` – estimated nightly price  
* `predictedTotalPrice` – estimated total price  

This operation does **not** create a booking and does **not** require an existing house in the system.

**Note:**  
Students may implement the price prediction considering only a single location, using the approach developed in the previous phase (e.g., linear regression to estimate the price of a house given its area in square meters).  
Alternative approaches may be used, provided they are previously discussed with the teacher.

---

## Non-functional Requirements

The backend must be developed with **Kotlin**.

* HTTP handling must use the **HTTP4K** library  
* Body serialization/deserialization must use **kotlinx.serialization**  
* Application data must be stored in a **Postgres database** (Important) 
* Tests run using **in-memory data**, not the database  

**NOTE:** You can see a functional usage example [here](https://github.com/isel-leic-ls/2425-2-common/blob/main/src/main/kotlin/pt/isel/ls/http/HTTPServer.kt).

The following non-functional requirements will be highly valued:

* Readability  
* Testability, including on machines not belonging to the development team  

**NOTE:** Tests are mandatory.

---

## Guidelines About Design and Implementation

At the **beginning** of the development, the server application should store the data in memory and the solution should start with 4 files:

* `housesServer.kt` – entry point to the server application  
* `housesWebApi.kt` – implementation of the HTTP routes  
* `housesServices.kt` – implementation of business logic  
* `housesDataMem.kt` – in-memory data access  

Dependencies:

housesServer.kt -> housesWebApi.kt -> housesServices.kt -> housesDataMem.kt

During development, additional files should be created to keep the code modular and readable.  
Large monolithic files are highly discouraged.

---

## Guidelines for Design and Implementation

At the **initial stage of development**, the server application should maintain its data **in memory**. This approach allows the development process to focus primarily on the **architectural structure, modularization, and implementation of application logic**, before introducing persistent storage mechanisms.

The solution should be organized into the following, each with clearly defined responsibilities:

- `houses.server` – contains the **entry point of the server application**, responsible for initializing and configuring the system.
- `houses.webapi` – responsible for the **implementation of the HTTP API**, including the definition of routes and the handling of HTTP requests and responses.
- `houses.services` – implements the **application's logic**, coordinating operations between the API layer and the data access layer.
- `houses.data` – provides the **data access implementation**, responsible for storing and retrieving application data during execution.
- `houses.domain` – defines the **domain model**, including the domain data structures.

Dependencies:

server -> webapi -> services -> data

**NOTE:** The `domain` package contains the **core domain entities** that are used by the `webapi`, `services`, and `data`.

---

## Report and HTTP API Documentation

The Phase 1 delivery must include:

* A **technical report** in the `docs` folder, using the provided [template](Report-Template)  
* An **HTTP API documentation** for frontend usage  
  * Must not expose internal implementation details  
  * Students are encouraged to follow the **OpenAPI specification**

---

## Delivery Date

The project must be delivered until **end of week 5**,  
via the creation of a **0.1.0 tag** on the GitHub repository.
