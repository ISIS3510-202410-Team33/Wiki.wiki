# Implemented features

### Features from sprint 2

1. The user can see all the listed campus sites/buildings with their relevant information in an organized and easy-to-access manner. This data is accessed from a JSON in firebase which stores the information of the buildings and sites in the campus. This feature can be found using the "Map" button on the main menu page of the application.

2. Calculate and show the user how far away they are from the different places on the university campus. We also tell the user the expected distance times to the campus sites if they go there by walking, driving, or cycling. Here, we use the user GPS and the buildings positions to do the math and track distances. This is display through the "See more" button in each campus building/site item on the Map Page.

3. The user can Rate or give feedback towards a building/site of the campus. The user can give from 1 to 5 starts to the building/site according to his experience. The user can also give comments about the building/site according to what he thinks about it. This is display through the "Rate this building" button in each campus building/site item on the Map Page.

4. The user can see the exact address of the building/site they are interested in by using the "Travel" button which redirects him to his google maps application or through his browser indicating with a pointer where the building/site is located. The "Travel" button is in each campus building/site item on the Map Page.

5. The user can see in the main page of the application the weather conditions of the location he is currently standing on. We do this by using the user GPS and an external weather API to track the weather information and display it to the user. When there is no GPS avaliable, we show a message to the user asking him to turn on his GPS.

6. The user can login and register into the application using his credentials. If the user has already log in at least one time in our application, we automatically do the log in for the user when he opens the app. We do this by saving their credentials in local storage so the user doesn't waste time by log in each time he uses the app.

### Features from sprint 3

1. The user can log out of the application and log in or sign up from another account into the application. The user can log out from the main page by using the "log out" button under his profile image. Once the user has log out from the application, he will see the the page where he can either log in again or sign up with a new credentials to use the app.

2. The user, using the "Profile" button in the main page, can see his profile and his information in a detailed and eye-catching way. Here the user can set up the theme for his profile to dark, light, system adapted or light sensible, which changes automatically depending on light conditions.

3. The user can see his notifications given by the app using the "Notifications" logo in the main page of the application. The notifications include news, recommendations, and other interactions with the app or the campus itself. Here, we also implement the BQ to show the user the most recent news about the recommended buildings he will probably like to hear about.

4. The user can see how many steps he has done during the day and how many calories he has burned. This information is stored, which could be used to keep track of user's sportiveness in future developments. This is deployed in the user profile.

5. The user can see some images of the campus. This images are loaded from internet an cached with Glide. The user can access this images when he clicks on the "Universidad de los andes" banner.

### Features from sprint 4

1. The user can manually add their courses, store their information and keep track of their courses in a more centralized way. This functionality is displayed when in the main menu the user clicks on the "courses" banner.

2. The user can manually add and register future meetings in the application as if it were a virtual agenda. This functionality is displayed when in the main menu the user clicks on the "agenda" banner.

3. The user can manually add and record the grades he/she has been getting for his/her registered courses. Thus, it is intended to generate a visual record where the user can observe how his grades are going so far. This functionality is displayed when in the main menu the user clicks on the "grades" banner.

4. The user can find routes to specific sites, such as classrooms, labs or offices, by using the image-guided "High Precision Routes" functionality. It is intended to show pictures as we would see the path when walking, which makes it easier to understand and follow.

# Implemented BQ's

### BQ's from sprint 2

1. What new locations around the campus could the user be interested in based on their frequently visited areas? (type 2).

* Being a type 2 question, this BQ can be found in the map navigation section of the app.

2. Is there any weather condition that could hinder the user's arrival to their desired destination? (such as rain or hail) (type 2).

* Being a type 2 question, this BQ can be found in the main menu of our app.

3. Which features are most frequently used by users, and what is the average usage time for each of them? (type 1 + 3).

* Being a type 1/3 feature, it can be found in the firebase Google Analytics engine dashboard

4. Which campus amenities or facilities receive the highest user ratings or positive feedback? (type 2).

* Being a type 2 question, this BQ can be found in the map navigation section of the app.

5. Which areas of the campus experience the highest concentration of user activity according to the usage of our app? (type 4).

* This business question can be acceded by executing its corresponding python pipeline fount in the analytics engine repository. 

6. Which features present the most amount of crashes throughout the day, according to the crashlytics engine? (type 1 + 3)

* Being a type 1/3 feature, it can be found in the firebase Google crashlytics engine.

### BQ's from sprint 3

1. What news about the campus could the user be interested in based on their frequently visited areas? (type 2).

* Being a type 2 question, this BQ can be found in the notifications section of the app. We give this information rendering the info from the analytics processor answer to the view itself.

2. What are the keywords that describe the campus buildings according to user reviews in our app? (type 4).

* Being a type 4 question, this BQ is consumed by third parties interested in our app info and can be easily accessed by our webpage, deployed on Django which also renders this information thanks to our analytics engine.

3. How many steps has the user taken, and how many calories have they burned per day while using the app? (type 2).

* Being a type 2 question, this BQ can be found in the profile section of the app. We give this by proccesing the number of steps that the user has made during the day.

4. What is the closest location to the user, green areas or restaurants, within the campus locations? (type 2)

* Being a type 2 question, this BQ is found on the map screen. This information is obtained from the location of the user and the campus.


### BQ's from sprint 4

1. **What are the most popular study spots on campus based on user check-ins and reviews?** (Type 4)
   - This business question can be found in the "Campus Insights" section of the ventura web page, providing valuable information for third-parties looking for ideal study locations.

2. **Which campus events or activities have the highest attendance rates and positive feedback from users?** (Type 4)
   - This business question can be found in the "Events & Activities" section of the ventura web page, helping users discover and participate in popular campus happenings.

3. **What are the peak hours for campus shuttle services, and which routes experience the highest demand?** (Type 4)
   - This business question is accessible through the transportation dashboard, providing insights for optimizing shuttle schedules and routes.

4. **Which campus amenities or facilities receive the most user requests for improvement or maintenance?** (Type 2)
   - This business question can be found in the "Feedback & Suggestions" section of the app, facilitating communication between users and campus management for facility enhancements.

5. **What are the most preferred food places options among students based on their buildings visits history and ratings?** (Type 2)
   - This business question can be found in the "Food places Recommendations" section of the app, offering personalized food places suggestions based on user preferences and past experiences.

6. **How do user demographics influence usage patterns of the campus map feature?** (Type 1 + 3)
   - This business question is explored through demographic analysis tools, providing insights into the usage behavior of different user segments and informing facility management decisions.

7. **What is the fastest route I can take to go from site A to site B?** (Type 2)
   - This business question is solved through a shortest-path algorithm running on the back as well carefully constructed mobile components which make the experience go smoothly.

# Implemented Strategies

- [Kotlin Strategies](https://github.com/ISIS3510-202410-Team33/Wiki/wiki/Kotlin-Strategies-%E2%80%90-Sprint-4)

- [Dart Strategies](https://github.com/ISIS3510-202410-Team33/Wiki/wiki/Flutter-Strategies-%E2%80%90-Sprint-4)
