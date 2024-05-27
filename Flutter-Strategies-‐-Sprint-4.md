 # Eventual connectivity strategies

### 1. New strategy for most of the screens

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
### `_startInternetCheckIsolate()`

The `_startInternetCheckIsolate()` method initializes an isolate to monitor Internet connectivity. Here's what it does:

1. **Isolate Creation**:
   - It initiates an isolate using `Isolate.spawn`, ensuring that Internet connectivity monitoring operates independently in a separate process.

2. **Port Listening**:
   - Establishes a `ReceivePort` to listen for messages from the isolate. Upon receiving a message, it triggers actions based on changes in the Internet connection status.

3. **Connection Monitoring**:
   - Executes periodic checks for Internet connectivity within the isolate using `_checkInternetIsolate`. These checks occur at regular intervals to ensure up-to-date status.

### `_checkInternetIsolate()`

This function runs inside the isolate and is responsible for periodically checking Internet connectivity.

1. **Periodic Check**:
   - Utilizes `Timer.periodic` to perform Internet connectivity checks at regular intervals.

2. **Connection Verification**:
   - Calls `_checkInternetConnection()` within the timer's execution to verify Internet connectivity.

### `_checkInternetConnection()`

This function verifies Internet connectivity by attempting to resolve the "google.com" address.

1. **Lookup Attempt**:
   - Uses `InternetAddress.lookup` to resolve the "google.com" address.

2. **Timeout Handling**:
   - Sets a timeout of 3 seconds for the lookup operation to prevent blocking. If successful, it confirms Internet connectivity.

### Utility Methods:

1. **`isInternetConnected()`**:
   - Enables independent checking of Internet connectivity without involving the isolate.

2. **`isConnected()`**:
   - Retrieves the current Internet connection status.

3. **`disposeConnection()`**:
   - Cleans up resources associated with connection monitoring, including closing the receive port and terminating the isolate.

### `spreadConnectionState()`

This method notifies listeners about changes in the Internet connection status by emitting a `ConnectionEvent`.

### `ConnectionEvent` Class:

Defines an event structure to encapsulate changes in the Internet connection status. The `connection` field represents the current connection state.

In summary, this Dart code effectively manages Internet connectivity monitoring using isolates, ensuring non-blocking behavior and flexibility for handling connection changes. The structured approach facilitates understanding and maintenance of the codebase.







# Local storage strategies

### 1. Strategy for the new feature "Schedule"

The local storage strategy employed in the `ScheduleRepository` utilizes SharedPreferences for efficient data retrieval and persistence. The repository stores event data locally using key-value pairs, where each event is stored with a unique identifier as the key and its attributes serialized as a JSON string.

```dart
import 'package:shared_preferences/shared_preferences.dart';

class ScheduleRepository {
  static const String _keyPrefix = 'schedule_';

  // Function to add a new event to SharedPreferences
  void addSchedule(Schedule schedule) async {
    final SharedPreferences prefs = await SharedPreferences.getInstance();
    final int nextId = prefs.getInt('next_id') ?? 0;
    final String key = '$_keyPrefix$nextId';
    final String value = jsonEncode(schedule.toJson());
    
    await prefs.setString(key, value);
    await prefs.setInt('next_id', nextId + 1);
  }
}
```

- **SharedPreferences Initialization**: The repository initializes SharedPreferences for storing event data.

- **Generating Unique Keys**: Each event is assigned a unique identifier using an incremental counter retrieved from SharedPreferences.

- **Serialization**: Event objects are serialized into JSON strings before being stored in SharedPreferences.

This strategy provides an efficient way to store and retrieve events locally using SharedPreferences in Flutter/Dart. Events are persisted on the device and can be retrieved efficiently when needed.





# Multi-threading strategies


### 1. Strategy for the new feature "Grades"

