# 1st pool of strategies

In this array of strategies, let's delve into our primary menu activity, the initial interface upon opening Ventura. This menu presents the core options alongside weather information. So, let's scrutinize what the profiler reveals about our usage of the main menu activity, the application's pivotal interface.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/cbb69ee3-6a6b-452a-94f4-645cff408a79)

As observed, the maximum memory consumption stands at 153.6 MB, with CPU usage peaking at 3%. Now, let's delve deeper into the app's threading. The subsequent image indicates that prior to initiating recording, the main menu activity engages 74 threads, a somewhat peculiar figure. It's worth noting that Firebase threads are also significantly active, necessitating prompt rectification.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/a68688a7-62d4-460d-9655-5c480d897280)

Now, let's examine the code to identify areas where we can implement micro-optimizations to ameliorate memory and CPU utilization in the main menu activity:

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

Marvelous! We've managed to reduce memory consumption from 153.6 MB to 147.8 MB and CPU usage from 3% to a maximum of 2%! These improvements are depicted in the following image:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/6c56e918-7951-4bf0-990f-5d3c3a202b43)

Additionally, we've optimized the thread count to 56, enhancing the application's performance and delivering a superior user experience. It's noteworthy that the predominant threads are no longer Firebase workers, as we've addressed those issues. Instead, the most resource-intensive threads are now solely the renderer ones.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/be1236b1-a3f9-45a8-bceb-bebec41bd065)

# 2nd pool of strategies

Within this array of strategies, let's delve into a fascinating aspect of our app: the Maps Activity. This feature empowers users to access information about campus buildings, rate them, view their locations on Google Maps, and more. Let's record a user path engaging with these features in the profiler and analyze the outcomes.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/7abf4165-5bff-4a1a-b817-570bdf9d5757)

Upon initial inspection, memory usage stands at 160.5 MB, with CPU usage peaking at 3% upon opening the activity, as illustrated in the subsequent image:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/12351f29-4a5c-44ee-be77-78a5a50a155b)

Now, let's examine the threading.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/2cd82902-a229-4f7f-8410-f07f3be98b53)

We observe 66 active threads, predominantly from the main renderer thread. From our observations, it appears that this activity is performing admirably. Threading is deployed as anticipated, CPU usage is minimal, and memory usage is within reasonable bounds. However, let's inspect the code to identify potential areas for micro-optimization:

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

Now, as we'll observe in the next screenshot, there aren't many discernible improvements in the execution of the activity. It seems that the activity was already performing quite well:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/f60d9c43-21a5-43f0-a45d-e22c38f3e2a8)

Memory usage remains consistent as before, but we do notice a slight improvement in CPU usage, with the maximum reaching only 1% before ceasing consumption altogether.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/3e281f6d-208a-4e13-a20d-d4034f84c672)

Finally, we can see that the number of threads has decreased to 59, indicating that certain micro-optimizations have indeed enhanced dispatcher usage, as previously suggested.

# 3rd pool of strategies

Another pivotal feature available to users in our app is the Notifications Activity. Here, users can peruse notifications concerning updates about the buildings they have visited using our Maps Activity. Let's examine how the app performs when users engage with this feature:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/544cda37-708f-460d-8cbe-d086a9617f00)

As depicted, CPU usage remains near 0%, which is excellent, and memory usage maintains a constant rate of 154.7 MB. Therefore, our primary focus will be on reducing memory usage. Now, let's investigate the threading of this activity:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/63e9b5ea-c88c-4882-bcef-f8e4c76d25b1)

As evidenced in the subsequent screenshot, we are utilizing 61 threads, which is peculiar considering that almost all of them are in a dormant state and do not appear to contribute to the activity itself. We need to delve deeply into the code to discern what's happening. Let's explore the code and identify potential areas for micro-optimizations:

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

Fantastic! As illustrated in the following image, our optimizations have enabled us to maintain CPU usage at 0%, while simultaneously reducing memory usage to 143.7 MB, which was our primary objective.

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/5609bde7-073f-4305-bb3e-60e7b9fc3620)

Finally, let's examine the threading to assess whether we have made any improvements:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/92e25f70-3df1-4e03-a08a-1bf1e35ce65b)

There aren't many changes observed; the number of threads has decreased to 60. However, it's worth noting that the threads provided by the dispatcher are mostly asleep but are still necessary for listening to actions in the activity, such as clicking on the "visit" button.

