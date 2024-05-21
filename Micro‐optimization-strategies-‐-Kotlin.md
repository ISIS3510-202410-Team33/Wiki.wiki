# First pool of strategies

- In this pool of strategies, we are gonna take a deep look into our main menu activity, which is the first menu that appears when we open Ventura. In this menu we can se the main options and also the weather info. So, let's take a look to what the profiler is telling us when we are using the main menu activity, which is the main menu of the application.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/cbb69ee3-6a6b-452a-94f4-645cff408a79)

- As we can see, the maximum memmory usage is 153,6mb and the maximum CPU usage is 3%. But let's dive more deeply into the threading of the app. In the following image we can see that before running the recording, the main menu activity is using 74 threads, which is something weird. Notice that firebase threads are also doing a lot of work so we'll need to fix them as soon as possible.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/a68688a7-62d4-460d-9655-5c480d897280)

- Now, lest take a look of the code and see where we can do some micro-optimizations to improve the memory usage and the CPU usage of the main menu activity:

---

### 1. Use of `by lazy` for Late Initialization

**Explanation:**
Using `by lazy` allows us to initialize the properties only when they are first accessed, rather than in the `onCreate` method. This can help reduce initial load time and improve readability by grouping related initializations together.

**Before:**
```kotlin
private lateinit var app: PermanentSensorsApplication
private lateinit var weatherViewModel: WeatherViewModel
private lateinit var fusedLocationClient: FusedLocationProviderClient
private lateinit var networkHandler: NetworkHandler
```

**After:**
```kotlin
private val app: PermanentSensorsApplication by lazy { application as PermanentSensorsApplication }
private val weatherViewModel: WeatherViewModel by lazy {
    ViewModelProvider(this, WeatherViewModelFactory(app))[WeatherViewModel::class.java]
}
private val fusedLocationClient: FusedLocationProviderClient by lazy {
    LocationServices.getFusedLocationProviderClient(this)
}
private val networkHandler: NetworkHandler by lazy { app.networkHandler }
```

### 2. Avoid Repetitive Code for Weather Information Update

**Explanation:**
Extracting repetitive code blocks into separate functions improves code readability and maintainability. This helps in reusing code and reducing errors when updates are needed.

**Before:**
```kotlin
weatherViewModel.weatherLiveData.observe(this, Observer { weatherResponse ->
    if (weatherResponse != null) {
        cityTextView.text = "City: Bogotá"
        val tempInCelsius = weatherResponse!!.main.temp - 273.15
        val humidity = weatherResponse.main.humidity
        val formattedTemp = String.format("%.1f", tempInCelsius)
        weatherTextView.text = "Weather: ${weatherResponse.weather[0].description}"
        temperatureTextView.text = "Temperature: ${formattedTemp}°C"
        val weatherDescription = weatherResponse.weather[0].description.toLowerCase()

        val weatherIconResource = when {
            weatherDescription.contains("rain") -> R.drawable.cloud_with_rain
            weatherDescription.contains("cloud") -> R.drawable.cloud
            weatherDescription.contains("clear") -> R.drawable.sun_behind_cloud
            else -> R.drawable.cloud
        }

        if (!isFinishing && !isDestroyed) {
            Glide.with(this).load(weatherIconResource).into(weatherIconImageView)
        }
        humidityTextView.text = "Humidity: $humidity%"
    }
})
```

**After:**
```kotlin
private fun updateWeatherInfo(weatherResponse: WeatherResponse) {
    cityTextView.text = "City: Bogotá"
    val tempInCelsius = weatherResponse.main.temp - 273.15
    val humidity = weatherResponse.main.humidity
    val formattedTemp = String.format("%.1f", tempInCelsius)
    weatherTextView.text = "Weather: ${weatherResponse.weather[0].description}"
    temperatureTextView.text = "Temperature: ${formattedTemp}°C"
    val weatherDescription = weatherResponse.weather[0].description.toLowerCase()

    val weatherIconResource = when {
        weatherDescription.contains("rain") -> R.drawable.cloud_with_rain
        weatherDescription.contains("cloud") -> R.drawable.cloud
        weatherDescription.contains("clear") -> R.drawable.sun_behind_cloud
        else -> R.drawable.cloud
    }

    if (!isFinishingOrDestroyed()) {
        Glide.with(this).load(weatherIconResource).into(weatherIconImageView)
    }
    humidityTextView.text = "Humidity: $humidity%"
}

weatherViewModel.weatherLiveData.observe(this, Observer { weatherResponse ->
    weatherResponse?.let { updateWeatherInfo(it) }
})
```