Dart Futures and asynchronous functions provide a powerful mechanism for handling concurrency in Flutter applications. Asynchronous operations, such as database queries and file I/O, can be executed concurrently without blocking the main thread, ensuring a responsive user interface.

```dart
Future<Database> get database async {
  if (_database != null) return _database!;
  _database = await _initDatabase();
  return _database!;
}
```

- **async/await**: The `get database` function is marked as asynchronous (`async`), allowing it to use `await` for non-blocking operations. It retrieves the database instance asynchronously, ensuring that it doesn't block the main thread while waiting for the database to be initialized.

```dart
Future<Database> _initDatabase() async {
  Directory documentsDirectory = await getApplicationDocumentsDirectory();
  String path = join(documentsDirectory.path, 'grades.db');
  return await openDatabase(
    path,
    version: 1,
    onCreate: _onCreate,
  );
}
```

- **async Database Initialization**: The `_initDatabase` function initializes the database asynchronously by creating a directory in the application's documents directory and opening a database file. This operation is performed asynchronously to avoid blocking the main thread.

```dart
Future<void> saveGrade(Grade grade) async {
  Database db = await instance.database;
  await db.insert('grades', grade.toJson(), conflictAlgorithm: ConflictAlgorithm.replace);
}
```

- **Asynchronous Database Operations**: Database operations, such as saving a grade, are performed asynchronously using `async/await`. This ensures that the UI remains responsive while database operations are executed in the background.

```dart
Future<List<Grade>> getGrades() async {
  Database db = await instance.database;
  final List<Map<String, dynamic>> maps = await db.query('grades');

  return List.generate(maps.length, (i) {
    return Grade.fromJson(maps[i]);
  });
}
```

- **Asynchronous Data Retrieval**: Data retrieval from the database is performed asynchronously using `async/await`. This ensures that UI updates can continue while the database query is executed in the background.

By leveraging Dart's asynchronous programming model, the `GradesRepository` achieves efficient multi-threading and background task execution while maintaining UI responsiveness. Asynchronous functions simplify concurrency management and promote clean, readable code, enhancing the overall maintainability of the application. Additionally, proper resource management ensures resource efficiency and prevents potential issues associated with blocking the main thread.




# Caching strategies

### 1. Approach for the "Courses" Feature Enhancement

In order to boost efficiency and mitigate frequent file I/O operations, the repository employs an LRU (Least Recently Used) cache to retain recently accessed course data in memory. By storing frequently accessed courses locally in memory, this caching mechanism effectively reduces the need for disk reads, thereby enhancing overall performance.

```dart
final courseCache = LruCache<String, List<Course>>(10);
```

- **Initialization of LRU Cache**: An LRU cache is initialized with a capacity of 10 entries.

- **Cache Handling**: The repository manages course data by caching it upon retrieval from the file, and updating the cache when new courses are added or accessed.

When retrieving course data, the repository first checks the in-memory cache. If the cache contains the required data and it's up-to-date, it's returned directly. Otherwise, the repository retrieves the data from the file, updates the cache, and returns the fetched data. This approach optimizes performance by ensuring that frequently accessed data is readily available in memory, thereby reducing access latency.

```dart
List<Course> getCourses() {
  final cachedCourses = getCoursesFromCache();
  if (cachedCourses.isNotEmpty()) {
    return cachedCourses;
  } else {
    final courses = getCoursesFromFile();
    courseCache.put("courses", courses);
    return courses;
  }
}
```

- **Cache Lookup**: The repository verifies the cache for the existence of course data.

- **Handling Cache Misses**: In case the cache is empty or outdated, the repository fetches the data from the file, updates the cache with the retrieved data, and returns it.

By integrating file-based storage with in-memory caching, the `CourseRepository` ensures efficient data persistence and retrieval. While file storage maintains data durability, the LRU cache enhances performance by minimizing disk reads and keeping frequently accessed data readily available in memory. This local storage strategy strikes a balance between data persistence and performance optimization, laying a robust foundation for managing course data within the application.

