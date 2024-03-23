## Deployment diagram 
![Ventura-Software-Architecture - Deployment diagram](https://github.com/ISIS3510-202410-Team33/Wiki/assets/98629277/b7b37cd3-65dd-4f98-8f50-f892979b1ce8)

**High quality version available [here](https://private-user-images.githubusercontent.com/98629277/316216962-b7b37cd3-65dd-4f98-8f50-f892979b1ce8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTExNjk2MTYsIm5iZiI6MTcxMTE2OTMxNiwicGF0aCI6Ii85ODYyOTI3Ny8zMTYyMTY5NjItYjdiMzdjZDMtNjVkZC00Zjk4LThmNTAtZjg5Mjk3OWIxY2U4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzIzVDA0NDgzNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTZhYjAzNDNkYWRjMzlmNjNhOGI2NWE0NTA4ZGExZGEzZDJiMmY1OTkxMzZhNTQ3NmQ0YTFjOGM3YTlmZGUyOGEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.MFFN3Mm8CwqL6NWrgJJaRRoIFMUjHJgwX4fpRbRIYig)**

The goal of this architecture is to create a mobile application that can be deployed on two different platforms (Android and Flutter) while leveraging a shared backend for data storage, user management, and analytics.

**Backend Service**

* Firebase: We chose to use Firebase as the backend for this application because it offers a suite of cloud-based services that can be easily integrated with mobile applications. Firebase provides user authentication, a database for structured data, a cloud storage bucket for unstructured data, and a crashlytics engine for application performance monitoring.

* User Authentication: Firebase Authentication provides a secure way for users to sign in to the application. This can be done through a variety of methods, including email and password, social login, and phone number authentication.

* Database: Firebase Realtime Database is a NoSQL database that allows for storing and syncing data in real time. This makes it a good choice for storing user information and other data that needs to be accessed by both the mobile application and the web application.

* Cloud Storage: Firebase Cloud Storage is a cloud storage service that allows for storing and serving user-generated content, such as images and videos.

* Crashlytics Engine: Firebase Crashlytics is a crash reporting tool that helps developers identify, understand, and fix crashes in their applications.

**Mobile Application Framework**

The diagram shows two different mobile application clients, one developed in Kotlin and the other developed in Flutter. This allows the application to target a wider range of devices and platforms. Here's a breakdown of the rationale for each:

* Kotlin: Kotlin is a general-purpose programming language that is specifically designed for developing Android applications. It is a good choice for developers who want to create high-performance, native Android applications.

* Flutter: Flutter is a cross-platform framework that allows developers to create applications for Android, iOS, and web using a single codebase. This can save developers time and money by reducing the need to develop and maintain separate codebases for each platform.

**API Integration**

The application also integrates with two external APIs:

* OpenWeatherMap API: This API provides access to real-time and historical weather data. This data can be used to provide users with weather information for their current location.

* Google Cloud Analytics: Google Cloud Analytics is a web analytics service that provides insights into how users are interacting with the application. This data can be used to improve the user experience and track key business metrics.

Overall, this architecture provides a flexible and scalable solution for developing a mobile application that can be deployed on multiple platforms.

Here are some additional benefits of this architecture, focusing on the quality attributes that it favours:

* Code Reusability: By using a shared backend, the application can reuse code between the Android and Flutter clients. This can save developers time and money.

* Maintainability: The application is easier to maintain because there is only one codebase for the backend.

* Scalability: The backend can be easily scaled to accommodate a growing number of users.

## App Patterns Diagram

![Modelo Multidimensional - Página 2](https://github.com/ISIS3510-202410-Team33/Wiki/assets/98629277/4440ed12-6fbe-4ff7-8a83-a7dd41887362)

**High quality version available [here](https://private-user-images.githubusercontent.com/98629277/316217726-4440ed12-6fbe-4ff7-8a83-a7dd41887362.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTExNzExMjksIm5iZiI6MTcxMTE3MDgyOSwicGF0aCI6Ii85ODYyOTI3Ny8zMTYyMTc3MjYtNDQ0MGVkMTItNmZiZS00ZmY3LThhODMtYTdkZDQxODg3MzYyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMjMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzIzVDA1MTM0OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTNjZWIyZDk3NTM3ZjFlOGE0ZGJkM2Y0MzU3MmY5ZWI4ZjQyZDVlYzAxOWYwYzA3MTdjMTliNjkwNzNkYTkzNGYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.OVYFJf0JKM6sZwLghiRQW_yYYsmFqChQQhSEKqn5zCk)**

The architecture leverages the Model-View-ViewModel (MVVM) design pattern to separate the concerns of the user interface (UI), business logic, and data. This separation offers several advantages, including:

* Improved Maintainability:  The separation of concerns makes the code easier to understand, maintain, and test. Changes to the UI can be made without affecting the business logic, and vice versa.

* Testability:  The ViewModel layer is independent of the UI framework, which makes it easier to write unit tests for the business logic.

* Flexibility:  The MVVM pattern makes it easier to create a single codebase that can be used to develop applications for different platforms.

Here’s a breakdown of how each layer is implemented in the provided architecture:

* Model: The model layer represents the data that the application uses. In this case, the model layer might include classes to represent user information, location data, and weather data.

* View: The view layer represents the user interface of the application. In the provided example, for the Android application, each view is represented by an Activity class. The Activity classes are responsible for displaying the UI and handling user interaction.

* ViewModel: The view model layer sits between the view and the model layer. It exposes properties and commands that the view can bind to. The view model retrieves data from the model layer and formats it for the view. It also handles user interaction and updates the model layer accordingly.

The diagram implements the following design patterns:

* Singleton Pattern: The singleton pattern is used to create a single instance of the weather API client class. This ensures that there is only one instance of the client class in memory, which can help to improve performance.

* Observer Pattern: The observer pattern is used to notify the view model when the data in the model layer changes. This allows the view model to update the view accordingly. In this case, LiveData objects are used to observe changes in the model layer. LiveData is a lifecycle-aware class that automatically handles data updates across activity lifecycle changes.

* Facade Pattern:  An additional layer is the Facade Server for weather API access. This facade acts as an intermediary between the ViewModel and the specific weather API being used (OpenWeatherMap in this case). The facade provides a consistent interface for interacting with the weather API, regardless of the underlying implementation. This allows for easy replacement with a different weather API in the future without modifying the ViewModel layer.

By leveraging these design patterns, the architecture creates a clean separation of concerns, which improves the maintainability, testability, and flexibility of the mobile application.

The provided UML diagram focuses on the MVVM architecture and core interaction patterns. However, the final implementation does incorporate additional design patterns that could not be practically depicted within this diagram. Here are two such examples:

* Factory Pattern: This pattern promotes loose coupling by creating objects without directly specifying their class. It could be used to create different types of view models or data access objects based on user needs or context, improving code flexibility.

* Decorator Design Pattern: This pattern dynamically adds or modifies functionalities of existing objects without subclassing. It could be used to extend the behavior of view components or data models at runtime, allowing for easy customization based on user preferences or application state.