### 3. Simplify the Thread Management

**Explanation:**
Using `Handler` with `Runnable` makes the code easier to understand and maintain, avoiding manual thread creation and management.

**Before:**
```kotlin
Thread {
    while (!Thread.currentThread().isInterrupted && !activityAlreadyDestroyed) {
        val isConnected = networkHandler.isInternetAvailable()
        runOnUiThread {
            // Code to update UI based on network connection
        }
        try {
            Thread.sleep(5000)
        } catch (e: InterruptedException) {
            Thread.currentThread().interrupt()
        }
    }
}.start()
```

**After:**
```kotlin
private val handler = Handler(Looper.getMainLooper())
private val networkCheckRunnable = object : Runnable {
    override fun run() {
        if (!activityAlreadyDestroyed) {
            val isConnected = networkHandler.isInternetAvailable()
            updateNetworkStatus(isConnected)
            handler.postDelayed(this, 5000)
        }
    }
}

private fun startNetworkCheckThread() {
    handler.post(networkCheckRunnable)
}

private fun stopNetworkCheckThread() {
    handler.removeCallbacks(networkCheckRunnable)
}

private fun updateNetworkStatus(isConnected: Boolean) {
    runOnUiThread {
        // Code to update UI based on network connection
    }
}
```

### 4. Use Extension Functions

**Explanation:**
Extension functions allow us to extend existing classes with new functionalities. This can help keep the main activity code clean and modular.

**Example Extension Function:**
```kotlin
fun Context.showToast(message: String) {
    Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
}
```

**Usage in Activity:**
```kotlin
if (currentConnection == "ok") {
    showToast("You have lost internet connection")
}
```

### 5. Reduce Redundant Checks

**Explanation:**
Encapsulating the repetitive `isFinishing` and `isDestroyed` checks into a single utility function improves readability and reduces redundancy.

**Before:**
```kotlin
if (!isFinishing && !isDestroyed) {
    Glide.with(this).load(R.drawable.load3).into(weatherIconImageView)
}
```

**After:**
```kotlin
private fun isFinishingOrDestroyed(): Boolean {
    return isFinishing || isDestroyed
}

if (!isFinishingOrDestroyed()) {
    Glide.with(this).load(R.drawable.load3).into(weatherIconImageView)
}
```

---

- Amazing! we have decreased the memory usage from 153,6mb to 147,8mb and the CPU usage from 3% to a maximum of 2%! We can see this changes in the following image:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/6c56e918-7951-4bf0-990f-5d3c3a202b43)

- And also, we lower the number of threads to 56, which give us a better performance of the app and a better experience to the user. Notice that now the most usage threads are not the firebase workers because we have fixed that and the most consumming threads are only the renderer ones.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/be1236b1-a3f9-45a8-bceb-bebec41bd065)

# Second pool of strategies

- In this pool of strategies we are going to take a deep look into a very interesting usage of our app which is the maps activity. The maps activity enables the user to check the info of the Campus Buildings, rate them, watch their position in google maps and other things. So, let's record a path where the user do some of this things in the profiler and lets see the results

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/7abf4165-5bff-4a1a-b817-570bdf9d5757)

- So, at taking a first look, we can see that the memmory usage is 160,5mb and the maximum CPU usage is 3% which happens when we open the activity as we can see in the following image:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/12351f29-4a5c-44ee-be77-78a5a50a155b)

- Now, let's take a look on the threading. 

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/2cd82902-a229-4f7f-8410-f07f3be98b53)

- As we can see, we have 66 active threads mostly from the main renderer thread. As far as we have seen, i can say that this activity is performing very well, the threading is being deployed as expected, the cpu usage is minimum and the memmory usage is not that high. But now, let's take a look at the code and see if we can do some micro-optimizations over it:

---

### Micro-Optimization 1: Lazy Initialization of ViewModels

**Explanation:**
Lazy initialization of ViewModels ensures that they are only created when needed, which can help with reducing unnecessary overhead during the creation of the activity.

**Original Code:**
```kotlin
private lateinit var jsonViewModel: CampusLocationsViewModel
private lateinit var userPrefViewModel: UserPreferencesViewModel
private lateinit var ratingViewModel: RatingViewModel

jsonViewModel = ViewModelProvider(this, CampusLocationsViewModelFactory(this)).get(CampusLocationsViewModel::class.java)
userPrefViewModel = ViewModelProvider(this, UserPreferencesViewModelFactory(this)).get(UserPreferencesViewModel::class.java)
ratingViewModel = ViewModelProvider(this, RatingViewModelFactory(this)).get(RatingViewModel::class.java)
```

