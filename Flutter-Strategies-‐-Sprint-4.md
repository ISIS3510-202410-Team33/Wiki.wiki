 # Eventual connectivity strategies

### 1. Strategy for the new feature "Courses"

```dart

  void _startInternetCheckIsolate() async {
    print("Creating isolate...");
    _isolate =
        await Isolate.spawn(_checkInternetIsolate, _receivePort.sendPort);
    print("Isolate Created ");
    // Escuchar el puerto para recibir mensajes del Isolate.
    _receivePort.listen((dynamic data) {
      if (_started) {
        if (_isConnected != data) {
          print("Cambio conexion: ${data ? 'Conectado' : 'Desconectado'}");
          spreadConnectionState(data);
        }
      }
      else {
        spreadConnectionState(data);
      }
      _started = true;
      _isConnected = data;
    });
  }

  // Método que se ejecutará en el Isolate.
  static void _checkInternetIsolate(SendPort sendPort) {
    Timer.periodic(const Duration(seconds: 1), (timer) async {
      bool isConnected = await _checkInternetConnection();
      sendPort.send(isConnected);
    });
  }

  // Método para verificar la conexión a Internet.
  static Future<bool> _checkInternetConnection() async {
    try {
      final result = await InternetAddress.lookup("google.com").timeout(const Duration(seconds: 3));
    
      if (result.isNotEmpty && result[0].rawAddress.isNotEmpty) {
        return true;
      } else {
        return false;
      }
    }  catch (_) {
      return false;
    }
  }

  //Llamar este metodo para verificar si hay conexión a internet, de manera independiente al isolate.
  Future<bool> isInternetConnected() async {
    bool value = await _checkInternetConnection();
    return value;
  }

  bool isConnected() {
    return _isConnected;
  }

  void disposeConnection() {
    _receivePort.close();
    _isolate.kill();
  }

  void spreadConnectionState(bool state) {
    notify(ConnectionEvent(connection: state)) ;
  }
}

class ConnectionEvent extends ViewEvent {
  bool connection;
  ConnectionEvent({required this.connection}) : super("ConnectionEvent");
}

```

The `listenToNetworkChanges()` function utilizes Kotlin Coroutines to continuously monitor network connectivity:

1. **CoroutineScope**: It starts a coroutine within the main dispatcher, ensuring that the UI updates are performed on the main thread.

2. **isActive Check**: The coroutine runs indefinitely until it's explicitly canceled (`isActive` property remains true).

3. **Network Availability Check**: It calls the `isNetworkAvailable()` function to determine the current network status.

4. **UI Update**: If there's a change in connectivity status compared to the previous state (`currentlyConnected != isConnected`), it updates the `isConnected` flag and adjusts the UI accordingly. For example, if the network is disconnected, it makes the snackbar visible to notify the user.

5. **Delay**: It pauses execution for a specified interval (in this case, 2000 milliseconds or 2 seconds) before rechecking the connectivity status. This prevents excessive battery drain and network traffic.

The `isNetworkAvailable()` function verifies if there's an active network connection and if it's capable of transmitting data over Wi-Fi or cellular networks:

1. **Active Network Retrieval**: It retrieves the active network using the `ConnectivityManager`.

2. **Network Capabilities**: It obtains the network capabilities associated with the active network.

3. **Capability Check**: It checks if the network supports either Wi-Fi or cellular transmission, indicating that it's available for data transfer.

The `onDestroy()` method ensures proper cleanup when the activity is destroyed. It cancels all coroutines started within the `CoroutineScope` associated with the main dispatcher:

1. **Superclass Invocation**: It calls the superclass's `onDestroy()` method to perform any additional cleanup tasks.

2. **Coroutine Cancellation**: It cancels all coroutines initiated within the main dispatcher's scope using `cancel()` method. This prevents any lingering coroutine executions after the activity is no longer active, avoiding potential memory leaks.

By implementing this connectivity strategy, the `CoursesActivity` ensures that it stays informed about network changes and provides timely feedback to the user. The use of Kotlin Coroutines allows for efficient asynchronous programming, enabling continuous network monitoring without blocking the UI thread. Additionally, proper cleanup during activity destruction promotes resource efficiency and prevents potential issues associated with background operations.










# Local storage strategies

### 1. Strategy for the new feature "Courses"

