### 1. Campus location local storage

- The storage type utilized in this strategy is the app's private internal storage. This storage area is accessible only to the app itself and is not accessible by other apps or users. In this strategy, the JSON containing the campus locations data is retrieved and stored locally using a FileOutputStream, writing the data to a file located in the app's private storage directory. This ensures data security and privacy, as the data is confined within the app's sandboxed environment.

- Implemented by: 

    - Kotlin: _Daniel Felipe Vargas_