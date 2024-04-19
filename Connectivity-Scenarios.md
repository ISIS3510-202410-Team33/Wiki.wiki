####  _To ensure our app works smoothly even when users are offline, we've created a connectivity scenario for each of our features. This helps us avoid problems and make sure everything runs well for everyone using the app, whether they're online or not._ 

---

### **Connectivity Scenario for feature 1. Functionality that uses at least one sensor in the phone: GPS for real time update position tracker in the campus map as the user is exploring the campus sites.**

* This is an offline feature which relies only on the phone's GPS sensor, However, it must ensure proper redirection with connectivity check as recommended by the book in the section _Connectivity Antipatterns_ in chapter 10.

---

### **Connectivity Scenario for feature 2. Functionality that answers type 2 questions: Enhance accessibility information within the application to provide accurate estimates of travel times for users with mobility constraints, ensuring smoother navigation experiences.**

**Data Handling Strategy:** Permanent Cache

**Parameters to select data handling strategy:**
- **First use of the app:** Accessibility information for navigation might require certain files or data to work effectively, especially for users with mobility constraints.
- **Expected offline/online behavior:** As travel times can be critical information for users with mobility constraints, having this data available offline ensures accessibility even when there is no internet connection.
- **Data expiring policies:** Travel times may not expire frequently, ensuring that the information remains relevant over time.
- **Frequency of data generation:** Travel times might not change significantly in the short term, resembling a relatively stable dataset.
- **Storage limits:** While travel time data might require storage, it's crucial for providing a smooth navigation experience for users with mobility constraints.

**Data Fetching Strategy:** Pull

**Reasoning:** Since travel times can vary based on current traffic conditions, it's essential to fetch this data when the user requests it to provide the most up-to-date information. Pull strategy ensures that the application fetches the latest travel time data only when needed, minimizing unnecessary data consumption and keeping the information accurate.

---

### **Connectivity Scenario for feature 3. Functionality that is context-aware: Provide real-time weather updates and alerts within the application.**

**Data Handling Strategy:** Temporal Cache

**Parameters to select data handling strategy:**
- **First use of the app:** Weather updates and alerts are required for providing context-aware features.
- **Expected offline/online behavior:** Real-time weather updates necessitate an online connection, but storing data temporarily allows for offline access to recent weather information.
- **Data expiring policies:** Weather updates become outdated quickly, making it suitable for temporal caching.
- **Frequency of data generation:** Weather data changes frequently, requiring periodic updates to provide accurate information.
- **Storage limits:** Since weather data can consume significant storage space if stored permanently, temporal caching helps manage storage usage effectively.

**Data Fetching Strategy:** Periodical

**Reasoning:** Periodical data fetching ensures that the application regularly updates weather information to keep users informed about current conditions. By fetching data at predefined intervals, the app can provide real-time weather updates without overwhelming the user or consuming excessive data bandwidth.

---

### **Connectivity Scenario for feature 4. Functionality that is considered smart features: Gives the user recommendation of different locations and stores around the campus based on the locations they frequent.**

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