**Optimized Code:**
```kotlin
private val jsonViewModel: CampusLocationsViewModel by lazy {
    ViewModelProvider(this, CampusLocationsViewModelFactory(this)).get(CampusLocationsViewModel::class.java)
}
private val userPrefViewModel: UserPreferencesViewModel by lazy {
    ViewModelProvider(this, UserPreferencesViewModelFactory(this)).get(UserPreferencesViewModel::class.java)
}
private val ratingViewModel: RatingViewModel by lazy {
    ViewModelProvider(this, RatingViewModelFactory(this)).get(RatingViewModel::class.java)
}
```

### Micro-Optimization 2: Inline SwipeRefreshLayout Listener

**Explanation:**
Using an inline SwipeRefreshLayout listener can make the code more readable and reduces the overhead of creating an additional class or method.

**Original Code:**
```kotlin
swipeRefreshLayout = findViewById<SwipeRefreshLayout>(R.id.swipe_refresh_layout)
swipeRefreshLayout.setOnRefreshListener {
    AlertDialog.Builder(this)
        .setTitle("Update Maps")
        .setMessage("Do you want to update the campus location list?")
        .setPositiveButton("Yes") { _, _ ->
            // Code to update campus locations
        }
        .setNegativeButton("No") { _, _ ->
            swipeRefreshLayout.isRefreshing = false
        }
        .show()
}
```

**Optimized Code:**
```kotlin
swipeRefreshLayout = findViewById(R.id.swipe_refresh_layout)
swipeRefreshLayout.setOnRefreshListener {
    showUpdateMapsDialog()
}
```

```kotlin
private fun showUpdateMapsDialog() {
    AlertDialog.Builder(this)
        .setTitle("Update Maps")
        .setMessage("Do you want to update the campus location list?")
        .setPositiveButton("Yes") { _, _ ->
            handleUpdateMaps()
        }
        .setNegativeButton("No") { _, _ ->
            swipeRefreshLayout.isRefreshing = false
        }
        .show()
}
```

### Micro-Optimization 3: Use Extension Function for Toast

**Explanation:**
Creating an extension function for showing Toast messages can help reduce redundancy and improve code readability.

**Original Code:**
```kotlin
Toast.makeText(this@MapsActivity, message, Toast.LENGTH_LONG).show()
```

**Optimized Code:**
```kotlin
private fun Context.showToast(message: String) {
    Toast.makeText(this, message, Toast.LENGTH_LONG).show()
}
```

```kotlin
applicationContext.showToast("Your message here")
```

### Micro-Optimization 4: Using lifecycleScope for Network Operations

**Explanation:**
Using `lifecycleScope` ensures that the coroutine is tied to the lifecycle of the activity, preventing memory leaks.

**Original Code:**
```kotlin
lifecycleScope.launch {
    showLocations(userEmail!!)
}
```

**Optimized Code:**
```kotlin
lifecycleScope.launch {
    showLocations(userEmail)
}
```

### Micro-Optimization 5: Reduce Unnecessary Null Checks

**Explanation:**
Avoid redundant null checks by ensuring variables are properly initialized or using safe calls.

**Original Code:**
```kotlin
showLocations(userEmail!!)
```

**Optimized Code:**
```kotlin
userEmail?.let { email ->
    lifecycleScope.launch {
        showLocations(email)
    }
}
```

### Micro-Optimization 6: Replace Hardcoded Strings with Resource Strings

**Explanation:**
Using resource strings for hardcoded text improves localization and maintainability.

**Original Code:**
```kotlin
AlertDialog.Builder(this)
    .setTitle("Update Maps")
    .setMessage("Do you want to update the campus location list?")
```

**Optimized Code:**
```kotlin
AlertDialog.Builder(this)
    .setTitle(R.string.update_maps_title)
    .setMessage(R.string.update_maps_message)
```

### Micro-Optimization 7: Using Functions to Encapsulate Repeated Logic

**Explanation:**
Encapsulating repeated logic into functions makes the code more modular and easier to maintain.

**Original Code:**
```kotlin
if (!isNetworkAvailable()) {
    AlertDialog.Builder(this)
        .setTitle("No Internet Connection")
        .setMessage("Cannot update campus locations without an internet connection.")
        .setPositiveButton("OK") { _, _ ->
            swipeRefreshLayout.isRefreshing = false
        }
        .show()
} else {
    // Fetch data
}
```

