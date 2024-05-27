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

### 1. Strategy for the new feature "Courses"




# Multi-threading strategies

### 1. Strategy for the new feature "Courses"






# Caching strategies

### 1. Strategy for the new feature "Courses"


