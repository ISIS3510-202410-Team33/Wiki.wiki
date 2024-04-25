### 1. Internet Connectivity Polling Thread

- This strategy uses a Java thread that implements a polling strategy to check internet connectivity periodically. It uses a while loop to continuously check for internet connection status, updating UI components accordingly. It employs a sleep duration between each check to avoid excessive resource consumption

- Implemented by: 

    - Kotlin : _Daniel Felipe Vargas_

- Images: 

![WhatsApp Image 2024-04-23 at 3 10 27 PM](https://github.com/ISIS3510-202410-Team33/Wiki/assets/98629277/6c146d2a-47b1-4a07-af1f-c2fc57bbadff)
![WhatsApp Image 2024-04-23 at 3 11 49 PM](https://github.com/ISIS3510-202410-Team33/Wiki/assets/98629277/42fd56d0-a8ed-4997-a289-fb270285623a)

### 2. Campus Location retrieval Coroutines

- This strategy implements a coroutine-based ViewModel that utilizes Kotlin coroutines with viewModelScope to execute asynchronous tasks for fetching and updating JSON data (containing the campus relevant locations). It employs Dispatchers.IO for network and disk I/O operations, ensuring they don't block the main thread. The async function is used to perform concurrent tasks asynchronously, returning results as pairs of JSON data and associated messages with the result of the operation.

- Implemented by: 

    - Kotlin : _Daniel Felipe Vargas_

- Images: 

![WhatsApp Image 2024-04-23 at 3 25 44 PM](https://github.com/ISIS3510-202410-Team33/Wiki/assets/98629277/fff9f86c-90ef-4474-8efc-b872fb2adf40)


### 3. User authentication retrieval Coroutines

- This strategy implements a coroutine-based ViewModel that utilizes Kotlin coroutines with viewModelScope to execute asynchronous tasks to do an auto login so the user is always authenticated when the user opens the app. The coroutines suspend the function to check if the user credentials exist in the storage and throws a new job in case that they exist to auto login the user into the app. It employs Dispatchers.IO for network and disk I/O operations, ensuring they don't block the main thread. But in some suspended functions we block their scope to join them with the remaining jobs to give some hierarchy in this processes.

- Implemented by: 

    - Kotlin : _Juan Esteban Coronel_

- Images: 

![Imagen de WhatsApp 2024-04-25 a las 14 53 57_825fb232](https://github.com/ISIS3510-202410-Team33/Wiki/assets/146017623/17694348-fd4f-4050-9903-33d0079eea2e)

