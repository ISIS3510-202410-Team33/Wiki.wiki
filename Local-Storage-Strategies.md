### 1. Campus location local storage

- The storage type utilized in this strategy is the app's private internal storage. This storage area is accessible only to the app itself and is not accessible by other apps or users. In this strategy, the JSON containing the campus locations data is retrieved and stored locally using a FileOutputStream, writing the data to a file located in the app's private storage directory. This ensures data security and privacy, as the data is confined within the app's sandboxed environment.

- Implemented by: 

    - Kotlin: _Daniel Felipe Vargas_

### 2. User credentials for the app authentication saved in user preferences storage

- The storage type utilized in this strategy is the user preferences storage. This storage is saved and fetched in a CONTEXT.private mode so we can ensure the user privacy policies. In this strategy, we save the user credentials for auto-login when the user starts the app. If the user doesn't have used the app before, we create a new key-value in the user preferences storage to save his credentiales when he either log in or sign up.

- Implemented by: 

    - Kotlin: _Juan Esteban Coronel_

### 3. User preferences of the app saved in local storage

- The storage type utilized in this strategy is the app's private internal storage. This storage area is accessible only to the app itself and is not accessible by other apps or users. In this strategy, the JSON containing the user preferences data is retrieved and stored locally using a localStorageFile.writeText, writing the data to a file located in the app's private storage directory. This ensures data security and privacy, as the data is confined within the app's sandboxed environment. Finally, it is important to remember that by user preferences we refer to the information in our external storage where we store the user's most visited sites, the best rated ones, among other things.

- Implemented by: 

    - Kotlin: _Juan Esteban Coronel_