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
Isolate Initialization (_startInternetCheckIsolate):
This method sets up an isolate to monitor Internet connectivity. It comprises several steps:

Isolate Creation:

The _startInternetCheckIsolate() function initializes an isolate using Isolate.spawn. This ensures that Internet connectivity monitoring operates in a separate process, preventing it from blocking the main thread.
Port Listening:

It establishes a ReceivePort to listen for messages from the isolate. Upon receiving a message, it checks for changes in the Internet connection status and triggers appropriate actions.
Connection Monitoring:

Within the isolate, the _checkInternetIsolate function executes periodic checks for Internet connectivity using a timer. This function continuously sends the connection status to the receiving port.
Isolate Function (_checkInternetIsolate):
This function runs inside the isolate and is responsible for periodically checking Internet connectivity.

Periodic Check:

It utilizes a Timer.periodic function to repeatedly perform Internet connectivity checks at regular intervals.
Connection Verification:

The _checkInternetConnection function is called within the timer's execution. It verifies Internet connectivity by attempting to lookup the "google.com" address with a timeout of 3 seconds.
Internet Connectivity Verification (_checkInternetConnection):
This function verifies Internet connectivity by attempting to resolve the "google.com" address.

Lookup Attempt:

It uses InternetAddress.lookup to resolve the "google.com" address.
Timeout Handling:

A timeout of 3 seconds is set for the lookup operation to prevent blocking. If the lookup succeeds and returns a non-empty result, it confirms Internet connectivity.
Utility Methods:
isInternetConnected():

This method allows independent checking of Internet connectivity without involving the isolate.
isConnected():

It retrieves the current Internet connection status.
disposeConnection():

Cleans up resources associated with the connection monitoring, including closing the receive port and terminating the isolate.
Event Notification (spreadConnectionState):
This method notifies listeners about changes in the Internet connection status by emitting a ConnectionEvent.

ConnectionEvent Class:
This class defines an event structure to encapsulate changes in the Internet connection status. It includes a boolean field connection to represent the current connection state.

In summary, this Dart code efficiently manages Internet connectivity monitoring using isolates, ensuring non-blocking behavior and providing flexibility for handling connection changes. The structured approach allows for clear understanding and maintenance of the codebase.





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