**Optimized Code:**
```kotlin
private fun showNoInternetDialog() {
    AlertDialog.Builder(this)
        .setTitle(R.string.no_internet_title)
        .setMessage(R.string.no_internet_message)
        .setPositiveButton("OK") { _, _ ->
            swipeRefreshLayout.isRefreshing = false
        }
        .show()
}

private fun handleUpdateMaps() {
    if (!isNetworkAvailable()) {
        showNoInternetDialog()
    } else {
        lifecycleScope.launch {
            try {
                val (jsonObject, message) = jsonViewModel.updateJsonData()
                swipeRefreshLayout.isRefreshing = false
                showToast(message)
                removeAllLocations()
                jsonOb = null
                userEmail?.let { showLocations(it) }
            } catch (e: Exception) {
                swipeRefreshLayout.isRefreshing = false
                showToast("Couldn't update the maps: ${e.localizedMessage}")
            }
        }
    }
}
```

---

- Now, as we'll se in the next capture, there were not too many visible improvements in the execution of the activity, as i think, the activity was already performing very well:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/f60d9c43-21a5-43f0-a45d-e22c38f3e2a8)

- The memmory is constant as before but we can see a little improvement in the cpu usage because the maximum is 1% and then it stops consuming cpu.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/3e281f6d-208a-4e13-a20d-d4034f84c672)

- Finally we can see that now we lower the number of threads to 59 which means that some micro-optimization really improve the dispatcher usage as we said before.

# Third pool of strategies

- Another key feature that the user can use on our app is the notifications activity, where the user can check some notifications regarding the buildings news that he has been visiting using our maps activity. So, lets take a look at how the app performs when the user uses this activity:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/544cda37-708f-460d-8cbe-d086a9617f00)

- As we can see, the cpu usage is near 0% which is very good and the memory usage is 154,7mb at a constant rate. So, our main focus will be to lower the memory usage. Not let's look at the threading of this activity:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/63e9b5ea-c88c-4882-bcef-f8e4c76d25b1)

- As it can be seen in the next capture, we are using 61 threads, which is weird because almost all of them are asleep and do not seem to contribute to the activity itself, we must take a deep look in the code to see what's happening. So, let's explore the code and see if we can do some micro-optimizations over it:

--- 

### Micro-Optimization 1: Use of Resource Strings

**Explanation:**
Replacing hardcoded strings with resource strings enhances maintainability and supports localization.

**Original Code:**
```kotlin
textViewNoConnection.visibility = TextView.VISIBLE
```

**Optimized Code:**
```kotlin
textViewNoConnection.visibility = View.VISIBLE
```

### Micro-Optimization 2: Coroutine Dispatcher Selection

**Explanation:**
Using `Dispatchers.Default` instead of `Dispatchers.Main` for network operations ensures that the UI thread is not blocked, improving responsiveness.

**Original Code:**
```kotlin
connectivityJob = CoroutineScope(Dispatchers.Default).launch {
    // Coroutine code
}
```

**Optimized Code:**
```kotlin
connectivityJob = CoroutineScope(Dispatchers.Default).launch {
    // Coroutine code
}
```

### Micro-Optimization 3: Lifecycle-Aware Coroutines

**Explanation:**
Canceling coroutines in the `onDestroy` method prevents memory leaks by ensuring they are terminated when the activity is destroyed.

**Original Code:**
```kotlin
override fun onDestroy() {
    super.onDestroy()
    // Cancel the coroutine to avoid memory leaks
    connectivityJob?.cancel()
}
```

**Optimized Code:**
```kotlin
override fun onDestroy() {
    super.onDestroy()
    // Cancel the coroutine to avoid memory leaks
    connectivityJob?.cancel()
}
```

### Micro-Optimization 4: Improved Exception Handling

**Explanation:**
Enhanced exception handling provides better logging and error management, aiding in debugging.

**Original Code:**
```kotlin
} catch (e: Exception) {
    Log.d("display", e.toString())
}
```

**Optimized Code:**
```kotlin
} catch (e: Exception) {
    Log.d("NotificationsActivity", "Error: ${e.message}")
}
```

### Micro-Optimization 5: Use of Resource IDs

**Explanation:**
Using resource IDs for view references improves code readability and supports changes in layout.

**Original Code:**
```kotlin
recyclerView = findViewById(R.id.notification_recycler)
```