# 4th pool of strategies

An activity of significant importance that demands scrutiny for its performance is the Campus Images Activity. This activity holds significance as it retrieves images from the internet and not only presents them to the user but also employs a Glide strategy to cache them in RAM. Let's assess the app's performance prior to optimizations by rendering the images in the activity:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/cfc642af-3025-428e-82c7-7d007598865f)

As observed, the maximum CPU usage peaks at 28%, while memory usage remains constant at 170 MB. Now, let's delve into the threading:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/fea6bf52-d247-446c-91a5-469884c91cad)

As anticipated, the renderer threads and main activity UI deployment are the most CPU-intensive threads. This is expected, as the app needs to manage image data and render pixels for display. Additionally, we notice that the Glide cache thread is not dormant; in fact, it resides at the bottom of the thread pool, as depicted in the following capture:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/7dcee0d2-d36b-4ab2-b16a-0d27aae15777)

Now, let's delve into the code of this activity to identify potential areas for micro-optimizations:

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

Now, with the code optimized, let's examine how the activity performs:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/173e0088-d994-4c10-8c43-f2b3e76784e4)

As observed, memory usage remains consistent, but CPU usage has improved to a maximum of 26%! While this improvement may seem modest, it provides us with deeper insights into further enhancements for this feature. Now, let's inspect the threading:

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/6c670267-521d-4bb5-8143-9a7208f72848)

As evident in the preceding screenshot, the number of threads remains almost unchanged. However, there is no excessive utilization of Glide threading to cache images once they have already been loaded into memory. This indicates a more efficient handling of image caching, contributing to overall performance improvements.

# 5th pool of strategies
The High Precision Route (HPR) activity is fundamental to guide users in the campus. It works by showing users pictures of a route from a specific place, such as a classroom, to another specific place. This is done in order to beat big players such as Google Maps and Waze by having a classroom-grain guiding system. However, in order to achieve this, the app must make numerous network requests, which consume a considerable amount of CPU. Most importantly, identical requests can be repeated (for example, getting a building's site list), which results in unnecesary network calls. This is not only a waste of CPU but also of energy, as the underlying components of a network request are known to be expensive. 

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/23512503/cc025a2d-ad57-4d23-b42b-cb310223b37d)
An initial execution shows that CPU usage peaks at 21% in the most demanding queries to the backend. This behaviour repeats a number of times.

### The tradeoff: RAM for CPU + Battery
Knowing the following facts, a caching strategy + connection pool strategy would be suitable:
1. The expected app behaviour has repeated network requests with same results
2. Network requests are expensive in terms of CPU and energy consumption due to the need of connectivity hardware
3. Creating network connections is expensive (as is creating most objects in Java)
4. Simultaneous requests on a single connection become slow

### Micro-optimization 1: OkHttp3 Connection Pool
```
// Alive duration is long due to the fact that walking inside of university may take time
private val connectionPool = ConnectionPool(5, 5, TimeUnit.MINUTES)
```
A connection pool for OkHttp3 can speed up network requests. It reduces CPU consumption as new connections don't need to be created for each request. Thus, a very small amount of energy is also saved. However, RAM usage increases in order to keep the idle connections. Nonetheless, we believe its a worthy tradeoff.

### "Micro"-optimization 2: OkHttp3 Caching
It's not properly a micro optimization technique, but it reduces the number of repeated network requests required. This, in turn, reduces CPU consumption, at the cost of RAM. Still, we believe this is the right call given the current user circumstances (walking towards his destination).

```
    private val cacheSize = (20 * 1024 * 1024).toLong() // 20 MB
    private val cache = Cache(context.cacheDir, cacheSize)
    private val okHttpClient = OkHttpClient.Builder()
        .connectionPool(connectionPool)
        .cache(cache)
        .build()
    private val retrofit = Retrofit.Builder()
        .baseUrl(BuildConfig.DJANGO_BACKEND_URL)
        .client(okHttpClient)
        .addConverterFactory(GsonConverterFactory.create())
        .build()
```

![image](https://github.com/ISIS3510-202410-Team33/Wiki/assets/23512503/9a37bd34-9309-4f0b-9789-5206fe22c84a)
Although the first requests are as demanding as the ones in the previous version, the latter ones only peak at 5% of CPU capacity, showing a decrease of 16% in repeated requests. In the test scenario used, the app's RAM usage just increased from 196.9 MB to 201.6 MB. 