### 1. Internet Connectivity Polling Thread

- This strategy uses a Java thread that implements a polling strategy to check internet connectivity periodically. It uses a while loop to continuously check for internet connection status, updating UI components accordingly. It employs a sleep duration between each check to avoid excessive resource consumption

- Implemented by: 

    - Kotlin : _Daniel Felipe Vargas_


### 2. Campus Location retrieval Coroutines

- This strategy implements a coroutine-based ViewModel that utilizes Kotlin coroutines with viewModelScope to execute asynchronous tasks for fetching and updating JSON data (containing the campus relevant locations). It employs Dispatchers.IO for network and disk I/O operations, ensuring they don't block the main thread. The async function is used to perform concurrent tasks asynchronously, returning results as pairs of JSON data and associated messages with the result of the operation.

- Implemented by: 

    - Kotlin : _Daniel Felipe Vargas_

### 3. User authentication retrieval Coroutines

- This strategy implements a coroutine-based ViewModel that utilizes Kotlin coroutines with viewModelScope to execute asynchronous tasks to do an auto login so the user is always authenticated when the user opens the app. The coroutines suspend the function to check if the user credentials exist in the storage and throws a new job in case that they exist to auto login the user into the app. It employs Dispatchers.IO for network and disk I/O operations, ensuring they don't block the main thread. But in some suspended functions we block their scope to join them with the remaining jobs to give some hierarchy in this processes.

- Implemented by: 

    - Kotlin : _Juan Esteban Coronel_

### 4. Room coroutines + suspend functions for step counting

- This strategy utilizes Room's native support for Kotlin coroutines. This utility delays expensive database queries by using background threads, more specifically, it uses Dispatchers.IO. In addition to this, modification functions in the step counter repository are suspended (as in a suspend function), prioritizing computing power for UI tasks.


- Implemented by:

    - Kotlin: _Álvaro Bacca_