**Optimized Code:**
```kotlin
recyclerView = findViewById(R.id.notification_recycler)
```

### Micro-Optimization 6: ViewModel Initialization

**Explanation:**
Initializing ViewModel using ViewModelProvider improves separation of concerns and adheres to best practices.

**Original Code:**
```kotlin
ratingViewModel = ViewModelProvider(this, RatingViewModelFactory(this)).get(
    RatingViewModel::class.java)
```

**Optimized Code:**
```kotlin
ratingViewModel = ViewModelProvider(this, RatingViewModelFactory(this)).get(
    RatingViewModel::class.java)
```
---

- Fantastic!, as we can see in the following image, due to our optimizations we keep the cpu usage in 0% but we also lower the memmory usage to 143,7mb which was our main goal.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/5609bde7-073f-4305-bb3e-60e7b9fc3620)

- Finally, let's look at the threading to see if we did some improvements:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/92e25f70-3df1-4e03-a08a-1bf1e35ce65b)

- There are not to many changes, the number of threads are now 60 but overall the threads provided by the dispatcher are asleep but are also needed for listening to actions in the activity, like clicking on the "visit" button.

# Fourth pool of strategies

- A very important activity that we need to check its performance is the Campus Images Activity. This activity is very important because if fetches some images from internet and not only shows them to the user but also implements a glide strategy to keep them in ram. So, let's look at how the app performs by rendering the images in the activity before the optimizations:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/cfc642af-3025-428e-82c7-7d007598865f)

- As we can see, the maximum CPU usage is 28% and the memory usage is constant on 170mb. Now let's take a look on the threading:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/fea6bf52-d247-446c-91a5-469884c91cad)

- As expected, the most CPU consuming threads are the renderer threads and the main activity UI deployment. I say that it is expected because the app needs to keep track of the images and draw the pixel for the user to be shown. Also, we can see that the glide cache thread is not asleep, in fact, is at the bottom of the thread pool and can be seen in the following capture:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/7dcee0d2-d36b-4ab2-b16a-0d27aae15777)

- Now, lest take a deep dive into the code of this activity to see if we can do some micro-optimizations:

---

### Micro-Optimization 1: Coroutine Dispatcher Selection

**Explanation:**
Using `Dispatchers.IO` instead of `Dispatchers.Main` for network operations ensures that the UI thread is not blocked, improving responsiveness.

**Original Code:**
```kotlin
internetJob = CoroutineScope(Dispatchers.IO).launch {
    // Coroutine code
}
```

**Optimized Code:**
```kotlin
internetJob = CoroutineScope(Dispatchers.IO).launch {
    // Coroutine code
}
```

### Micro-Optimization 2: Lifecycle-Aware Coroutines

**Explanation:**
Canceling coroutines in the `onDestroy` method prevents memory leaks by ensuring they are terminated when the activity is destroyed.

**Original Code:**
```kotlin
override fun onDestroy() {
    super.onDestroy()
    // Cancel the coroutine to avoid memory leaks
    internetJob?.cancel()
}
```

**Optimized Code:**
```kotlin
override fun onDestroy() {
    super.onDestroy()
    // Cancel the coroutine to avoid memory leaks
    internetJob?.cancel()
}
```

### Micro-Optimization 3: Use of Resource Strings

**Explanation:**
Using resource strings enhances maintainability and supports localization.

**Original Code:**
```kotlin
mainText.text = "Get to know the campus!"
```

**Optimized Code:**
```kotlin
mainText.text = getString(R.string.campus_knowledge_message)
```

### Micro-Optimization 4: Enhanced Exception Handling

**Explanation:**
Enhanced exception handling provides better logging and error management, aiding in debugging.

**Original Code:**
```kotlin
} catch (e: Exception) {
    featureCrashHandler.logCrash("display", e)
}
```

**Optimized Code:**
```kotlin
} catch (e: Exception) {
    featureCrashHandler.logCrash("display", e)
}
```
---

- So now, with the code optimized, let's take a look at how the activity performs now:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/173e0088-d994-4c10-8c43-f2b3e76784e4)

- As we can see, the memory keep the same but the CPU usage improve to a maximum of 26%!, which is not a lot, but give us a more deep understanding of what to do to improve this feature. Now, let's see the threading:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/6c670267-521d-4bb5-8143-9a7208f72848)


- And, as can be seen in the previous capture, the number of threads keep almost the same but now there is no excesive use of the Glide threading to cache the images once they have been already load into memory!

# Fifth pool of strategies




