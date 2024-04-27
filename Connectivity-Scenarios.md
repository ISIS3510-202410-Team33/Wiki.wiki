####  _To ensure our app works smoothly even when users are offline, we've created a connectivity scenario for most of our features. This helps us avoid problems and make sure everything runs well for everyone using the app, whether they're online or not._ 

---

### **Connectivity Scenario for feature 3. Functionality that is context-aware: Provide real-time weather updates and alerts within the application.**

![Screenshot_20240423_154712](https://github.com/ISIS3510-202410-Team33/Wiki/assets/98629277/0039739b-55ae-4b7e-9c96-8c3b9980410d)


**Data Handling Strategy:** Temporal Cache, if the app looses connectivity, the app can still provide weather data based on the last retrieved values, while also ensuring the app won't crash if the user looses connectivity. 

**Parameters to select data handling strategy:**
- **First use of the app:** Weather updates and alerts are required for providing context-aware features.
- **Expected offline/online behaviour:** Real-time weather updates necessitate an online connection, but storing data temporarily allows for offline access to recent weather information.
- **Data expiring policies:** Weather updates become outdated quickly, making it suitable for temporal caching.
- **Frequency of data generation:** Weather data changes frequently, requiring periodic updates to provide accurate information.
- **Storage limits:** Since weather data can consume significant storage space if stored permanently, temporal caching helps manage storage usage effectively.

**Data Fetching Strategy:** Always online - Periodical

**Reasoning:** Periodical data fetching ensures that the application regularly updates weather information to keep users informed about current conditions. By fetching data at predefined intervals, the app can provide real-time weather updates without overwhelming the user or consuming excessive data bandwidth.

---

### **Connectivity Scenario for feature 4. Functionality that is considered smart features: Gives the user recommendation of different locations and stores around the campus based on the locations they frequent.**

![1](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/bfd9b305-98a4-43e6-9cbf-ac74e11278ba)

**Data Handling Strategy:** Permanent Cache

**Parameters to select data handling strategy:**
- **First use of the app:** Recommendations based on user frequent locations require pre-existing data about campus locations and user preferences.
- **Expected offline/online behavior:** Users might expect recommendations even when offline, making it necessary to have cached data available.
- **Data expiring policies:** Frequent locations and recommendations may not change rapidly, making permanent caching suitable.
- **Frequency of data generation:** User preferences and frequent locations might change over time but not frequently enough to warrant frequent updates.
- **Storage limits:** Storing recommendations and frequent locations permanently allows for quick access and personalized experiences without exceeding storage limits.

**Data Fetching Strategy:** Launch-Time

**Reasoning:** By downloading data related to campus locations and user preferences during app launch, the user can access personalized recommendations without waiting for additional data to be fetched. This strategy provides a seamless user experience, especially at the start of their interaction with the application.

---
### **Connectivity Scenario for feature 5. Functionality that allows user authentication: Implement user authentication for personalized recommendations and saved preferences.**

![2](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/acfa90c2-5c8b-4273-9fb3-55e6af831d9b)

**Data Handling Strategy:** permanent cache (local storage), the app stores the user session, along with the preferences/recommendations in local storage until these expire.

**Parameters to select data handling strategy:**
- **First use of the app:** User authentication is necessary for accessing personalized features, but it doesn't require pre-existing data.
- **Expected offline/online behaviour:** User authentication typically requires an online connection to verify credentials and access personalized data, but can still access as a guest.
- **Data expiring policies:** User authentication data sessions and preferences are considered valid for 1 week.
- **Frequency of data generation:** Authentication data remains constant unless the user modifies their credentials or preferences.
- **Storage limits:** Authentication data is minimal and doesn't require local storage, reducing the need for caching.

**Data Fetching Strategy:** Expiration police/Periodical

**Reasoning:** Since user authentication typically requires an online connection, the expiration police/Periodical strategy fits well as it ensures that the user's session will remain in cache and won't, ensuring the user can continue using the app offline with its customized recommendations until their sessions expires. This strategy minimizes unnecessary data consumption and maintains the most up-to-date authentication status.

**Additional Message:** When the user attempts to access personalized recommendations or preferences while offline, a message should be displayed indicating that updated recommendations cannot be provided without an internet connection. This message informs the user about the dependency on an online connection for accessing personalized features and encourages them to connect to the internet for the latest updates.


---

### **Connectivity Scenario for feature 6. Functionality that uses external services (connected to the backend): Retrieve all points of interest around the campus from the backend and list them in such a way that the user can view them and use the map on their device to navigate to any of these.**

**Data Handling Strategy:** Permanent Cache

**Parameters to select data handling strategy:**
- **First use of the app:** Points of interest data from the backend is essential for providing location-based services.
- **Expected offline/online behavior:** Users may need access to points of interest even when offline, making cached data necessary.
- **Data expiring policies:** Points of interest data may not change frequently, making permanent caching appropriate.
- **Frequency of data generation:** Points of interest data might be updated occasionally, but not frequently enough to warrant real-time updates.
- **Storage limits:** Storing points of interest permanently allows for quick access and navigation without exceeding storage limits.

**Data Fetching Strategy:** Launch-Time

**Reasoning:** Fetching points of interest data from the backend during app launch ensures that the user has access to a comprehensive list of locations from the start. This approach provides a seamless experience for users, allowing them to view and navigate to points of interest without delays or interruptions.

---

### **Connectivity Scenario for feature 7. User notifications shown in a specific page of the main menu.**

![3](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/b7217d81-cd1c-473c-896d-941e68f23d8a)

**Data Handling Strategy:** Temporal Cache

**Parameters to select data handling strategy:**
- **First use of the app:** We bring the notifications from our database using network requests.
- **Expected offline/online behavior:** If there is nothing in cache, we show a message saying that user must have connection for fetch thenotifications.
- **Data expiring policies:** As notifications change frecuently, they expire each time the user opens a new instance of the app.
- **Frequency of data generation:** They change daily as the news of the campus get updated.
- **Storage limits:** The storage limit is not a big deal because its RAM of the cache and it will not use a very significative portion of this memory allocation.

**Data Fetching Strategy:** Periodical

**Reasoning:** Fetching notifications data from the backend while the app is being launched ensures that the user has access to a comprehensive list of notifications from the start. This approach provides a seamless experience for users, allowing them to view and navigate his notifications without delays or interruptions.

