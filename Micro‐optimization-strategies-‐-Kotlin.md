# First pool of strategies

- First, let's take a look to what the profiler is telling us when we are using the main menu activity, which is the main menu of the application.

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

# Second strategies pool