The local storage strategy employed in the `CourseRepository` utilizes a combination of file-based storage for efficient data retrieval and persistence. The repository stores course data locally in a file named "courses.txt" within the app's internal storage directory. Each course entry is represented as a comma-separated line containing the course's attributes such as name, professor, room, and schedule.

```kotlin
val file = File(context.filesDir, "courses.txt")
FileOutputStream(file, true).bufferedWriter().use { out ->
    out.write("${course.courseName},${course.professor},${course.room},${course.schedule}")
    out.newLine()
}
```

- **File Creation**: The repository creates or accesses the "courses.txt" file in the app's internal storage directory.

- **Data Serialization**: Course objects are serialized into strings and written to the file in a comma-separated format.





# Multi-threading strategies

### 1. Strategy for the new feature "Courses"

Kotlin Coroutines are lightweight threads that simplify asynchronous programming by providing a way to write non-blocking code sequentially. They are particularly useful for handling long-running tasks such as network operations, database queries, and I/O operations without blocking the main thread.


```kotlin
CoroutineScope(Dispatchers.Main).launch {
    // Asynchronous code block
}
```

- **CoroutineScope**: It defines the scope in which coroutines are launched. In this case, coroutines are launched in the main dispatcher scope, ensuring that UI updates are performed on the main thread.

- **Dispatchers.Main**: It specifies that the coroutine should run on the main thread, making it suitable for updating UI elements.

- **launch**: It launches a new coroutine within the specified scope.

Certain operations, such as network requests and database queries, are resource-intensive and should be executed off the main thread to prevent UI freezes. Kotlin Coroutines allow these tasks to be dispatched to background threads seamlessly.

```kotlin
CoroutineScope(Dispatchers.IO).launch {
    // Background task
}
```

- **Dispatchers.IO**: It dispatches the coroutine to the I/O thread pool, which is optimized for I/O-bound tasks like network operations and file I/O.


Proper coroutine cancellation is essential to avoid memory leaks and resource wastage. In the `CoursesActivity`, coroutines are cancelled when the activity is destroyed to clean up resources and prevent unnecessary background operations.

```kotlin
override fun onDestroy() {
    super.onDestroy()
    CoroutineScope(Dispatchers.Main).cancel()
}
```

- **cancel()**: It cancels all coroutines within the specified scope, ensuring that no lingering coroutines continue to execute after the activity is destroyed.

By leveraging Kotlin Coroutines for multi-threading, the `CoursesActivity` achieves efficient asynchronous programming and background task execution while maintaining UI responsiveness. The use of coroutines simplifies concurrency management and promotes clean, readable code, enhancing the overall maintainability of the application. Additionally, proper coroutine cancellation ensures resource efficiency and prevents potential issues associated with background thread leaks.






# Caching strategies

### 1. Strategy for the new feature "Courses"

To improve performance and reduce file I/O operations, the repository employs an LRU (Least Recently Used) cache to store recently accessed course data in memory. This cache helps minimize disk reads by storing frequently accessed courses locally in memory.


```kotlin
private val courseCache = LruCache<String, List<Course>>(10)
```

- **LRU Cache Initialization**: An LRU cache is initialized with a maximum size of 10 entries.

- **Cache Operations**: The repository caches course data retrieved from the file and updates the cache when new courses are saved or accessed.


When retrieving course data, the repository first attempts to fetch it from the in-memory cache. If the cache is empty or outdated, it reads the data from the file. This strategy ensures that frequently accessed data is readily available in memory, reducing access latency.

```kotlin
fun getCourses(): List<Course> {
    val cachedCourses = getCoursesFromCache()
    return if (cachedCourses.isNotEmpty()) {
        cachedCourses
    } else {
        val courses = getCoursesFromFile()
        courseCache.put("courses", courses)
        courses
    }
}
```

- **Cache Lookup**: The repository checks the cache for the presence of course data.

- **Cache Miss Handling**: If the cache is empty or outdated, it reads the data from the file and updates the cache with the retrieved data.


By combining file-based storage with in-memory caching, the `CourseRepository` achieves efficient data persistence and retrieval. The use of file storage ensures data durability, while the LRU cache enhances performance by reducing disk reads and keeping frequently accessed data readily available in memory. This local storage strategy strikes a balance between data persistence and performance optimization, providing a robust foundation for managing course data within the application.

